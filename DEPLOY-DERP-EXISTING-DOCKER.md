<!-- markdownlint-disable MD060 -->
# Thêm DERP node trên server đã có Docker

Tài liệu này dành cho trường hợp server đích **đã cài sẵn Docker** và thường có thêm các service khác đang chạy. Hai kịch bản thường gặp:

| Kịch bản | Port 80/443 | Giải pháp |
|----------|-------------|-----------|
| **A — Docker có sẵn, server sạch** | Còn trống | Triển khai giống vpn3/vpn4 — chỉ bỏ bước cài Docker |
| **B — Docker + stack khác chiếm port** | Bị chiếm | Route theo domain qua reverse proxy sẵn có (port 443 chuẩn), dùng standard `derper` |
| **C — Docker + stack khác chiếm port** | Bị chiếm | Route qua reverse proxy, dùng **custom Go relay** (DERP-TCP + WireGuard-UDP split) |

> **Tại sao không dùng custom port 4443?** Nếu có bất kỳ client nào chỉ được phép dùng port 80 và 443 (hạn chế firewall doanh nghiệp, ITOPS, v.v.), custom port sẽ bị block hoàn toàn — client đó không thể relay qua node này. DERP **phải** ở port 443 để đảm bảo mọi client đều kết nối được. Tài liệu này ghi lại kinh nghiệm từ vpn5 (204.199.161.89) — server đã có Pangolin/Traefik/sslh chiếm trọn port 80 và 443.
>
> **vpn5 dùng Kịch bản C.** Kịch bản A/B vẫn đúng cho node dùng binary `derper` tiêu chuẩn. Xem [Kịch bản C](#kịch-bản-c--custom-go-relay-vpn5) cho hướng dẫn triển khai relay-vpn5 thực tế.
>
> **Cập nhật 2026-07-04 — đọc trước khi làm theo tài liệu này:**
>
> 1. **vpn5 đã bị RETIRE ngày 2026-07-03 và bị xóa hẳn khỏi DB** (hợp nhất vào vpn4:443). Toàn bộ ví dụ
>    vpn5/Kịch bản C dưới đây giờ chỉ còn giá trị **tham khảo kiến trúc** (pattern route qua reverse proxy
>    sẵn có khi port 80/443 bị chiếm) — không còn server vpn5 nào đang chạy.
> 2. **Không còn file `config/derp.yaml`** — đã xóa khỏi repo. DERPMap có **nguồn duy nhất là DB**
>    (`derp_servers` trên Neon), phục vụ qua `GET /derpmap.json` (api-center/derp-backend), headscale tự
>    poll (~10s, `auto_update_enabled: true`, `derp.paths: []`). Thêm/sửa/xóa region làm qua **Dashboard
>    DERP UI hoặc API** (`PATCH`/`POST`/`DELETE /api/derp/...`) — mọi bước "sửa `config/derp.yaml`" trong
>    tài liệu này (Bước 6, mục Server migration) đã **superseded**, xem
>    [`derp-management.md`](derp-management.md).
> 3. **CI/CD deploy relay không còn hardcode từng node** (kiểu `deploy-derp-vpn5.yml` bên dưới). Pattern
>    hiện hành là workflow `module-derp-relay` (repo TailscaleRemote): job `discover` đọc `/derpmap.json`
>    rồi dựng `matrix` từ danh sách node trong DB, job `deploy-relay` deploy từng node theo matrix, tự tra
>    SSH creds qua secrets `VPN{N}_HOST`/`VPN{N}_USER`/`VPN{N}_SSH_KEY`. Thêm node mới = thêm vào DB qua
>    Dashboard + khai 3 secret tương ứng — không cần viết workflow riêng như hướng dẫn Bước 5 dưới đây.

---

## Bước 0 — Kiểm tra thực tế trước khi làm

SSH vào server mới, chạy các lệnh sau để xác định kịch bản:

```bash
# Phiên bản Docker (cần ≥ 20.10)
docker --version
docker compose version

# User hiện tại có quyền gì
id
sudo -n true 2>&1 && echo "sudo OK (passwordless)" || echo "sudo cần password"

# Port nào đang bị chiếm
ss -tlnp | grep -E ':80|:443|:3478'

# Container nào đang chạy
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Ports}}'
```

**Đọc kết quả:**

- Port 80 và 443 đều **không có** → Kịch bản A.
- Port 80 hoặc 443 bị chiếm bởi container/process khác → **Kịch bản B**.
- `sudo` cần password và user không phải root → Ghi nhớ để điều chỉnh deploy script (deploy sẽ chỉ dùng lệnh docker, không dùng sudo).

---

## Kịch bản A — Server sạch, chỉ cần bỏ qua cài Docker

Nếu server đã có Docker nhưng không có service nào chiếm port 80/443:

1. **Bỏ qua** phần cài Docker trong deploy script (workflow tự phát hiện `docker` đã có).
2. Làm theo [hướng dẫn DERP thêm node thông thường](CICD.md) — giống hệt vpn3/vpn4.
3. Lưu ý: nếu user SSH không phải `root`, kiểm tra user có trong nhóm `docker` chưa:

   ```bash
   groups   # phải thấy "docker" trong danh sách
   # Nếu chưa có:
   sudo usermod -aG docker $USER && newgrp docker
   ```

Không cần đọc thêm — phần dưới chỉ dành cho Kịch bản B.

---

## Kịch bản B — Port 80/443 bị chiếm bởi stack khác

### Nguyên lý: route theo domain qua reverse proxy sẵn có

Khi port 80 và 443 đã bị stack khác chiếm, **không cần tranh port** — nếu server có sẵn reverse proxy (Traefik, Nginx, Caddy…), ta thêm một domain route mới để nó forward traffic `vpnX.hangocthanh.io.vn` vào DERP container. Đây là pattern chuẩn của mọi reverse proxy:

Ví dụ với Pangolin/Traefik (vpn5):

```text
Client → vpn5.hangocthanh.io.vn:443 (TCP, kể cả ITOPS/firewall hạn chế)
  → sslh (host network, port 443)
      → Traefik (127.0.0.1:8443, proxy protocol v2)
          → derper container (pangolin_network, HTTP port 8080)

Client → vpn5.hangocthanh.io.vn:3478/UDP (STUN — chỉ client có UDP)
  → derper container trực tiếp
```

**Ưu điểm:**

- DERP ở port 443 chuẩn → mọi client đều kết nối được, kể cả ITOPS
- Traefik đã có Cloudflare DNS API token → tự xin cert Let's Encrypt cho domain DERP
- Không cần acme.sh riêng
- Không xung đột port

**Một điều cần làm 1 lần:** đổi Traefik từ `file.filename` → `file.directory` để có thể thêm config DERP vào file riêng mà không sửa chung file cũ của Pangolin. Thao tác này cần restart container `pan-traefik` (~3s downtime).

---

### Điều kiện tiên quyết

| Yêu cầu | Ghi chú |
|---------|---------|
| Domain trỏ đúng IP | `nslookup vpnX.hangocthanh.io.vn` ra IP server |
| Port 3478/UDP mở | Firewall/security group nhà cung cấp (cho client có UDP) |
| Port 4443/TCP | **Không cần** mở — DERP dùng 443 qua reverse proxy |
| Reverse proxy đang chạy | Traefik, Nginx, Caddy, v.v. — bất kỳ loại nào route được theo domain |
| Reverse proxy có TLS/cert | Phải xử lý HTTPS cho `vpnX.hangocthanh.io.vn` (Let's Encrypt hoặc cert thủ công) |
| Deploy key | Từ các node trước (`C:\Users\Hoanglong\keys\deploy_key`) |

Kiểm tra Traefik đang có Cloudflare token:

```bash
docker inspect pan-traefik | grep CLOUDFLARE
```

---

### Bước 1 — Thêm deploy key vào server mới (1 lần)

Deploy key đã dùng cho vpn3/vpn4. Chỉ cần thêm public key vào server mới bằng SSH password lần đầu này:

```bash
# Trên máy Windows — xem public key
cat C:\Users\Hoanglong\keys\deploy_key.pub
```

SSH vào server bằng password, thêm key:

```bash
# Trên server
echo "ssh-ed25519 AAAA... github-actions-deploy" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

Test key từ Git Bash:

```bash
ssh -i /c/Users/Hoanglong/keys/deploy_key \
    -o UserKnownHostsFile=/c/Users/Hoanglong/keys/known_hosts \
    userhoang@204.199.161.89 "echo OK"
```

---

### Bước 2 — Thêm GitHub Secrets

```powershell
gh secret set SSH_HOST_VPN5 --repo vanbienperu3107/deployHeadscale --body "204.199.161.89"
gh secret set SSH_USER_VPN5 --repo vanbienperu3107/deployHeadscale --body "userhoang"
# SSH_KEY và SSH_PORT dùng chung với các node cũ — không cần set lại
```

Kiểm tra:

```powershell
gh secret list --repo vanbienperu3107/deployHeadscale
# Phải thấy: SSH_HOST_VPN5, SSH_USER_VPN5
```

---

### Bước 3 — Tạo `derp-vpn5/docker-compose.yml`

DERP chạy HTTP thuần (không TLS) ở port 8080 nội bộ. Traefik đảm nhận TLS.
Container join `pangolin_network` để Traefik có thể proxy đến nó.

```yaml
# derp-vpn5/docker-compose.yml
services:
  derper:
    build:
      context: ../derp-vpn3        # Tái dùng Dockerfile.derper đã có
      dockerfile: Dockerfile.derper
    container_name: derper-vpn5
    restart: unless-stopped
    command:
      - --hostname=vpn5.hangocthanh.io.vn
      - --a=:8080                  # HTTP nội bộ, Traefik xử lý TLS bên ngoài
      - --certmode=disable         # Không tự lấy cert — Traefik lo
      - --stun
      - --stun-port=3478
      - --verify-clients=false
    ports:
      - "3478:3478/udp"            # STUN — client có UDP dùng được; ITOPS bỏ qua
      # Port 8080 KHÔNG expose ra ngoài — chỉ Traefik trong pangolin_network reach được
    networks:
      - pangolin_net               # Phải cùng network với Traefik/gerbil

networks:
  pangolin_net:
    external: true
    name: pangolin_network         # Tên network thật của Pangolin stack
```

> **Tại sao port 8080 không expose?** Traefik kết nối DERP qua Docker internal network — an toàn hơn và không chiếm port host.

---

### Bước 4 — Tạo Traefik dynamic config cho DERP

Traefik đọc config từ file, tự reload khi file thay đổi (không cần restart).

```yaml
# derp-vpn5/traefik-derp-vpn5.yml
# File này sẽ được deploy script copy vào thư mục dynamic config của Traefik.
http:
  routers:
    derp-vpn5:
      rule: "Host(`vpn5.hangocthanh.io.vn`)"
      entryPoints:
        - websecure
      service: derp-vpn5
      tls:
        certResolver: letsencrypt   # Traefik tự xin cert qua Cloudflare DNS-01

  services:
    derp-vpn5:
      loadBalancer:
        servers:
          - url: "http://derper-vpn5:8080"
        passHostHeader: true
```

---

### Bước 5 — Tạo workflow CI/CD

Tạo `.github/workflows/deploy-derp-vpn5.yml`:

```yaml
name: Deploy DERP (vpn5)

on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]
    branches: [main]
  workflow_dispatch:

concurrency:
  group: deploy-derp-vpn5
  cancel-in-progress: false

jobs:
  deploy-derp:
    name: Deploy DERP relay to vpn5
    runs-on: ubuntu-latest
    if: ${{ github.event_name == 'workflow_dispatch' || github.event.workflow_run.conclusion == 'success' }}
    steps:
      - name: SSH vao vpn5 va deploy DERP relay
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.SSH_HOST_VPN5 }}
          username: ${{ secrets.SSH_USER_VPN5 }}
          key: ${{ secrets.SSH_KEY }}
          port: ${{ secrets.SSH_PORT || '22' }}
          envs: REPO_URL
          script_stop: true
          command_timeout: 30m
          script: |
            set -e
            # userhoang: trong docker group (không cần sudo cho docker),
            # DEPLOY_PATH trong $HOME (không cần sudo cho mkdir/git).
            DEPLOY_PATH="${HOME}/opt/deployHeadscale"
            PANGOLIN_TRAEFIK_DIR="${HOME}/opt/pangolin/config/traefik"

            echo "==> [1/6] Kiem tra docker"
            command -v docker >/dev/null 2>&1 || { echo "ERROR: docker chua co"; exit 1; }
            docker info >/dev/null 2>&1       || { echo "ERROR: docker daemon chua chay"; exit 1; }

            echo "==> [2/6] Clone/cap nhat repo"
            mkdir -p "$(dirname "$DEPLOY_PATH")"
            if [ ! -d "$DEPLOY_PATH/.git" ]; then
              git clone "$REPO_URL" "$DEPLOY_PATH"
            fi
            cd "$DEPLOY_PATH"
            git config --global --add safe.directory "$DEPLOY_PATH" || true
            git fetch --all --prune
            git reset --hard origin/main

            echo "==> [3/6] Khoi dong DERP container (pangolin_network)"
            cd "$DEPLOY_PATH/derp-vpn5"
            docker compose pull 2>/dev/null || true
            docker compose up -d --build --force-recreate --remove-orphans

            echo "==> [4/6] Cau hinh Traefik doc tu directory (lam 1 lan)"
            # Doi tu file.filename sang file.directory de traefik-derp-vpn5.yml
            # co the nap doc lap ma khong anh huong config Pangolin hien tai.
            TRAEFIK_CFG="${PANGOLIN_TRAEFIK_DIR}/traefik_config.yml"
            DYNAMIC_DIR="${PANGOLIN_TRAEFIK_DIR}/dynamic"
            if ! grep -q "directory:" "$TRAEFIK_CFG" 2>/dev/null; then
              echo "  Doi Traefik tu filename sang directory..."
              mkdir -p "$DYNAMIC_DIR"
              # Di chuyen file hien tai vao directory (neu chua co)
              if [ -f "${PANGOLIN_TRAEFIK_DIR}/dynamic_config.yml" ] && \
                 [ ! -f "${DYNAMIC_DIR}/dynamic_config.yml" ]; then
                cp "${PANGOLIN_TRAEFIK_DIR}/dynamic_config.yml" "${DYNAMIC_DIR}/dynamic_config.yml"
              fi
              # Sua traefik_config.yml: thay filename -> directory
              sed -i "s|filename: /etc/traefik/dynamic_config.yml|directory: /etc/traefik/dynamic|g" "$TRAEFIK_CFG"
              echo "  Restart pan-traefik de ap dung static config moi..."
              docker restart pan-traefik
              sleep 5
            else
              echo "  Traefik da dung directory mode, bo qua."
            fi

            echo "==> [5/6] Deploy Traefik dynamic config cho DERP"
            mkdir -p "$DYNAMIC_DIR"
            cp "$DEPLOY_PATH/derp-vpn5/traefik-derp-vpn5.yml" "$DYNAMIC_DIR/traefik-derp-vpn5.yml"
            echo "  Traefik tu dong reload trong vai giay..."
            sleep 3

            echo "==> [6/6] Kiem tra health"
            sleep 5
            docker compose ps
            docker logs --tail 20 derper-vpn5 2>&1 || true

            # Traefik can ~30-60s lan dau xin cert tu Let's Encrypt qua Cloudflare DNS-01.
            echo "  Doi DERP san sang tren port 443 (toi da 90s, lan dau xin cert)..."
            for i in $(seq 1 15); do
              CODE=$(curl -sk -o /dev/null -w "%{http_code}" \
                "https://vpn5.hangocthanh.io.vn/derp/probe" 2>/dev/null || echo 000)
              echo "  /derp/probe: HTTP $CODE (lan $i)"
              [ "$CODE" = "200" ] && break
              sleep 6
            done
            echo "  Ket qua cuoi: HTTP $CODE"
        env:
          REPO_URL: https://github.com/vanbienperu3107/deployHeadscale.git
