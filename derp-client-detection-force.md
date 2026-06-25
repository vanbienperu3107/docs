# DERP: Client Detection & Force-Routing

**Phiên bản:** 1.0 · **Ngày:** 2026-06-20  
**Liên quan:** [`derp-management.md`](derp-management.md) · [`derp-architecture.html`](derp-architecture.html)

---

## 1. Cơ chế detect DERP node từ client

### 1.1 DERPMap — nguồn sự thật từ control plane

Khi client kết nối headscale lần đầu (và mỗi lần refresh map), headscale gửi `MapResponse` chứa `DERPMap`:

```json
{
  "Regions": {
    "900": {
      "RegionID": 900,
      "RegionCode": "vpn3",
      "RegionName": "vpn3 DERP Relay",
      "Nodes": [{
        "Name":       "vpn3a",
        "RegionID":   900,
        "HostName":   "vpn3.hangocthanh.io.vn",
        "DERPPort":   443,
        "STUNPort":   3478,
        "IPv4":       "64.176.23.196"
      }]
    },
    "1001": {
      "RegionID": 1001,
      "RegionCode": "vpn6",
      "Nodes": [{ "HostName": "claude.hangocthanh.io.vn", "DERPPort": 443 }]
    }
  }
}
```

Client **không tự discover** — chỉ biết node nào tồn tại qua DERPMap này.

---

### 1.2 HTTPS Probe — xác nhận node sống

Mỗi node trong DERPMap được probe qua HTTPS:

```
GET https://vpn3.hangocthanh.io.vn/derp/probe
← HTTP 200 OK  (derper đang chạy, TLS hợp lệ)
```

- Timeout mặc định: **~5 giây**
- Nếu timeout/non-200 → node bị đánh dấu `unhealthy`, loại khỏi pool
- Probe lại định kỳ mỗi ~30s; node unhealthy có thể được thử lại

---

### 1.3 STUN Probe — đo latency thực tế

STUN (UDP/3478) dùng để đo **round-trip time thực** đến mỗi DERP region:

```
Client → STUN Binding Request (UDP) → vpn3:3478
Client ← STUN Binding Response        ← vpn3:3478
RTT = T_response - T_request  (đơn vị: ms)
```

- **Không cần TLS**, không cần session → đo đúng network latency
- Client probe **tất cả** regions song song
- Kết quả RTT là đầu vào cho Home DERP selection

---

### 1.4 Home DERP Selection Algorithm

```
for each region R in DERPMap:
    httpsOK = probe(R.HostName + "/derp/probe")  // TCP/443
    if not httpsOK: skip R

    stun_rtt = probe_stun(R.HostName, 3478)      // UDP
    effective_score = stun_rtt × R.priority_weight

pick region with lowest effective_score → HOME DERP

re-probe every ~30s (background goroutine)
if home DERP timeout > 3s → re-run selection
```

**priority_weight** (từ field `HomeParams.RegionScore` trong DERPMap):
- `priority = 1` (số nhỏ = ưu tiên cao) → `weight = 0.5×` → được chọn khi latency xấp xỉ bằng nhau
- `priority = 100` → `weight = 2×` → chỉ được chọn nếu RTT rất thấp so với các region khác

> Đây là điểm quan trọng: **priority ảnh hưởng đến lựa chọn, không loại trừ tuyệt đối**. Client vẫn
> có thể chọn region priority cao nếu nó có RTT thấp đột biến.

---

### 1.5 Runtime Relay Detection

Sau khi home DERP được chọn, client dùng nó làm relay khi không direct connect được:

```bash
# Xem peer đang relay qua đâu
tailscale status --json | jq '.Peer[] | {Hostname, Relay, CurAddr}'

# Output ví dụ:
# { "Hostname": "desktop-abc", "Relay": "vpn3", "CurAddr": "" }
# → CurAddr rỗng = đang relay qua DERP "vpn3"
# → CurAddr = "1.2.3.4:41823" = có direct connection

# Địa chỉ magic DERP trong CurAddr:
# "127.3.3.40:900" → relay qua region 900 (vpn3)
```

---

## 2. Kiến trúc hiện tại và giới hạn

### 2.1 Flow hiện tại (global DERPMap)

```
Admin dashboard
      │ PATCH /api/derp/nodes/:id (bật/tắt/priority)
      ▼
Neon Postgres (derp_nodes table)
      │
      ▼ build-derpmap.ts
/derpmap.json  ←── headscale poll mỗi 10s (derp.urls config)
      │
      ▼ MapResponse (đẩy cho TẤT CẢ client)
Client A ──┐
Client B ──┤── nhận CÙNG DERPMap → tự chọn theo latency
Client C ──┘
```

