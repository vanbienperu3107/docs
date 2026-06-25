# Plan: Self-host Tailscale với Headscale

## Tổng quan kiến trúc

```
┌─────────────────────────────────────────────────────┐
│                    VPS / Server                      │
│                                                      │
│  ┌──────────────┐   ┌──────────────┐                │
│  │  Headscale    │   │  DERP Server │                │
│  │  (control)    │   │  (embedded)  │                │
│  │  :443 TCP     │   │  :3478 UDP   │                │
│  └──────┬───────┘   └──────┬───────┘                │
│         │                   │                        │
│  ┌──────┴───────────────────┴───────┐                │
│  │       Caddy reverse proxy        │                │
│  │       headscale.domain.com       │                │
│  └──────────────────────────────────┘                │
└─────────────────────────────────────────────────────┘
         ▲                    ▲
         │ HTTPS              │ DERP relay
         │                    │
    ┌────┴────┐          ┌────┴────┐
    │ Client A │◄────────►│ Client B │
    │ (proxy?) │  direct  │          │
    └─────────┘  or DERP  └─────────┘
```

Tailscale mặc định dùng `controlplane.tailscale.com` + DERP servers của Tailscale Inc. Self-host nghĩa là thay cả hai bằng server của mình.

---

## Yêu cầu

| Thành phần | Tối thiểu |
|------------|-----------|
| VPS | 1 vCPU, 512MB RAM, public IP |
| OS | Ubuntu 22.04+ / Debian 12+ |
| Domain | 1 domain/subdomain (ví dụ: `hs.yourdomain.com`) |
| Ports mở | TCP 80, 443 — UDP 3478 |
| SSL | Tự động qua Caddy hoặc Let's Encrypt |

---

## Bước 1: Cài đặt Headscale trên VPS

### 1.1 Tạo thư mục

```bash
sudo mkdir -p /etc/headscale
sudo mkdir -p /var/lib/headscale
```

### 1.2 Docker Compose

Tạo file `/opt/headscale/docker-compose.yml`:

```yaml
version: "3.9"

services:
  headscale:
    image: headscale/headscale:0.28.0
    container_name: headscale
    restart: unless-stopped
    command: serve
    volumes:
      - /etc/headscale:/etc/headscale
      - /var/lib/headscale:/var/lib/headscale
      - /var/run/headscale:/var/run/headscale
    ports:
      - "8080:8080"       # HTTP API (behind reverse proxy)
      - "3478:3478/udp"   # STUN
      - "9090:9090"       # Metrics (optional)
    sysctls:
      - net.ipv4.ip_forward=1
      - net.ipv6.conf.all.forwarding=1

  caddy:
    image: caddy:2
    container_name: caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config

volumes:
  caddy_data:
  caddy_config:
```

### 1.3 Caddyfile (reverse proxy + auto TLS)

Tạo file `/opt/headscale/Caddyfile`:

```
hs.yourdomain.com {
    reverse_proxy headscale:8080
}
```

### 1.4 Config Headscale

Tạo file `/etc/headscale/config.yaml`:

```yaml
# === Server ===
server_url: https://hs.yourdomain.com
listen_addr: 0.0.0.0:8080
metrics_listen_addr: 0.0.0.0:9090
grpc_listen_addr: 0.0.0.0:50443
grpc_allow_insecure: false

noise:
  private_key_path: /var/lib/headscale/noise_private.key

# === IP Allocation ===
prefixes:
  v4: 100.64.0.0/10
  v6: fd7a:115c:a1e0::/48
  allocation: sequential

# === DERP (embedded — self-hosted relay) ===
derp:
  server:
    enabled: true
    region_id: 999
    region_code: "myderp"
    region_name: "My DERP Server"
    verify_clients: true
    stun_listen_addr: "0.0.0.0:3478"
    private_key_path: /var/lib/headscale/derp_server_private.key
    automatically_add_embedded_derp_region: true
    ipv4: YOUR_SERVER_PUBLIC_IP    # ← thay bằng IP thật
    # ipv6: YOUR_IPV6              # ← nếu có

  # Tắt DERP servers của Tailscale (full self-host)
  urls: []
  paths: []
  auto_update_enabled: false

# === Node ===
node:
  expiry: 0    # không tự hết hạn
  ephemeral:
    inactivity_timeout: 30m
  routes:
    ha:
      probe_interval: 10s
      probe_timeout: 5s

# === Database (SQLite) ===
database:
  type: sqlite
  sqlite:
    path: /var/lib/headscale/db.sqlite
    write_ahead_log: true

# === DNS ===
dns:
  magic_dns: true
  base_domain: tail.yourdomain.com    # ← domain cho MagicDNS
  override_local_dns: true
  nameservers:
    global:
      - 1.1.1.1
      - 8.8.8.8
    split: {}
  search_domains: []
  extra_records: []

# === ACL Policy ===
policy:
  mode: file
  path: /etc/headscale/acl.json

# === Logging ===
log:
  level: info
  format: text

# === Tắt gửi log về Tailscale Inc ===
logtail:
  enabled: false

# === Misc ===
disable_check_updates: true
randomize_client_port: false

# === Unix socket ===
unix_socket: /var/run/headscale/headscale.sock
unix_socket_permission: "0770"
```