```

> **Bước 4 quan trọng — chỉ chạy 1 lần:** Script kiểm tra nếu Traefik đã ở `directory` mode thì bỏ qua. Lần đầu chạy sẽ restart `pan-traefik` (~3s downtime port 443). Lần sau không restart nữa.

---

### Bước 6 — Cập nhật DERP map (cách hiện hành: qua Dashboard/API, KHÔNG sửa file)

> **Cập nhật 2026-07-04:** `config/derp.yaml` đã bị xóa khỏi repo — cách làm "sửa YAML rồi push" mô tả
> bên dưới **không còn áp dụng được**. Đây là bản giữ lại cho mục đích lịch sử/tham khảo.

Cách hiện hành: mở Dashboard DERP UI (hoặc gọi thẳng API `POST /api/derp/...` — xem
[`derp-management.md`](derp-management.md)) để thêm region mới, dùng `derpport: 443` (chuẩn) như ví dụ
dưới. Thao tác này ghi thẳng vào bảng `derp_servers` (Neon) — `GET /derpmap.json` phản ánh ngay,
headscale tự poll lại (~10s, `auto_update_enabled: true`) và đẩy map mới xuống client, **không cần push
git, không cần reload/restart headscale**.

**Cách làm cũ (lịch sử, trước 2026-07-04 — sửa trực tiếp `config/derp.yaml`, file này đã bị xóa):**

```yaml
# config/derp.yaml — thêm vào cuối (FILE NÀY ĐÃ BỊ XÓA, chỉ còn giá trị tham khảo)
  1002:
    regionid: 1002
    regioncode: "vpn5-us"
    regionname: "VPN5 US"
    nodes:
      - name: "vpn5-us-1"
        regionid: 1002
        hostname: "vpn5.hangocthanh.io.vn"
        ipv4: "204.199.161.89"
        stunport: 3478
        derpport: 443