**Giới hạn:**
- `priority` ảnh hưởng **toàn bộ** client — không per-node
- Không có cơ chế native nào trong headscale để serve **DERPMap khác nhau cho từng client**
- Client luôn tự quyết định dựa trên latency đo được — server chỉ cung cấp thông tin

---

### 2.2 Tại sao cần force routing?

| Tình huống | Vấn đề nếu không force |
|---|---|
| Client ở gần vpn3 nhưng vpn6 đang low-load | Client chọn vpn6 theo RTT → không muốn |
| Maintenance vpn3 → muốn drain dần | Priority không đủ, client vẫn chọn vpn3 |
| Debug: isolate traffic một peer qua node cụ thể | Không control được |
| Geo-compliance: client VN phải qua vpn3 | Không enforce được |

---

## 3. Các giải pháp force routing

### 3.1 So sánh approaches

| Approach | Độ chính xác | Cần patch headscale | Độ phức tạp | Phù hợp khi |
|---|---|---|---|---|
| **A. Priority manipulation (global)** | Thấp (soft, toàn client) | Không | Thấp — đã có sẵn | Drain maintenance, prefer region chung |
| **B. Per-node DERPMap (headscale patch)** | Cao (per-node, hard) | **Có** | Cao | Cần isolate chính xác từng peer |
| **C. Firewall-based (DERP server)** | Cao (per-source-IP) | Không | Trung bình | IP client tương đối cố định |
| **D. Region exclusion (Avoid flag)** | Trung bình (global/group) | Không | Thấp | Muốn exclude region cho nhóm lớn |

---

### 3.2 Approach A — Priority Manipulation (đã có sẵn, không cần thêm)

**Cơ chế:** `priority` field trong DB → `HomeParams.RegionScore` → nhân với RTT → client prefer region score thấp hơn.

**Dùng khi:** muốn hướng dẫn (không ép buộc tuyệt đối) client ưu tiên một region.

**Cách dùng trong dashboard hiện tại:**
```
PATCH /api/derp/nodes/900/priority
Body: { "priority": 1 }   // vpn3 = cao nhất

PATCH /api/derp/nodes/1001/priority  
Body: { "priority": 50 }  // vpn6 = thấp hơn
```

**Hiệu quả:** ~80–90% client chọn region priority thấp hơn nếu RTT xấp xỉ bằng nhau.  
**Giới hạn:** client ở gần vpn6 (RTT 5ms vs vpn3 RTT 80ms) vẫn chọn vpn6 dù priority cao hơn.

---

### 3.3 Approach C — Firewall-based (thực tế nhất, không cần headscale patch)

**Ý tưởng:** Dashboard gửi rule đến DERP server để **block source IP** cụ thể không được kết nối DERP port.  
Client bị block sẽ timeout probe → tự loại node đó khỏi selection → chỉ còn node được phép.

#### 3.3.1 Architecture

```
Admin Dashboard
  │ POST /api/derp-routes
  │ Body: { node_ip: "1.2.3.4", allowed_region: 900 }
  │
  ▼
Dashboard Backend (Fastify)
  │ SSH / REST API → vpn3 server (region 900)
  │   iptables -A INPUT -s 1.2.3.4 -p tcp --dport 443 -j ACCEPT
  │   iptables -A INPUT -s 1.2.3.4 -p udp --dport 3478 -j ACCEPT
  │
  ├─ SSH / REST API → vpn6 server (region 1001)
  │   iptables -A INPUT -s 1.2.3.4 -p tcp --dport 443 -j DROP   ← block!
  │   iptables -A INPUT -s 1.2.3.4 -p udp --dport 3478 -j DROP  ← block!
  │
Client 1.2.3.4 probe vpn3 → OK → add to pool
Client 1.2.3.4 probe vpn6 → TIMEOUT → skip
                                      → chỉ còn vpn3 → home DERP = vpn3 ✓
```

#### 3.3.2 DB Schema bổ sung

```sql
CREATE TABLE derp_force_routes (
  id           SERIAL PRIMARY KEY,
  client_ip    INET NOT NULL,           -- IP thực của tailscale client
  allowed_region_id INTEGER NOT NULL REFERENCES derp_regions(id),
  note         TEXT,
  created_by   TEXT NOT NULL,
  created_at   TIMESTAMPTZ DEFAULT now(),
  updated_at   TIMESTAMPTZ DEFAULT now(),
  UNIQUE(client_ip)
);
```