### 1.5 ACL Policy cơ bản

Tạo file `/etc/headscale/acl.json`:

```json
{
  "acls": [
    {
      "action": "accept",
      "src": ["*"],
      "dst": ["*:*"]
    }
  ]
}
```

> Cho phép tất cả node nói chuyện với nhau. Siết lại sau khi mọi thứ hoạt động.

---

## Bước 2: Khởi động

```bash
cd /opt/headscale
docker compose up -d

# Chờ ~30s cho Caddy lấy cert, rồi kiểm tra
curl -k https://hs.yourdomain.com/health
# → {"status":"ok"} hoặc tương tự
```

---

## Bước 3: Tạo user và pre-auth key

```bash
# Tạo user
docker exec headscale headscale users create myuser

# Tạo pre-auth key (dùng 1 lần, hết hạn sau 1 giờ)
docker exec headscale headscale preauthkeys create \
  --user myuser \
  --reusable \
  --expiration 24h

# Output: pre-auth key dạng: hskey-xxxxxxxxxxxxxxxxx
```

---

## Bước 4: Kết nối Client

### Linux

```bash
# Cài Tailscale client bình thường
curl -fsSL https://tailscale.com/install.sh | sh

# Trỏ về Headscale server
sudo tailscale up \
  --login-server=https://hs.yourdomain.com \
  --authkey=hskey-xxxxxxxxxxxxxxxxx
```

### Windows

```powershell
# Mở Command Prompt (Admin)
tailscale login --login-server=https://hs.yourdomain.com

# Hoặc dùng authkey
tailscale up --login-server=https://hs.yourdomain.com --authkey=hskey-xxx
```

### macOS

```bash
tailscale login --login-server=https://hs.yourdomain.com
```

### Android

Cài Tailscale từ Play Store → Settings → thay `Control server URL` bằng `https://hs.yourdomain.com` → đăng nhập.

### Custom build (dự án này)

Nếu dùng Tailscale custom build, có thể hardcode `--login-server` hoặc đọc từ config file.

---

## Bước 5: Verify

```bash
# Trên server — xem danh sách nodes
docker exec headscale headscale nodes list

# Trên client — kiểm tra status
tailscale status

# Test connectivity giữa 2 nodes
ping 100.64.0.2    # IP Tailscale của node kia
```

---

## Kết hợp với Proxy Patch

Khi đã self-host xong, kết hợp với `proxy.conf` patch (xem `proxy-patch-plan.md`):

```json
{
  "enabled": true,
  "httpProxy": "http://your-corporate-proxy:8080",
  "httpsProxy": "http://your-corporate-proxy:8080"
}
```

Flow hoàn chỉnh:

```
Client
  │
  ├─ Control plane ──→ HTTP proxy ──→ Headscale (self-hosted)
  ├─ DERP relay    ──→ HTTP proxy ──→ DERP embedded (self-hosted)
  ├─ Logs          ──→ (tắt — logtail.enabled: false)
  └─ Direct P2P    ──→ UDP (không qua proxy, fallback DERP nếu bị block)
```

---

## Bảo trì

| Task | Lệnh |
|------|-------|
| Xem nodes | `docker exec headscale headscale nodes list` |
| Xóa node | `docker exec headscale headscale nodes delete -i <ID>` |
| Tạo thêm user | `docker exec headscale headscale users create <name>` |
| Tạo pre-auth key | `docker exec headscale headscale preauthkeys create --user <name> --expiration 24h` |
| Xem routes | `docker exec headscale headscale routes list` |
| Backup database | `cp /var/lib/headscale/db.sqlite /backup/headscale-$(date +%F).sqlite` |
| Update Headscale | Đổi image tag trong docker-compose.yml → `docker compose pull && docker compose up -d` |
| Xem logs | `docker logs -f headscale` |

---

## Hardening (sau khi hoạt động)

1. **Siết ACL** — thay `"src": ["*"]` bằng user/group cụ thể
2. **OIDC** — bật SSO qua Google, GitHub, Authelia... (xem config mẫu trong `config.yaml`)
3. **Firewall** — chỉ mở TCP 80/443, UDP 3478. Đóng 8080, 9090, 50443 khỏi public
4. **Backup tự động** — cron job backup `db.sqlite` + `/etc/headscale/`
5. **Monitoring** — Prometheus scrape `:9090/metrics`
