# Tổng quan kiến trúc hệ thống — hangocthanh.io.vn VPN Tailnet

**Phiên bản:** 1.0 · **Ngày:** 2026-06-20 · **Trạng thái:** Pre-implementation review

> Tài liệu này mô tả toàn bộ hệ thống VPN self-hosted, bao gồm các repo, service, data flow,
> và kế hoạch triển khai 3 tính năng force-routing DERP.
> Companion HTML: [`system-overview.html`](system-overview.html)

---

> ⚠️ **TRẠNG THÁI 2026-07-04.** Tài liệu gốc viết ngày 2026-06-20, trước khi
> vpn5-replay (`derper2`, region 1002/1004) từng tồn tại — sơ đồ ở Mục 1
> không có vpn5 nên vẫn khớp hạ tầng hiện tại (vpn3/vpn4/vpn6). Các điểm cần
> lưu ý khi đọc:
> - **vpn5-replay đã RETIRE ngày 2026-07-03**, `vpn5` đã bị xóa khỏi DB —
>   toàn bộ DERP traffic hợp nhất về **vpn4 (region 1001), cổng 443**. Chi
>   tiết: xem `vpn5-architecture-comparison.md`, `custom-relay-deep-dive.md`.
> - DERPMap flow ở Mục 3.1 **vẫn đúng và là nguồn duy nhất hiện nay**: bảng
>   `derp_servers` (Neon) → `derp-backend` → `GET /derpmap.json` (public) →
>   headscale đọc động qua `derp.urls` + `auto_update_enabled: true` +
>   `paths: []` trong `config.yaml`. File tĩnh `config/derp.yaml` **đã bị xóa**
>   khỏi repo `deployHeadscale` (2026-07-04) — không còn cách nào khác để sửa
>   DERPMap ngoài Dashboard/API.
> - **Region DERP nhúng 999** (vpn2 "controller", Mục 1.1) hiện **chủ động
>   tắt** (`enabled: false`) — failover dựa vào nhiều region động trong DB,
>   không phải fallback vào embedded DERP.
> - **Mục 4 "Kế hoạch 3 tính năng force-routing"** mô tả trạng thái *trước
>   khi implement* (2026-06-20). Tính đến 2026-07-04, cả 3 tính năng — A
>   (Maintenance Mode), B (Per-node DERPMap), C (Firewall Force Routes) —
>   **đã triển khai xong** (xem cột `maintenance` trong `derp_servers`, bảng
>   `derp_node_assignments`, `derp_force_routes`, và `derp.dashboard.enabled:
>   true` trong `deployHeadscale/config/config.yaml`). Mục 4-7 giữ lại làm hồ
>   sơ thiết kế/lịch sử.

---

## 1. Tổng quan hệ thống

Hệ thống gồm 4 repo GitHub và ~10 service Docker, cùng phục vụ một Tailscale-compatible VPN
tự host trên infrastructure của `hangocthanh.io.vn`.