#### 3.3.3 API Endpoints

```
GET  /api/derp-routes              → list tất cả routing rules
POST /api/derp-routes              → tạo rule mới (trigger firewall update)
PUT  /api/derp-routes/:id          → sửa (trigger sync lại)
DELETE /api/derp-routes/:id        → xóa rule (restore allow-all)
POST /api/derp-routes/sync         → force sync toàn bộ rules lên DERP servers
```

#### 3.3.4 Cơ chế sync firewall

Dashboard backend SSH vào từng DERP server và apply iptables:

```typescript
// server/src/lib/firewall-sync.ts
async function syncFirewallRules(routes: DerpRoute[]) {
  for (const derpServer of ALL_DERP_SERVERS) {
    const ssh = await connectSSH(derpServer.host, derpServer.sshKey)
    
    // Flush chain custom
    await ssh.exec('iptables -F DERP-FORCE 2>/dev/null || iptables -N DERP-FORCE')
    
    for (const route of routes) {
      if (route.allowed_region_id !== derpServer.regionId) {
        // Block IP này trên server này
        await ssh.exec(`iptables -A DERP-FORCE -s ${route.client_ip} -j DROP`)
      }
    }
    
    // Đảm bảo chain được gọi
    await ssh.exec('iptables -C INPUT -j DERP-FORCE || iptables -I INPUT 1 -j DERP-FORCE')
    await ssh.close()
  }
}
```

**Ưu điểm approach C:**
- Không cần patch headscale
- Enforcement ở network level — client không thể bypass
- Dashboard hiện tại chỉ cần thêm UI tab + API mới

**Nhược điểm:**
- Phụ thuộc IP client (Tailscale clients có thể roam/đổi IP)
- Cần SSH access từ backend đến DERP servers (cần quản lý key)
- Không hoạt động nếu client đằng sau CGNAT (nhiều client cùng IP)

---

### 3.4 Approach B — Per-node DERPMap via Headscale Patch (chính xác nhất)

**Ý tưởng:** Patch headscale để khi gửi `MapResponse` cho một peer cụ thể, query dashboard API để lấy
DERPMap đã được filter riêng cho peer đó.

#### 3.4.1 Sequence flow

```
Admin Dashboard
  │ POST /api/derp-assignments
  │ Body: { node_key: "nkABC123...", region_id: 900 }
  │ → lưu vào DB: derp_assignments
  │
Client peer (node_key=nkABC123)
  │ POST /machine/map (mỗi ~60s poll)
  │
Headscale (patched)
  │ GET http://dashboard/api/internal/derp-map/nkABC123
  │                            ↓
  │                    DB: SELECT region_id = 900
  │                            ↓
  │ filterDERPMap(fullMap, 900)
  │   → chỉ giữ region 900 (vpn3)
  │   → loại region 1001 (vpn6)
  │
  ← MapResponse{ DERPMap: { Regions: {900: vpn3 only} } }
  │
Client: chỉ probe vpn3 → home DERP = vpn3 (bắt buộc)
```

#### 3.4.2 Dashboard API bổ sung

```
GET  /api/derp-assignments                      → list assignments
POST /api/derp-assignments                      → tạo/cập nhật
DELETE /api/derp-assignments/:id                → xóa (client về global map)
GET  /api/internal/derp-map/:nodeKey            → headscale gọi nội bộ (auth by secret)
```

Response của `/api/internal/derp-map/:nodeKey`:

```json
{
  "filtered": true,
  "regionId": 900,
  "derpmap": {
    "Regions": {
      "900": { ...vpn3 only... }
    }
  }
}
```

Nếu không có assignment → `filtered: false` → headscale dùng global map như cũ.

#### 3.4.3 Headscale Go patch (minimal)

```go
// Thêm vào: hscontrol/handlers.go (hoặc tương đương trong version mới)
// Trước khi trả về MapResponse

func (h *Headscale) patchDERPMap(nodeKey key.NodePublic, derpMap *tailcfg.DERPMap) *tailcfg.DERPMap {
    url := fmt.Sprintf("%s/api/internal/derp-map/%s", h.cfg.DashboardURL, nodeKey.String())
    
    req, _ := http.NewRequest("GET", url, nil)
    req.Header.Set("X-Internal-Secret", h.cfg.DashboardSecret)
    
    resp, err := http.DefaultClient.Do(req)
    if err != nil || resp.StatusCode != 200 {
        return derpMap // fallback: global map
    }
    
    var result DashboardDERPMapResponse
    json.NewDecoder(resp.Body).Decode(&result)
    
    if !result.Filtered {
        return derpMap
    }
    return result.DERPMap
}
```

