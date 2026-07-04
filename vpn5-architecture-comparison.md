<!-- markdownlint-disable MD032 MD040 MD060 -->
# Phân tích kiến trúc relay vpn5 — ITOPS (TCP-only)

> ⚠️ **TRẠNG THÁI 2026-07-04 — TÀI LIỆU LỊCH SỬ.** Server vpn5 (204.199.161.89)
> mô tả trong tài liệu này đã mất domain từ đợt cutover sang `derper2`/vpn4-v2
> (region 1002/1004, "vpn5-replay") ngày 2026-07-02→03, và bản thân
> `vpn5-replay` cũng đã **RETIRE ngày 2026-07-03**: derper2 nghe port 8443,
> itop proxy chỉ cho phép `CONNECT :443` nên client sau proxy này không bao
> giờ tới được → toàn bộ traffic hợp nhất về **vpn4 (region 1001), cổng 443**.
> `vpn5` đã bị xóa khỏi DB dashboard hoàn toàn.
>
> "Quyết định thực tế (2026-06-19)" ở cuối tài liệu — chọn Option 2B (custom
> Go relay `relay-vpn5/`) — **chưa từng lên production lâu dài**: domain đã
> cutover sang vpn4 trước khi mở rộng, và stack `relay-vpn5/` hiện nằm im
> trong repo `deployHeadscale` (không deploy). DERPMap hiện là **DB-driven
> duy nhất** — bảng `derp_servers` (Neon) → `derp-backend` phục vụ
> `GET /derpmap.json` → headscale đọc động qua `derp.urls` +
> `auto_update_enabled` (`config.yaml`); file tĩnh `config/derp.yaml` **đã bị
> xóa** khỏi repo.
>
> Toàn bộ phân tích kỹ thuật bên dưới (DERP TCP-only, TCP Meltdown, Peer
> Relay, Option 2A/2B/2C) **vẫn đúng về nguyên lý** và được giữ lại làm tài
> liệu tham khảo/lịch sử — chỉ phần "vpn5 đang chạy" và "quyết định triển
> khai" không còn phản ánh hạ tầng hiện tại.

---

**Bối cảnh:**
- ITOPS: corporate client, chỉ TCP port 80/443 outbound, tất cả UDP bị block
- votam: Tailscale node bình thường, đủ UDP+TCP
- vpn5 (204.199.161.89): **[lịch sử]** khi đó đang chạy Pangolin/sslh/Traefik, full network access — server này đã nghỉ hưu, xem banner đầu tài liệu
- Control plane: Headscale v0.27.1 (self-hosted)

---

## Kiểu 1 — Standard DERP relay (cả 2 chân TCP)

### Luồng kết nối

```
ITOPS ──TCP:443──► vpn5 derper ◄──TCP:443── votam
                       │
                  forward blob
                  (không decrypt)
```

### Cơ chế

DERP (Detoured Encrypted Routing Protocol) là TCP relay thuần túy:

1. ITOPS dial vpn5:443 qua TCP → sslh → Traefik → derper-vpn5:8080.
2. votam dial vpn5:443 qua TCP → cũng vào derper-vpn5:8080.
3. derper lưu 2 TCP connection, định danh peer bằng **32-byte curve25519 public key**.
4. Mỗi packet: `FrameSendPacket` (5B header + 32B dest key + WireGuard ciphertext) → derper tra bảng → gửi `FrameRecvPacket` qua TCP conn của peer kia.
5. derper **không có key WireGuard** → không decrypt được → E2E encryption đảm bảo.

**Quan trọng:** DERP **luôn TCP cả 2 chân**. votam dù có UDP vẫn phải kết nối vào derper qua TCP. Không có cơ chế "forward qua UDP ra phía votam" trong DERP protocol.

### Hệ quả với ITOPS

```
ITOPS ──[TCP]──► derper ──[TCP]──► votam
```

