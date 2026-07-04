<!-- markdownlint-disable MD060 -->
# Sequence diagram — ITOPS kết nối qua vpn5 DERP

> ⚠️ **TRẠNG THÁI 2026-07-04 — TÀI LIỆU LỊCH SỬ.** Region vpn5 mô tả trong
> sequence diagram này (sslh → Traefik → `derper-vpn5` trên 204.199.161.89)
> đã ngừng hoạt động: domain `vpn5.hangocthanh.io.vn` cutover sang instance
> `derper2` trên vpn4 (region 1002/1004, "vpn5-replay") ngày 2026-07-02→03,
> rồi chính `vpn5-replay` cũng **RETIRE ngày 2026-07-03** (derper2 nghe port
> 8443, itop proxy chỉ `CONNECT :443` nên client ITOPS không bao giờ tới
> được). Toàn bộ traffic ITOPS hiện đi qua **vpn4 (region 1001), cổng 443**,
> và `vpn5` đã bị xóa khỏi DB dashboard.
>
> Cơ chế TCP-only / DERP relay qua sslh→Traefik→derper mô tả bên dưới **vẫn
> đúng về nguyên lý** cho bất kỳ region DERP nào đứng sau reverse proxy tương
> tự — chỉ khác hostname/region ID cụ thể. Giữ lại làm tài liệu tham khảo
> kiến trúc.

ITOPS chỉ dùng được TCP 80/443. Sơ đồ dưới mô tả toàn bộ luồng từ lúc Tailscale khởi động trên ITOPS đến khi traffic được relay qua vpn5 (lịch sử — xem trạng thái hiện tại ở banner trên).

---

## Sơ đồ đầy đủ

```mermaid
sequenceDiagram
    autonumber

    participant HS  as Headscale (vpn2)<br/>control plane
    participant IT  as ITOPS Client<br/>Tailscale — TCP 80/443 only
    participant SL  as sslh<br/>vpn5 :443 (host network)
    participant TR  as Traefik<br/>127.0.0.1:8443
    participant DR  as derper-vpn5<br/>pangolin_network :8080
    participant OT  as Other Client<br/>Tailscale bình thường

    rect rgb(230, 240, 255)
        Note over IT,HS: [A] Khởi động — lấy DERP map
        IT->>HS: Đăng ký / auth (HTTPS :443)
        HS-->>IT: DERP map: region 1002 vpn5<br/>hostname=vpn5.hangocthanh.io.vn, derpport=443
    end

    rect rgb(255, 235, 230)
        Note over IT,OT: [B] Thử kết nối trực tiếp P2P — thất bại
        IT->>OT: STUN probe (UDP :3478)
        Note over IT: ❌ Firewall ITOPS block UDP<br/>→ không đo được latency STUN<br/>→ không NAT traversal được
        IT->>OT: Direct UDP WireGuard
        Note over IT: ❌ Block — fallback to DERP relay
    end

    rect rgb(230, 255, 235)
        Note over IT,DR: [C] Kết nối DERP qua TCP :443
        IT->>SL: TCP :443<br/>TLS ClientHello<br/>SNI = vpn5.hangocthanh.io.vn

        Note over SL: Nhận diện protocol = TLS<br/>→ route tới Traefik

        SL->>TR: TCP → 127.0.0.1:8443<br/>Proxy Protocol v2<br/>(giữ nguyên src IP của ITOPS)

        Note over TR: Terminate TLS<br/>Đọc Host header<br/>Match rule: Host(vpn5.hangocthanh.io.vn)<br/>→ upstream = derper-vpn5:8080

        TR->>DR: HTTP/1.1 GET /derp<br/>(plain HTTP, internal Docker network)

        DR-->>TR: HTTP 200 + DERP handshake<br/>(long-lived connection)
        TR-->>SL: forward
        SL-->>IT: TLS handshake complete

        Note over IT,DR: ✅ DERP tunnel thiết lập<br/>toàn bộ đi trên TCP :443
    end

    rect rgb(255, 250, 220)
        Note over OT,DR: [D] Other Client cũng kết nối DERP (luôn là TCP)
        OT->>DR: TCP :443 → DERP session<br/>(DERP relay luôn dùng TCP — UDP chỉ cho STUN/P2P probe)
        DR-->>OT: Connected to region vpn5-us
    end

    rect rgb(240, 230, 255)
        Note over IT,OT: [E] Relay traffic — DERP forward giữa 2 TCP conn sẵn có
        IT->>DR: WireGuard packet (encrypted)<br/>đến Other Client — qua TCP conn của ITOPS
        DR->>OT: Forward packet — qua TCP conn của Other Client
        OT->>DR: WireGuard packet (encrypted)<br/>đến ITOPS — qua TCP conn của Other Client
        DR->>IT: Forward packet — qua TCP conn của ITOPS
        Note over IT,OT: 🔒 End-to-end WireGuard encryption<br/>derper-vpn5 chỉ forward blob, KHÔNG đọc được nội dung<br/>UDP :3478 (STUN) hoàn toàn riêng — chỉ để đo latency &amp; probe P2P
    end
```