#### 3.4.4 DB Schema bổ sung

```sql
CREATE TABLE derp_assignments (
  id            SERIAL PRIMARY KEY,
  node_key      TEXT NOT NULL UNIQUE,      -- Tailscale node public key
  node_hostname TEXT,                       -- để hiển thị UI (cache)
  region_id     INTEGER NOT NULL REFERENCES derp_regions(id),
  force_only    BOOLEAN DEFAULT true,       -- true = chỉ region này, false = prefer
  assigned_by   TEXT NOT NULL,
  created_at    TIMESTAMPTZ DEFAULT now(),
  updated_at    TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX ON derp_assignments(node_key);
```

**Ưu điểm approach B:**
- Enforcement chính xác per-node, không phụ thuộc IP
- Hoạt động dù client roam/đổi IP
- Client không thể bypass (DERPMap không có region khác để chọn)
- Headscale update map ~60s → assignment có hiệu lực nhanh

**Nhược điểm:**
- Cần fork và maintain headscale (ngoài tailscale_mod đã có)
- Thêm coupling headscale ↔ dashboard (internal API call per /map request)
- Cần cache response dashboard để tránh latency headscale tăng

---

## 4. Khuyến nghị

```
┌─────────────────────────────────────────────────────────────┐
│  Mục tiêu                  │ Approach khuyến nghị           │
├────────────────────────────┼────────────────────────────────┤
│ Drain node bảo trì         │ A (priority = 999) → đủ dùng  │
│ Prefer region cho mọi user │ A (set priority thấp hơn)      │
│ Force per-client, IP cố định│ C (firewall, không patch)     │
│ Force per-client, IP roam   │ B (headscale patch, chính xác)│
│ Compliance / audit trail    │ B (có assignment record rõ)   │
└─────────────────────────────────────────────────────────────┘
```

**Lộ trình đề xuất:**

1. **Ngay bây giờ:** Dùng Approach A (priority đã có), thêm UI "Maintenance mode" → set priority = 999 cho node muốn drain.
2. **Ngắn hạn:** Implement Approach C (firewall sync) — không cần patch Go, chỉ cần backend Fastify gọi SSH.
3. **Dài hạn:** Implement Approach B khi cần audit trail per-node hoặc client có IP động.

---

## 5. Monitoring & Verification

### 5.1 Kiểm tra client đang dùng DERP nào

```bash
# Trên máy client
tailscale status --json | jq '
  .Peer[] | 
  select(.Relay != "") | 
  {host: .HostName, relay: .Relay, direct: .CurAddr}
'

# Hoặc compact
tailscale netcheck
# → "Preferred DERP: vpn3  (RTT: 12ms)"
```

### 5.2 Probe từ backend (health check)

```typescript
// Gọi định kỳ từ dashboard backend
async function probeDERPNode(hostname: string): Promise<{ok: boolean, latencyMs?: number}> {
  const start = Date.now()
  try {
    const res = await fetch(`https://${hostname}/derp/probe`, { 
      signal: AbortSignal.timeout(5000) 
    })
    return { ok: res.ok, latencyMs: Date.now() - start }
  } catch {
    return { ok: false }
  }
}
```

### 5.3 Log DERP relay traffic (trên DERP server)

```bash
# derper với verbose logging
derper -verbose 2>&1 | grep "relay"
# Output: "relay 64.2.3.4 → 64.5.6.7 via region 900"
```

---

## 6. Server Migration

Backend (Fastify) không gắn chặt vào server DERP:
- `derp_assignments` và `derp_force_routes` lưu trong Neon Postgres → tự động đi theo khi chuyển host backend
- Khi thêm DERP server mới: cấp SSH key cho dashboard backend, thêm row vào `derp_servers` table, sync firewall
- Khi thay thế DERP server: cập nhật `derp_nodes` (HostName/IP mới), fire `/derpmap.json` update, headscale tự push map mới đến client trong ≤10s
- Approach B: chỉ cần update `h.cfg.DashboardURL` trong headscale config khi dashboard chuyển host