```

Push thay đổi lên main → workflow `deploy.yml` (vpn2/headscale) tự chạy → headscale reload DERP map.

---

### Bước 7 — Mở port trên firewall

| Port | Protocol | Cần mở? | Ghi chú |
|------|----------|---------|---------|
| 443 | TCP | ✅ Đã mở | DERP đi nhờ Pangolin, không cần mở thêm |
| 3478 | UDP | ✅ Cần mở | STUN cho client có UDP (ITOPS không dùng được nhưng client thường thì được) |
| 80 | TCP | ✅ Đã mở | Pangolin dùng |

---

### Bước 8 — Deploy và xác nhận

```powershell
cd C:\Users\Hoanglong\deployHeadscale
git add derp-vpn5/ .github/workflows/deploy-derp-vpn5.yml
git commit -m "feat: add vpn5 DERP node via Traefik (port 443, pangolin_network)"
git push origin main
```

> Ví dụ trên giữ nguyên bối cảnh lịch sử của vpn5 (đã retire) nên không còn `config/derp.yaml` trong
> danh sách file add — file đó đã bị xóa. Với node mới hôm nay, chỉ cần add thư mục deploy + workflow
> (nếu tự viết riêng theo mẫu cũ) hoặc không cần add gì thêm nếu dùng workflow `module-derp-relay` dùng
> chung (xem callout đầu trang) — thêm node vào DB qua Dashboard là đủ để job `discover`/`deploy-relay`
> tự nhận diện ở lần chạy tiếp theo.

Theo dõi:

```powershell
gh run watch --repo vanbienperu3107/deployHeadscale
```

Trình tự đúng (lịch sử — pattern hardcode per-node như dưới đã superseded bởi `module-derp-relay`
discover+matrix, xem callout đầu trang):

1. **CI** → xanh ✅
2. **Deploy DERP (vpn5)** → SSH vào vpn5 → start `derper-vpn5` → copy Traefik config → (lần đầu) restart `pan-traefik` → Traefik xin cert cho `vpn5.hangocthanh.io.vn` qua Cloudflare (~30–60s) → `/derp/probe` HTTP 200
3. **Thêm region vào DERPMap** → làm qua Dashboard/API (Bước 6) → `/derpmap.json` cập nhật ngay → headscale tự poll (~10s) → vpn5 xuất hiện trong DERP map (không còn bước "headscale reload derp.yaml" thủ công)

Xác nhận DERP hoạt động:

```bash
# Từ máy ITOPS (chỉ có TCP 80/443)
curl -v https://vpn5.hangocthanh.io.vn/derp/probe
# HTTP 200 = DERP sẵn sàng