---

## Giải thích từng bước

| Bước | Mô tả |
|------|-------|
| **[A] DERP map** | Tailscale lấy danh sách DERP region từ Headscale. vpn5 có `derpport: 443` nên client biết dùng port 443. |
| **[B] P2P thất bại** | ITOPS firewall block UDP → không STUN được, không direct WireGuard được → buộc dùng DERP relay. |
| **[C1] sslh** | sslh lắng nghe port 443 trên host (network_mode: host). Nhận TLS ClientHello với SNI `vpn5.hangocthanh.io.vn`, route tới Traefik qua Proxy Protocol v2 (giữ IP gốc). |
| **[C2] Traefik** | Terminate TLS (cert Let's Encrypt do Cloudflare DNS-01 cấp). Đọc Host header → match router `vpn5.hangocthanh.io.vn` → forward HTTP đến `derper-vpn5:8080` trong `pangolin_network`. |
| **[C3] derper-vpn5** | Nhận HTTP connection, thiết lập DERP session. Connection là long-lived HTTP (tương tự WebSocket upgrade). |
| **[D] Other Client** | Other Client kết nối DERP qua **TCP:443** — DERP relay luôn là TCP cả hai chiều. UDP:3478 (STUN) chỉ dùng riêng để đo latency và thử P2P, không liên quan đến relay. |
| **[E] Relay** | derper-vpn5 **không dial ra** phía Other Client. Cả hai client đã tự connect vào, DERP chỉ forward packet giữa 2 TCP connection đang mở sẵn. **Không giải mã được** — forward nguyên blob WireGuard. |

---

## Luồng cert (1 lần duy nhất khi deploy)

```mermaid
sequenceDiagram
    participant TR  as Traefik (pan-traefik)
    participant CF  as Cloudflare DNS API
    participant LE  as Let's Encrypt ACME

    Note over TR: Deploy lần đầu — chưa có cert vpn5

    TR->>LE: Yêu cầu cert cho vpn5.hangocthanh.io.vn
    LE-->>TR: DNS-01 challenge token
    TR->>CF: Tạo TXT record _acme-challenge.vpn5.hangocthanh.io.vn
    CF-->>TR: Record created
    LE->>CF: Verify TXT record
    CF-->>LE: ✅ Valid
    LE-->>TR: Cert issued (90 ngày)
    Note over TR: Cert lưu vào /letsencrypt/acme.json<br/>Tự gia hạn trước khi hết hạn<br/>Không cần port 80 hay 443 để issue
```

**Lý do dùng DNS-01 thay HTTP-01:** Port 80 của vpn5 bị Pangolin chiếm → không thể dùng HTTP-01 challenge thông thường. Cloudflare DNS-01 hoạt động hoàn toàn độc lập với port.

---

## Điểm khác biệt so với vpn3/vpn4

| | vpn3 / vpn4 | vpn5 |
|-|------------|------|
| Port DERP | 443 trực tiếp | 443 qua sslh → Traefik |
| TLS | derper tự lấy cert (HTTP-01) | Traefik lấy cert (DNS-01 Cloudflare) |
| DERP container | HTTP**S** port 443 | HTTP port 8080 (nội bộ) |
| STUN | UDP :3478 direct | UDP :3478 direct (ITOPS không dùng được) |
| Tương thích ITOPS | ✅ Có | ✅ Có (cùng port 443) |