Hai lớp TCP chồng nhau → **TCP-over-TCP (TCP Meltdown)**:
- Outer TCP (DERP conn) và inner TCP (SSH/HTTP...) đều có congestion control riêng.
- Khi mất gói 1%, inner TCP thấy tương đương 10% loss → timeout exponential.
- SSH keystroke: Nagle + Delayed ACK → trễ thêm 100-200ms mỗi keystroke.
- Throughput điển hình: **~2-3 Mbps** (vs UDP direct 50+ Mbps).

**votam→ITOPS:** Chiều ngược cũng tương tự — cả 2 chân TCP.

### Tình trạng hiện tại

Hoạt động ngay với Headscale v0.27.1 + Tailscale bất kỳ version.
Plan triển khai đã đầy đủ (xem `DEPLOY-DERP-EXISTING-DOCKER.md`).

---

## Kiểu 2 — Hybrid TCP→UDP split

Đây là ý tưởng người dùng đề xuất: ITOPS→relay qua TCP, relay→votam qua UDP để tránh double TCP overhead.

### Phân tích kỹ thuật

#### Tại sao không đơn giản như tưởng?

Vấn đề cốt lõi: **DERP không biết route WireGuard packet qua UDP**.

WireGuard packet từ ITOPS được encrypt với keypair **ITOPS↔votam**. derper nhìn vào chỉ thấy ciphertext. Để derper relay qua UDP tới votam, derper cần:
- Biết UDP endpoint của votam → có trong DERP framing (public key), nhưng phải resolve thành IP:port.
- Gửi WireGuard packet tới votam qua UDP. Nhưng WireGuard session giữa ITOPS↔votam dùng receiver index của ITOPS, không phải của derper → votam phải chấp nhận packet từ vpn5's IP thay vì ITOPS's IP.

WireGuard thực ra chấp nhận điều này (source IP không phải key để xác thực — receiver session index + decryption mới là key). Nhưng Tailscale's `magicsock.go` có thêm xử lý endpoint roaming phức tạp.

**Kết luận:** TCP→UDP split kỹ thuật là **khả thi về mặt crypto** nhưng **không có trong DERP protocol chuẩn**. Cần custom code.

#### Tailscale Peer Relay — Feature thực sự (nhưng không áp dụng được)

Tailscale có tính năng **Peer Relay** (beta Oct 2025, GA Feb 2026, yêu cầu v1.86+):
- Một node trong tailnet đảm nhận vai trò relay.
- Peer Relay lắng nghe **UDP port** (không phải TCP).
- Forward WireGuard ciphertext giữa các peer → E2E encryption đảm bảo (relay không decrypt).
- Throughput cao hơn DERP rất nhiều (~12x theo Tailscale benchmark).

**Nhưng Peer Relay KHÔNG giải quyết được bài toán ITOPS vì:**

| Vấn đề | Chi tiết |
|--------|---------|
| **Peer Relay là UDP-only** | ITOPS chỉ có TCP → không kết nối được vào Peer Relay |
| **Headscale v0.27.1 chưa hỗ trợ** | Cần grants system (`tailscale.com/cap/relay`) — Headscale chưa implement |
| **Target: Headscale v0.29.0** | GitHub issue #2841, chưa release |

Dù có Peer Relay và nâng Headscale, ITOPS vẫn không dùng được vì ITOPS không có UDP.

#### Sơ đồ tại sao ITOPS không dùng Peer Relay

```
Peer Relay (vpn5)                votam (UDP+TCP)
   UDP port                       UDP port
       ▲                              ▲
       │ UDP                          │ UDP
       │                              │
   votam ─────────────────────────────┘
   
   ITOPS (TCP only)
       │ TCP:443
       ▼
   vpn5 DERP ─────────────────────────► votam (TCP conn)
   
   ⚠️ DERP và Peer Relay là 2 hệ thống riêng
      ITOPS chỉ đến được DERP (TCP)
      Peer Relay không có TCP fallback
```