# Từ máy có đầy đủ port
tailscale netcheck                # thấy vpn5.hangocthanh.io.vn:443 trong latency table
tailscale debug derp              # thấy region vpn5-us
```

---

## Lưu ý về STUN với client bị hạn chế port

STUN (UDP 3478) dùng để:

1. Đo latency chọn DERP relay gần nhất
2. Hỗ trợ NAT traversal (peer-to-peer)

| Loại client | STUN hoạt động? | Ảnh hưởng |
|-------------|-----------------|-----------|
| Client thường | ✅ Có | Chọn relay tối ưu, P2P khi được |
| ITOPS (chỉ TCP 80/443) | ❌ Không | Fallback đo latency qua HTTPS TCP — vẫn chọn relay được nhưng kém chính xác hơn. Mọi traffic relay qua DERP (không P2P). Hoàn toàn bình thường với Tailscale. |

Không cần cấu hình gì thêm — Tailscale tự xử lý fallback.

---

## Khắc phục sự cố

> Bảng dưới đây là bảng sự cố lịch sử ghi lại từ đợt triển khai vpn5 (nay đã retire). Dòng liên quan tới
> `derp.yaml` đã lỗi thời — DERPMap hiện lấy từ DB, không còn file để "deploy lên vpn2/headscale".

| Triệu chứng | Nguyên nhân | Cách sửa |
|-------------|-------------|----------|
| `Permission denied (publickey)` khi deploy | Deploy key chưa vào `authorized_keys` của user | Làm lại [Bước 1](#bước-1--thêm-deploy-key-vào-server-mới-1-lần) |
| `docker: permission denied` | User chưa trong nhóm `docker` | `sudo usermod -aG docker <user>` rồi đăng nhập lại |
| `/derp/probe` trả 000 sau 90s | Traefik chưa xin được cert | Xem log: `docker logs pan-traefik \| grep vpn5` — thường do DNS chưa propagate |
| `/derp/probe` trả 404 | Traefik chưa load `traefik-derp-vpn5.yml` | Kiểm tra file có trong `dynamic/` chưa; xem log Traefik |
| `/derp/probe` trả 502 | Traefik không reach được `derper-vpn5:8080` | `docker inspect derper-vpn5 \| grep Networks` — phải thấy `pangolin_network` |
| Cert error / `tls: no certificates` | Cloudflare token sai hoặc Traefik chưa kịp lấy cert | `docker logs pan-traefik \| grep -i acme` |
| Tailscale không thấy node mới trong relay | Node chưa thêm/chưa `enabled` trong DB `derp_servers` | Kiểm tra trên Dashboard DERP UI hoặc `GET /derpmap.json`; bật `enabled` cho node — headscale tự poll lại trong ~10s (không còn khái niệm "deploy derp.yaml") |
| ITOPS vẫn không connect được | ITOPS firewall cũng block HTTPS đến vpn5? | Test: `curl -v https://vpn5.hangocthanh.io.vn/derp/probe` từ máy ITOPS |
| Các service Pangolin gián đoạn ngắn lần đầu deploy | `pan-traefik` restart khi đổi sang directory mode | Bình thường — chỉ xảy ra 1 lần, ~3s downtime port 443 |