### 1.1 Sơ đồ tổng thể

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│ GITHUB REPOS                                                                    │
│                                                                                 │
│  tailscale_mod          headscale             shadcnAdminCustom  deployHeadscale│
│  (client fork)          (server fork)         (dashboard)        (infra)        │
│  v1.98.4 · CI ✓         latest main*          re-probe-health†   docs/derp-pure†│
│                                                                                 │
│  * fork tracks upstream main, deploy dùng 0.27.1 → MỤC 6.1                    │
│  † có uncommitted changes → MỤC 6.2                                            │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│ VPN2 (165.22.12.169 · vpn2.hangocthanh.io.vn) — Control Plane                 │
│                                                                                 │
│  [Caddy :443]─────────────────────────────────────────────────────────────────┐│
│   /oauth2/*     → oauth2-proxy:4180     (Google SSO gate)                     ││
│   /admin*       → headplane:3000        (Headscale web UI)                    ││
│   /stats*       → node-dedup:8090       (latency stats, OAuth2 gated)         ││
│   /derp*        → node-dedup:8090       (DERP status, OAuth2 gated)           ││
│   /app/*        → derp-backend:8787     (DERP dashboard SPA + API)            ││
│   /*            → headscale:8080        (Tailscale control plane API)          ││
│                                                                                ││
│  [headscale:8080]  control plane, OIDC login, ACL                             ││
│    └─ polls http://derp-backend:8787/derpmap.json  mỗi 10s                   ││
│    └─ DERP embedded region 999 (vpn2 STUN :3478)                             ││
│                                                                                ││
│  [derp-backend:8787]   Fastify + Drizzle + Neon Postgres                     ││
│    └─ /derpmap.json (PUBLIC) → headscale + clients                            ││
│    └─ /api/derp/* (protected) → CRUD DERP nodes                               ││
│    └─ /api/machines, /api/users → proxy headscale:8080                        ││
│    └─ /api/latency → proxy node-dedup:8090 ← tailscale_mod metrics            ││
│                                                                                ││
│  [node-dedup:8090]   Python, SQLite /data/devices.db                          ││
│    └─ dedup nodes by hostname (1 device per hostname)                          ││
│    └─ /metrics/latency ← ping-reporter trên vpn3, vpn4, vpn6                 ││
│    └─ Chia sẻ ts_sock volume với tailscale sidecar                            ││
│                                                                                ││
│  [tailscale:sidecar]  "collector" node trên tailnet                           ││
│    └─ ts-forward:socat bridge → node-dedup:8090 (từ tailnet vào Docker)       ││
│                                                                                ││
│  [headplane:3000]  admin UI, OIDC                                             ││
│  [oauth2-proxy:4180]  Google SSO                                              ││
│  [headscale-admin]  web UI v0.27                                              ││
└───────────────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────────┘

┌──────────────────┐  ┌──────────────────┐  ┌──────────────────────────────────┐
│ VPN3             │  │ VPN4             │  │ VPN6 (claude.hangocthanh.io.vn)  │
│ 64.176.23.196    │  │ 149.104.66.174   │  │ 45.119.87.220 · region 1003      │
│ region 1000      │  │ region 1001      │  │                                  │
│                  │  │                  │  │ [sslh :443] ─── SNI routing       │
│ [derper :443]    │  │ [derper :443]    │  │   vpn6.h…  → derper:8444         │
│ [STUN :3478]     │  │ [STUN :3478]     │  │   claude.h… → Caddy:8080         │
│ [tailscale]      │  │ [tailscale]      │  │                                  │
│ [ping-reporter]  │  │ [ping-reporter]  │  │ [derper :8444] derper chuẩn      │
│                  │  │                  │  │ [STUN :3478]                     │
│                  │  │                  │  │ [tailscale] ping-reporter         │
│                  │  │                  │  │ [Caddy] memory-stack apps         │
└──────────────────┘  └──────────────────┘  └──────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│ CLIENTS (Windows Portable — tailscale_mod v1.98.4)                             │
│                                                                                 │
│  TS_DEBUG_ALWAYS_USE_DERP=1    (force relay, bypass UDP)                       │
│  TS_DERP_KEEPALIVE_SECS=25     (keepalive qua corporate proxy)                 │
│  proxy.conf                    (HTTP/SOCKS5 proxy config)                       │
│                                                                                 │
│  DERP detection:                                                                │
│   1. Nhận DERPMap từ headscale (MapResponse)                                   │
│   2. HTTPS probe → /derp/probe (xác nhận node sống)                            │
│   3. STUN probe UDP:3478 → đo RTT                                              │
│   4. score = RTT × priority_weight → chọn home DERP                           │
│   5. runDerpFastPing: detect node chết trong ≤5s (custom fork)                 │
│   6. metrics-report.ps1 → gửi MAC + RTT về node-dedup qua tailnet             │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Các repo và trạng thái hiện tại

### 2.1 shadcnAdminCustom — Dashboard + Backend

| Thuộc tính | Giá trị |
|---|---|
| **URL** | `github.com/vanbienperu3107/shadcnAdminCustom` |
| **Local** | `D:\05. Peru\03.Taile\shadcn-admin` |
| **Branch hiện tại** | `re-probe-health` |
| **Uncommitted** | `.github/workflows/deploy-derp-dashboard.yml` (sửa auto-seed API key) |
| **GHCR image** | `ghcr.io/vanbienperu3107/derp-backend:latest` (39 downloads) |
| **Stack** | Fastify 5, Drizzle ORM, Neon Postgres, React 19, Vite 8, TanStack |

**DB tables hiện có:**

| Table | Mục đích |
|---|---|
| `derp_servers` | DERP node config (region_id, hostname, priority, enabled, paused, embedded, …) |
| `users` | Google OAuth users (email whitelist) |
| `sessions` | Session cookie store |
| `headscale_api_keys` | Single-row: current Headscale API key + auto-refresh |

**Routes hiện có:**

| Path | Auth | Mục đích |
|---|---|---|
| `GET /derpmap.json` | Public | Headscale fetch DERPMap |
| `GET /api/derp` | Google | List DERP nodes |
| `POST /api/derp` | Google | Tạo node mới |
| `PATCH /api/derp/:id` | Google | Sửa node |
| `POST /api/derp/:id/toggle` | Google | Bật/tắt/pause |
| `DELETE /api/derp/:id` | Google | Xóa node |
| `GET /api/derp/health` | Google | Probe health live |
| `GET /api/machines` | Google | Proxy Headscale nodes |
| `GET /api/users` | Google | Proxy Headscale users |
| `GET /api/latency` | Google | Proxy node-dedup RTT |
| `GET /api/ci` | Google | GitHub Actions runs |

---

### 2.2 deployHeadscale — Infrastructure

| Thuộc tính | Giá trị |
|---|---|
| **URL** | `github.com/vanbienperu3107/deployHeadscale` |
| **Local** | `C:\Users\Hoanglong\deployHeadscale` |
| **Branch hiện tại** | `docs/derp-pure` |
| **Uncommitted** | `docker-compose.yml` — đang xóa `derp-backend` service (đã tách sang shadcnAdminCustom) |
| **Active branches** | 13 branches (main, docs/*, feat/*, fix/*, vpn6-derper-sslh) |
| **GitHub Secrets có sẵn** | `SSH_HOST`, `SSH_KEY`, `SSH_USER`, `SSH_HOST_VPN3`, `SSH_HOST_VPN4`, `SSH_HOST_VPN5`, `SSH_HOST_VPN6` |

**Services trong docker-compose:**

| Service | Image | Vai trò |
|---|---|---|
| `headscale` | `headscale/headscale:0.27.1` | Control plane |
| `headplane` | `ghcr.io/tale/headplane:0.6.3` | Admin UI |
| `headscale-admin` | `goodieshq/headscale-admin:v0.27` | Web UI |
| `oauth2-proxy` | `quay.io/oauth2-proxy/oauth2-proxy:v7.6.0` | Google SSO |
| `node-dedup` | Python:3.12-slim (build) | Device dedup + latency metrics |
| `tailscale` | `tailscale/tailscale:latest` | Collector sidecar |
| `ts-forward` | `alpine/socat` | Bridge tailnet → node-dedup |
| `caddy` | Custom build (replace-response plugin) | Reverse proxy |

---

### 2.3 headscale — Server fork ⚠️ QUAN TRỌNG

| Thuộc tính | Giá trị |
|---|---|
| **URL** | `github.com/vanbienperu3107/headscale` |
| **Forked from** | `juanfont/headscale` |
| **Branch** | `main` (HEAD: `33a65052` — 2026-06-21) |
| **Custom commits** | **0** — fork đang sync với upstream MAIN |
| **GHCR image** | Chưa có |
| **⚠️ Mismatch** | Fork track latest main, nhưng deployHeadscale deploy `0.27.1` |

**→ Xem mục 6.1 về version mismatch**

---

### 2.4 tailscale_mod — Client fork

| Thuộc tính | Giá trị |
|---|---|
| **URL** | `github.com/vanbienperu3107/tailscale_mod` |
| **Base** | Tailscale v1.98.4 |
| **Custom commits** | 39 commits |
| **Latest release** | `v1.98.4-39-t3f3075d84` · CI ✓ |
| **Branches** | `main`, `dev` |
| **GHCR** | Không publish (chỉ release zip) |

**Core modifications:**

| File | Thay đổi | Ảnh hưởng |
|---|---|---|
| `wgengine/magicsock/derp.go` | `runDerpFastPing()`, `derpPingLatency` map | Detect node chết ≤5s, expose RTT |
| `derp/derphttp/derphttp_client.go` | `ForceReconnect()` | Reconnect không close client |
| `derp/derp_client.go` | Recv timeout 120s → 10s | Safety net reconnect |
| `net/captivedetection/endpoints.go` | Xóa Tailscale Inc. endpoints | Chỉ dùng DERPMap từ headscale |
| `net/tshttpproxy/proxyconfig.go` | proxy.conf parser | HTTP proxy qua file config |
| `release/windows-portable/` | Scripts, bat, ps1 | Windows portable build |

---

## 3. Data Flow chi tiết

### 3.1 DERPMap flow (global, hiện tại)

```
Admin thay đổi node (enable/disable/priority)
  → PATCH /api/derp/:id (derp-backend)
  → DB update (Neon Postgres)
  → GET /derpmap.json phản ánh ngay (build-derpmap.ts)
  → headscale poll mỗi 10s
  → headscale push MapResponse đến TẤT CẢ clients
  → clients probe HTTPS + STUN → chọn home DERP

Thời gian từ thay đổi đến client nhận: ≤10s (headscale poll interval)
```

### 3.2 Latency reporting flow (tailscale_mod)

```
Client Windows (tailscale_mod)
  → metrics-report.ps1 (mỗi 60s)
  → gửi MAC + RTT tới node-dedup:8090 qua tailnet
  → qua ts-forward:socat (bridge tailnet → Docker)
  → node-dedup lưu vào SQLite
  → GET /api/latency (derp-backend proxy) → dashboard UI
```

### 3.3 Health probe flow (backend → DERP servers)

```
Dashboard UI click "Probe Health" (hoặc auto 30s)
  → GET /api/derp/health (derp-backend)
  → Parallel: probe.ts → HTTPS GET /derp/probe trên mỗi node
  → Trả về: { up, latencyMs, error }
  → UI cập nhật badge health
```

### 3.4 Auth flow

```
Browser → GET /app/api/auth/google/login (Caddy strip /app → derp-backend:8787)
  → redirect Google consent
  → callback → exchange token
  → kiểm tra email trong ALLOWED_EMAILS
  → set session cookie httpOnly
  → redirect SPA
```

---

## 4. Kế hoạch 3 tính năng force-routing (REQ-20260620-derp-force V2)

### 4.1 Feature A — Maintenance Mode

**Cơ chế:** Đặt `priority = 9999` trong DERPMap → client score cao → không chọn  
**Không cần patch headscale**

**Thay đổi:**

| File | Loại | Nội dung |
|---|---|---|
| `server/src/db/schema.ts` | Sửa | Thêm column `maintenance BOOLEAN DEFAULT false` |
| `server/src/db/migrate.ts` | Sửa | `ALTER TABLE derp_servers ADD COLUMN IF NOT EXISTS maintenance …` |
| `server/src/lib/build-derpmap.ts` | Sửa | `if (row.maintenance) score = 9999` |
| `server/src/routes/derp.ts` | Sửa | Handle `maintenance` trong PATCH (không cần route mới) |
| `src/features/derp/data/schema.ts` | Sửa | Thêm `maintenance: boolean` vào type |
| `src/features/derp/data/derp-api.ts` | Sửa | Update API call |
| `src/features/derp/components/derp-table.tsx` | Sửa | Badge "Bảo trì" + button toggle |

---

### 4.2 Feature C — Firewall Force Routes

**Cơ chế:** Dashboard SSH vào DERP server, apply iptables DROP cho client IP không được phép  
**Không cần patch headscale** · SSH keys đã có trong GitHub Secrets

**Thay đổi:**

| File | Loại | Nội dung |
|---|---|---|
| `server/src/db/schema.ts` | Sửa | Thêm table `derp_force_routes` + columns SSH trong `derp_servers` |
| `server/src/db/migrate.ts` | Sửa | CREATE TABLE + ALTER TABLE |
| `server/src/lib/firewall-sync.ts` | Tạo mới | SSH sync logic (`node-ssh`) |
| `server/src/routes/force-routes.ts` | Tạo mới | CRUD `/api/force-routes/*` |
| `server/src/index.ts` | Sửa | Register route mới |
| `server/package.json` | Sửa | Thêm `node-ssh` dependency |
| `src/features/force-routes/` | Tạo mới | Frontend: table IP→Region + Sync button |
| `src/routes/_authenticated/force-routes/index.tsx` | Tạo mới | Route |
| Sidebar nav | Sửa | Thêm link "Force Routes" |

**Env mới:** `DERP_SSH_PRIVATE_KEY` (base64 RSA) — reuse pattern từ `SSH_KEY` GitHub Secret

---

### 4.3 Feature B — Per-node DERPMap (headscale patch)

**Cơ chế:** Patch headscale MapResponse builder → filter DERPMap theo node_key → query dashboard API  
**Cần patch headscale** — dùng repo `vanbienperu3107/headscale`

**Thay đổi:**

| Repo | File | Loại | Nội dung |
|---|---|---|---|
| `shadcnAdminCustom` | `server/src/db/schema.ts` | Sửa | Thêm table `derp_node_assignments` |
| `shadcnAdminCustom` | `server/src/db/migrate.ts` | Sửa | CREATE TABLE |
| `shadcnAdminCustom` | `server/src/routes/node-assignments.ts` | Tạo mới | CRUD + `/api/internal/derp-map/:nodeKey` |
| `shadcnAdminCustom` | `server/src/index.ts` | Sửa | Register route |
| `shadcnAdminCustom` | `src/features/node-assignments/` | Tạo mới | Frontend: assign node → region + latency column |
| `headscale` | `hscontrol/derp/patch.go` | Tạo mới | `patchDERPMap()` function |
| `headscale` | `hscontrol/mapper/builder.go` | Sửa | Inject `patchDERPMap()` vào `WithDERPMap()` |
| `headscale` | `hscontrol/types/config.go` | Sửa | Thêm `DERPDashboard` struct |
| `headscale` | `hscontrol/config/config.go` | Sửa | Bind config `derp.dashboard.*` |
| `headscale` | `.github/workflows/build-custom.yml` | Tạo mới | Build + push GHCR image |
| `deployHeadscale` | `docker-compose.yml` | Sửa | Đổi image → GHCR custom |
| `deployHeadscale` | `config/config.yaml` | Sửa | Thêm `derp.dashboard.*` |

---

## 5. Bản đồ conflict — files bị touch bởi nhiều feature

```
                          Feature A   Feature C   Feature B
                          ─────────   ─────────   ─────────
server/src/db/schema.ts      ✓           ✓           ✓      ← CONFLICT nếu làm song song
server/src/db/migrate.ts     ✓           ✓           ✓      ← CONFLICT nếu làm song song
server/src/index.ts                      ✓           ✓      ← conflict nhỏ
Sidebar navigation           ✓           ✓           ✓      ← conflict nhỏ

Giải pháp: A → C → B theo thứ tự; mỗi branch rebase lên branch trước sau khi merge.
```

**Files không conflict (riêng từng feature):**

| Feature A | Feature C | Feature B |
|---|---|---|
| build-derpmap.ts | firewall-sync.ts | node-assignments.ts |
| derp-table.tsx | force-routes.ts | headscale Go files |
| derp/data/schema.ts | node-ssh package | deployHeadscale config |

---

## 6. Các vấn đề phát hiện từ discovery ⚠️

### 6.1 Headscale version mismatch (CẦN QUYẾT ĐỊNH)

| | Deployed | headscale fork (GitHub) |
|---|---|---|
| **Version** | `headscale/headscale:0.27.1` | Latest upstream main (`33a65052`, 2026-06-21) |
| **API** | v0.27 stable | v0.27+ + v2 API mới |

**Vấn đề:** Nếu patch headscale fork (latest main) và build image, image sẽ không khớp với `0.27.1` config format. Một số config keys có thể thay đổi giữa 0.27.1 và current main.

**Lựa chọn:**
- **Option 1 (đề xuất):** Checkout tag `v0.27.1` trong fork, tạo branch `feat/per-node-derpmap` từ đó. Deploy image dựa trên 0.27.1 + patch. Tên image: `ghcr.io/vanbienperu3107/headscale:0.27.1-pernode`.
- **Option 2:** Upgrade headscale lên latest main + patch. Rủi ro cao hơn (có thể vỡ config).

→ **Khuyến nghị: Option 1** — giữ 0.27.1 làm base, patch minimal.

### 6.2 Uncommitted changes (CẦN COMMIT TRƯỚC)

**shadcnAdminCustom (`re-probe-health`):**
- File: `.github/workflows/deploy-derp-dashboard.yml`
- Nội dung: simplify auto-seed headscale API key logic
- Hành động: commit file này trước khi tạo branch Feature A

**deployHeadscale (`docs/derp-pure`):**
- File: `docker-compose.yml`
- Nội dung: xóa `derp-backend` service (đã tách sang shadcnAdminCustom)
- Hành động: commit + merge về `main` trước khi Feature B thêm env vars mới vào compose

### 6.3 SSH keys đã có — Feature C không cần thêm

GitHub Secrets của `deployHeadscale` đã có:
- `SSH_HOST` (vpn2), `SSH_HOST_VPN3`, `SSH_HOST_VPN4`, `SSH_HOST_VPN6`
- `SSH_KEY` (private key), `SSH_USER`

Feature C cần SSH từ `derp-backend` container (runtime, không phải CI). Cần mount SSH private key vào container qua env var `DERP_SSH_PRIVATE_KEY`. Đây là **key riêng** (không nên dùng cùng key với CI deploy).

### 6.4 /api/latency đã sẵn sàng cho Feature B UI

`GET /api/latency` → proxy node-dedup:8090 → trả về RTT matrix của tất cả clients.  
Feature B UI chỉ cần đọc endpoint này để hiển thị latency column trong Node Assignments table.  
**Không cần thêm API mới cho data latency.**

---

## 7. Thứ tự triển khai an toàn

```
Bước 0 — Dọn dẹp uncommitted (trước khi implement)
  shadcnAdminCustom: commit deploy-derp-dashboard.yml → push re-probe-health
  deployHeadscale:   commit docker-compose.yml (bỏ derp-backend) → merge main

Bước 1 — Feature A (maintenance mode)
  Branch: feat/REQ-20260620-maint-mode từ re-probe-health
  Files: schema.ts, migrate.ts, build-derpmap.ts, routes/derp.ts, 3 frontend files
  PR → merge

Bước 2 — Feature C (firewall force routes)  [song song với B-prep]
  Branch: feat/REQ-20260620-firewall-force từ sau A merge
  Phụ thuộc: schema.ts sau Feature A (rebase)
  Files: schema.ts, migrate.ts, index.ts, firewall-sync.ts, force-routes.ts, frontend

Bước 3 — Feature B prep (headscale fork)
  headscale repo: checkout v0.27.1, branch feat/per-node-derpmap
  Patch: patch.go, builder.go, config.go, types/config.go
  CI: build + push ghcr.io/vanbienperu3107/headscale:0.27.1-pernode

Bước 4 — Feature B dashboard
  Branch: feat/REQ-20260620-node-derp-map từ sau C merge
  Files: schema.ts, migrate.ts, node-assignments.ts, index.ts, frontend

Bước 5 — Feature B deploy
  deployHeadscale: đổi image + config.yaml
  Cần approve production riêng
```

---

## 8. Environment variables — bản đồ đầy đủ

| Variable | Repo | Service | Nguồn | Có sẵn? |
|---|---|---|---|---|
| `DATABASE_URL` | shadcnAdminCustom | derp-backend | GitHub Secret `DERP_DATABASE_URL` | ✓ |
| `SESSION_SECRET` | shadcnAdminCustom | derp-backend | GitHub Secret `DERP_SESSION_SECRET` | ✓ |
| `ALLOWED_EMAILS` | shadcnAdminCustom | derp-backend | GitHub Secret `DERP_ALLOWED_EMAILS` | ✓ |
| `GOOGLE_CLIENT_ID/SECRET` | shadcnAdminCustom | derp-backend | Shared với oauth2-proxy | ✓ |
| `HEADSCALE_API_URL` | shadcnAdminCustom | derp-backend | `http://headscale:8080` | ✓ |
| `NODEDEDUP_URL` | shadcnAdminCustom | derp-backend | `http://node-dedup:8090` | ✓ |
| `DERP_SSH_PRIVATE_KEY` | shadcnAdminCustom | derp-backend | **MỚI** — Feature C | ✗ |
| `HEADSCALE_DASHBOARD_SECRET` | headscale + shadcnAdminCustom | cả hai | **MỚI** — Feature B | ✗ |
| `SSH_KEY` | deployHeadscale | CI only | GitHub Secret | ✓ (CI only) |
| `TS_DERP_KEEPALIVE_SECS` | tailscale_mod | client | start-tailscale.bat | ✓ |
| `TS_DEBUG_ALWAYS_USE_DERP` | tailscale_mod | client | start-tailscale.bat | ✓ |

---

## 9. Server migration (cho mỗi component)

| Component | Stateful? | Migration |
|---|---|---|
| `derp-backend` | DB ở Neon cloud | Chỉ cần đổi DNS + re-deploy container |
| `headscale` | SQLite + volume | Di chuyển volume `headscale_data_027` |
| `node-dedup` | SQLite `dedup_data` volume | Di chuyển volume hoặc re-seed |
| `tailscale` sidecar | `tailscale_collector` volume | Có thể re-auth từ Headscale |
| DERP servers (vpn3, vpn4, vpn6) | Stateless relay | Chỉ cần re-deploy |