---

## Thực tế: 3 options cho Kiểu 2

### Option 2A — Chờ Headscale v0.29 + nâng Tailscale

**Kết quả:** votam và các node có UDP có thể dùng Peer Relay (UDP) qua vpn5 → cải thiện cho chúng. **Nhưng ITOPS vẫn DERP TCP** vì ITOPS không có UDP.

- ITOPS→vpn5: TCP (DERP) — không đổi
- votam→vpn5: UDP (Peer Relay) — cải thiện nhưng khác protocol với ITOPS
- **Vẫn không có TCP→UDP split cho đường ITOPS↔votam**

### Option 2B — Custom TCP→UDP proxy trên vpn5

Viết custom daemon trên vpn5:
1. Nhận ITOPS WireGuard packets qua TCP (giao thức custom, không phải DERP).
2. Re-emit **cùng WireGuard ciphertext** (không decrypt) qua UDP tới votam.
3. E2E encryption đảm bảo (vpn5 không có WireGuard key của ITOPS↔votam).

**Khó khăn:**
- ITOPS phải được config để dùng custom proxy thay vì DERP → cần patch Tailscale client.
- votam phải accept WireGuard packets từ vpn5's IP (thay vì ITOPS's IP) → WireGuard endpoint roaming + Tailscale magicsock phức tạp.
- Disco handshake và WireGuard key exchange cần đi qua đâu?
- Không có tooling sẵn. Tốn vài tháng engineering.

### Option 2C — vpn5 là WireGuard routing hop (decrypting relay)

vpn5 chạy Tailscale daemon, trở thành node trong tailnet:
- ITOPS ↔ vpn5: WireGuard tunnel #1 (ITOPS↔vpn5 keypair), qua DERP TCP
- vpn5 ↔ votam: WireGuard tunnel #2 (vpn5↔votam keypair), qua UDP