---

## Lưu ý khi server migration

> **Cập nhật 2026-07-04:** quy trình dưới đây viết cho vpn5 (nay đã retire, xóa khỏi DB). Với node đang
> hoạt động hôm nay, bước 3 không còn là "đổi `config/derp.yaml`" (file đã xóa) mà là **sửa IP/hostname
> của node đó trên Dashboard DERP UI (hoặc `PATCH /api/derp/...`)** — DB đổi, `/derpmap.json` đổi theo,
> headscale tự poll lại, không cần push git hay chờ CI/CD headscale.

Nếu phải chuyển sang server mới (IP đổi):

1. `gh secret set SSH_HOST_VPN5 --body "IP_MOI"`
2. Thêm deploy key vào server mới (Bước 1)
3. ~~Đổi `ipv4` trong `config/derp.yaml`~~ → sửa IP node trên Dashboard DERP UI/API + cập nhật DNS A record
4. Push → CI/CD tự deploy (phần deploy container relay; phần DERPMap thì đổi ngay trên Dashboard, không phụ thuộc CI/CD này)
5. Bước đổi Traefik sang `directory` mode sẽ tự chạy lại (vì server mới Pangolin config còn là `filename` mode)

> Chi tiết migration headscale server (vpn2): xem [MIGRATION.md](MIGRATION.md).

---

## Kịch bản C — Custom Go relay (vpn5)

> **RETIRED 2026-07-03:** vpn5 đã bị gỡ bỏ và xóa hẳn khỏi DB (hợp nhất vào vpn4:443). Không còn server
> vpn5 nào đang chạy. Phần dưới đây giữ lại làm **tài liệu kiến trúc tham khảo** cho pattern "custom Go
> relay kết hợp TCP:443 (qua reverse proxy) + UDP:41641" — nếu cần dựng lại một node tương tự trong
> tương lai, đây vẫn là thiết kế đúng, chỉ cần đổi tên/IP/secrets cho node mới.

vpn5 (204.199.161.89) dùng relay tự viết bằng Go thay vì binary `derper` tiêu chuẩn. Relay kết hợp hai kênh:

- **TCP:443 qua Traefik** — nhận DERP connection từ mọi client (kể cả ITOPS chỉ có TCP)
- **UDP:41641** — gửi WireGuard packet trực tiếp tới peer có UDP, tránh TCP Meltdown

Kiến trúc và lý do chọn: xem [`vpn5-architecture-comparison.md`](vpn5-architecture-comparison.md) và [`custom-relay-deep-dive.md`](custom-relay-deep-dive.md).

### Yêu cầu trước khi deploy

| Yêu cầu | Trạng thái |
|---------|-----------|
| DNS `vpn5.hangocthanh.io.vn` → `204.199.161.89` | ✅ Đã trỏ |
| TCP 443 mở | ✅ Có (Pangolin/sslh) |
| UDP 3478 mở | Cần mở trên firewall nhà cung cấp |
| UDP 41641 mở | Cần mở trên firewall nhà cung cấp |
| Deploy key trong `~/.ssh/authorized_keys` của `userhoang` | Cần thêm thủ công lần đầu |
| GitHub Secrets `SSH_HOST_VPN5`, `SSH_USER_VPN5` | ✅ Đã set |