**vpn5 DECRYPT traffic của ITOPS** (vì WireGuard tunnel #1 là ITOPS↔vpn5). Đây là 2 tunnel riêng, không phải relay trong suốt.

| | Đặc điểm |
|--|---------|
| Feasibility | Cao (giống Exit Node) |
| E2E encryption | ❌ Mất — vpn5 đọc được plaintext ITOPS |
| Trust model | vpn5 là trusted middlebox (như VPN thông thường) |
| Performance | TCP vào vpn5, UDP ra votam — nhưng double encryption overhead |
| Config | Cần Headscale ACL, Exit Node / routing policy |

**Đây không phải "relay" theo nghĩa Tailscale** — đây là VPN chain 2 hop.

---

## So sánh tổng hợp

| | Kiểu 1 (Standard DERP) | 2A (Peer Relay, chờ) | 2B (Custom proxy) | 2C (WG routing hop) |
|---|---|---|---|---|
| **ITOPS → relay** | TCP | TCP (DERP) | Custom TCP | TCP (DERP→vpn5) |
| **relay → votam** | TCP | UDP (Peer Relay) | UDP | UDP |
| **TCP Meltdown** | ❌ Có | ❌ Có (ITOPS leg) | ✅ Không | Giảm 1 lớp |
| **E2E encryption** | ✅ Có | ✅ Có | ✅ Có | ❌ Mất |
| **Headscale compat** | v0.27.1 ✅ | v0.29.0 (chưa có) | Không cần | v0.27.1 ✅ |
| **ITOPS benefit** | Baseline | Không cải thiện | Cải thiện tốt | Partial |
| **Complexity** | Thấp | Trung bình | Rất cao | Trung bình |
| **Deploy được ngay** | ✅ Có | ❌ Không | ❌ Không | ✅ Có (nhưng E2E mất) |

---

## Kết luận kỹ thuật

**Ý tưởng "ITOPS → TCP → relay → UDP → votam (E2E preserved)":**

- Về mặt lý thuyết: **khả thi** (WireGuard crypto model không cấm điều này).
- Về mặt off-the-shelf Tailscale: **không có** tính năng nào làm điều này.
- Peer Relay không áp dụng vì: (1) ITOPS không có UDP, (2) Headscale chưa hỗ trợ.
- Cần custom code để implement (Option 2B).

**Đơn giản hơn để đạt cải thiện performance:**

Nếu mục tiêu là giảm TCP Meltdown, cách thực tế nhất không phải là TCP→UDP split mà là:
1. **Kiểu 1 trước** — DERP TCP, hoạt động ngay. Đo thực tế latency và throughput với ITOPS.
2. **Nếu cần hơn:** Chờ Headscale v0.29.0 → votam dùng Peer Relay UDP tới vpn5. ITOPS vẫn DERP nhưng ít nhất vpn5→votam là UDP (giảm 1 trong 2 TCP leg).
3. **Nếu cần hơn nữa:** Option 2B custom proxy — nhưng cần đánh giá ROI trước.

---

## Khuyến nghị thực tế

```
Hôm nay:  Deploy Kiểu 1 (DERP TCP) → test với ITOPS thực tế
           ↓
Nếu performance OK: dừng ở đây
           ↓
Nếu SSH lag / throughput < 2 Mbps: 
  → Chờ/nâng Headscale v0.29.0
  → Enable Peer Relay trên vpn5 cho votam (UDP leg)
  → ITOPS vẫn TCP nhưng votam→vpn5 là UDP
           ↓
Nếu vẫn chưa đủ:
  → Đánh giá Option 2B (custom proxy) — cần estimate effort riêng
```

Performance thực tế phụ thuộc nhiều vào: packet loss trên đường ITOPS→vpn5, latency geographic, và loại traffic (SSH vs file transfer). Đo trước, optimize sau.

---

## Quyết định thực tế (2026-06-19)

**Đã chọn: Option 2B — Custom Go relay (`relay-vpn5/`).**

Lý do bỏ qua Kiểu 1 (standard derper) và đi thẳng vào Option 2B:

- `relay-vpn5/` đã được implement xong (Go code, Dockerfile, docker-compose.yml, traefik config)
- Kiểu 1 (standard derper) cần thêm entry vào `config/derp.yaml` và headscale DERP map — relay-vpn5 không cần (dùng DERP protocol nhưng không đăng ký với headscale map)
- Cả hai đều qua Traefik port 443 — chi phí deploy tương đương

**Trạng thái deploy:**

| Hạng mục | Trạng thái |
|----------|-----------|
| Code relay-vpn5 | ✅ Hoàn chỉnh trong repo |
| Workflow `deploy-relay-vpn5.yml` | ✅ Đã fix 3 bug (SSH user, Traefik logic, sudo) |
| GitHub Secrets | ✅ `SSH_HOST_VPN5`, `SSH_USER_VPN5` đã set |
| Deploy key trên server | Cần thêm thủ công (lần đầu) |
| Port UDP 3478 | Cần mở trên firewall nhà cung cấp |
| Port UDP 41641 | Cần mở trên firewall nhà cung cấp |

> **Cập nhật 2026-07-04:** Kế hoạch deploy `relay-vpn5/` ở trên không được
> tiếp tục lâu dài — domain `vpn5.hangocthanh.io.vn` bị cutover sang instance
> `derper2` trên vpn4 trước khi hoàn thiện, rồi bản thân cutover đó cũng bị
> retire ngày 2026-07-03 (xem banner đầu tài liệu). `relay-vpn5/` vẫn còn
> trong repo `deployHeadscale` nhưng ở trạng thái không hoạt động.

Chi tiết deploy: xem [DEPLOY-DERP-EXISTING-DOCKER.md — Kịch bản C](DEPLOY-DERP-EXISTING-DOCKER.md#kịch-bản-c--custom-go-relay-vpn5).