### Thêm deploy key vào server (1 lần)

```bash
# Xem public key
cat C:\Users\Hoanglong\keys\deploy_key.pub

# SSH vào vpn5 bằng password, thêm key
ssh userhoang@204.199.161.89
echo "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIIJVeaeqnnzq8glpfvPU9Dn3IXMZKou8BsHWSliWAsBB github-actions-deploy-headscale" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

Test kết nối:

```bash
ssh -i /c/Users/Hoanglong/keys/deploy_key \
    -o UserKnownHostsFile=/c/Users/Hoanglong/keys/known_hosts \
    userhoang@204.199.161.89 "echo OK"
```

### Deploy

Workflow `deploy-relay-vpn5.yml` chạy thủ công (không tự động sau CI — cần CI pass trước):

```powershell
# Trigger từ máy local
gh workflow run deploy-relay-vpn5.yml --repo vanbienperu3107/deployHeadscale

# Theo dõi
gh run watch --repo vanbienperu3107/deployHeadscale
```

Workflow thực hiện theo thứ tự:

1. Clone/cập nhật repo về `~/deployHeadscale` trên server
2. Tạo preauth key Tailscale qua headscale API, ghi vào `.env`
3. Chuyển Traefik sang `directory` mode + copy `traefik-relay-vpn5.yml` → `dynamic/` (lần đầu restart `pan-traefik` ~3s)
4. `docker compose up --build` — start `relay-vpn5`, `ts-vpn5`, `ping-reporter-vpn5`
5. Kiểm tra `https://vpn5.hangocthanh.io.vn/relay/probe` HTTP 200 và tailscale IP

### Xác nhận hoạt động

```bash
# Relay probe
curl -sv https://vpn5.hangocthanh.io.vn/relay/probe
# HTTP 200 = relay sẵn sàng

# Tailscale thấy vpn5
tailscale netcheck
tailscale status | grep vpn5
```

### Xử lý sự cố relay-vpn5

| Triệu chứng | Nguyên nhân | Cách sửa |
|-------------|-------------|----------|
| `Permission denied (publickey)` | Deploy key chưa trong `authorized_keys` | Thêm thủ công như hướng dẫn ở trên |
| `sudo: a password is required` | Workflow dùng `sudo docker` | Đã sửa — workflow chỉ dùng `docker` (userhoang trong docker group) |
| `/relay/probe` trả 000 sau 90s | Traefik chưa xin được cert | `docker logs pan-traefik \| grep vpn5` — thường do DNS chưa propagate hoặc Cloudflare token hết hạn |
| `ts-vpn5` không join tailnet | `TS_AUTHKEY` hết hạn hoặc sai | Xóa `.ts_authkey_vpn5` trên server rồi trigger lại workflow |
| Container không join `pangolin_network` | Network chưa tồn tại | `docker network ls \| grep pangolin` — nếu thiếu thì Pangolin stack chưa chạy |
| UDP 41641 không reach được | Firewall nhà cung cấp chưa mở | Mở UDP 41641 trong security group/firewall panel |

### Lưu ý khi server migration (vpn5)

Nếu phải chuyển vpn5 sang server mới (IP đổi):

1. `gh secret set SSH_HOST_VPN5 --repo vanbienperu3107/deployHeadscale --body "IP_MOI"`
2. `gh secret set SSH_USER_VPN5 --repo vanbienperu3107/deployHeadscale --body "user_moi"`
3. Thêm deploy key vào server mới (thủ công lần đầu)
4. Đổi DNS A record `vpn5.hangocthanh.io.vn` → IP mới
5. Trigger workflow `deploy-relay-vpn5.yml` — tự clone repo, cài Docker nếu thiếu, chuyển Traefik sang directory mode
6. Bước Traefik migration sẽ tự chạy lại vì server mới Pangolin dùng `filename` mode
