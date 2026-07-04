# Hướng dẫn triển khai từng bước (zero → chạy được)

Tài liệu này dẫn bạn đi từ con số 0 đến lúc Headscale tự host chạy thật và client kết nối được, **deploy hoàn toàn tự động qua GitHub Actions** (sửa code → push → tự lên VPS).

> Đã quen rồi? Xem nhanh [README.md](../README.md). Chi tiết riêng phần CI/CD: [CICD.md](CICD.md).

---

## Bức tranh tổng thể

```
 Máy bạn (Windows)            GitHub                         VPS (Linux)
 ┌───────────────┐  git push  ┌──────────────┐  SSH deploy   ┌──────────────────┐
 │ sửa config    │ ─────────► │ CI validate  │ ───────────►  │ docker compose up│
 │ commit        │            │ CD (ssh)     │  (tự cài+clone)│ headscale + caddy│
 └───────────────┘            └──────────────┘               └──────────────────┘
                                                                      ▲
                                                                client kết nối
```

**Checklist tổng (tick dần khi làm):**

- [ ] B1. Chuẩn bị: VPS + domain + máy local có `git`, `gh`
- [ ] B2. Tạo SSH deploy key
- [ ] B3. Đưa public key lên VPS
- [ ] B4. Tạo OAuth client Google (cho Web UI `/admin`)
- [ ] B5. Khai báo GitHub Secrets (SSH + OIDC)
- [ ] B6. Trỏ DNS domain → IP VPS
- [ ] B7. Điền domain/IP thật vào config rồi push
- [ ] B8. Xác nhận CI/CD tự deploy thành công
- [ ] B9. Tạo user + pre-auth key
- [ ] B10. Kết nối client + verify
- [ ] B11. Đăng nhập Web UI `/admin`

---

## Bước 1 — Chuẩn bị

| Cần gì | Ghi chú |
|--------|---------|
| **VPS** | Ubuntu 22.04+/Debian 12+, public IP, 1 vCPU/512MB là đủ. Đăng nhập SSH được. |
| **Domain** | 1 subdomain, ví dụ `hs.example.com`. Cần quyền tạo bản ghi DNS. |
| **Mở port trên VPS** | TCP `80`, `443`; UDP `3478`. (Firewall/Security Group của nhà cung cấp) |
| **Máy local** | Cài `git` và `gh` (GitHub CLI), đã `gh auth login`. |

> ℹ️ **DERP relay node độc lập** (vpn3/vpn4/vpn6...) **không** deploy qua hướng dẫn này — chúng có docker-compose + workflow CI riêng, tự "discover" từ DB `derp_servers` (không cần sửa YAML tay). Xem [CICD.md — Workflow bổ sung DERP relay nodes](CICD.md#workflow-bổ-sung--derp-relay-nodes).

Kiểm tra máy local:

```powershell
git --version
gh --version
gh auth status      # phải thấy "Logged in"
```

> ⚠️ **Windows quirk của máy này**: `C:\Users\Hoanglong\.ssh` đang là *file* (không phải thư mục), nên ta để key ở thư mục riêng `C:\Users\Hoanglong\keys\`.

---

## Bước 2 — Tạo SSH deploy key

Deploy key là cặp khoá **riêng cho GitHub Actions** (đừng dùng key cá nhân). Tạo bằng Git Bash:

```bash
mkdir -p ~/keys
ssh-keygen -t ed25519 -C "github-actions-deploy-headscale" -f ~/keys/deploy_key -N ""
cat ~/keys/deploy_key.pub      # ← public key, copy chuỗi này cho Bước 3
```

Kết quả:
- `~/keys/deploy_key` → **private key** (dùng ở Bước 5, KHÔNG đưa ai)
- `~/keys/deploy_key.pub` → **public key** (dùng ở Bước 3)

---

## Bước 3 — Đưa PUBLIC key lên VPS

Mấy lệnh này chạy **TRÊN VPS**. SSH vào VPS (dấu nhắc đổi thành `user@host:~$` mới đúng), rồi:

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo "DÁN_PUBLIC_KEY_Ở_ĐÂY" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

- `>>` = nối thêm, không xoá key cũ.
- User bạn đang đăng nhập ở đây chính là `SSH_USER` ở Bước 5.

Test deploy key từ máy local (PowerShell), thay user/IP/port cho đúng:

```powershell
ssh -i "$HOME\keys\deploy_key" -p 22 user@IP_VPS "echo OK"
```
Ra `OK` là key + quyền OK. (Nếu "connection refused" → sai **port**; xem [Bước 5](#bước-5--khai-báo-github-secrets-ssh--oidc) mục `SSH_PORT`.)

---

## Bước 4 — Tạo OAuth client Google (cho Web UI `/admin`)

Stack có sẵn Web UI `/admin` được gác bằng đăng nhập Google. Cần 1 OAuth client (làm 1 lần). **Bỏ qua bước này** nếu bạn tạm thời không cần `/admin` (nhưng container `oauth2-proxy` sẽ crash-loop tới khi có 3 secret OIDC ở Bước 5).

1. Vào **Google Cloud Console → APIs & Services → Credentials → Create Credentials → OAuth client ID**.
2. Application type: **Web application**.
3. **Authorized redirect URIs** (dán đúng ô này, không phải "Authorized JavaScript origins"):
   ```
   https://hs.example.com/oauth2/callback
   ```
4. Bấm **Create** → lưu lại **Client ID** và **Client secret** (dùng ở Bước 5).
5. Sinh cookie secret ngẫu nhiên (32 byte) trên máy local/VPS:
   ```bash
   openssl rand -base64 32
   ```

Email nào được phép vào `/admin` → liệt kê trong [`oauth2-proxy/emails.txt`](../oauth2-proxy/emails.txt) (mỗi dòng 1 email), commit cùng repo.

---

## Bước 5 — Khai báo GitHub Secrets (SSH + OIDC)

Workflow deploy đọc các secret này. Khai báo từ máy local bằng `gh`:

```powershell
# Private key (PowerShell không hỗ trợ '<', dùng pipe):
Get-Content "$HOME\keys\deploy_key" -Raw | gh secret set SSH_KEY --repo vanbienperu3107/deployHeadscale

gh secret set SSH_HOST    --repo vanbienperu3107/deployHeadscale --body "IP_HOAC_HOSTNAME_VPS"
gh secret set SSH_USER    --repo vanbienperu3107/deployHeadscale --body "root"            # user bạn ssh ở B3
gh secret set DEPLOY_PATH --repo vanbienperu3107/deployHeadscale --body "/opt/deployHeadscale"
gh secret set SSH_PORT    --repo vanbienperu3107/deployHeadscale --body "22"              # ĐÚNG cổng SSH của VPS

# 3 secret OIDC (từ Bước 4) — Deploy tự ghi vào .env trên VPS:
gh secret set OAUTH2_PROXY_CLIENT_ID     --repo vanbienperu3107/deployHeadscale --body "xxxx.apps.googleusercontent.com"
gh secret set OAUTH2_PROXY_CLIENT_SECRET --repo vanbienperu3107/deployHeadscale --body "GOCSPX-xxxxxxxx"
gh secret set OAUTH2_PROXY_COOKIE_SECRET --repo vanbienperu3107/deployHeadscale --body "chuoi-openssl-rand-base64-32"
```

| Secret | Là gì | Bẫy thường gặp |
|--------|-------|----------------|
| `SSH_KEY` | toàn bộ private key (cả dòng BEGIN/END) | Dùng pipe để khỏi sai xuống dòng |
| `SSH_HOST` | IP/hostname VPS | — |
| `SSH_USER` | user SSH (vd `root`) | Phải khớp user đã thêm key ở B3 |
| `SSH_PORT` | cổng SSH | **Đặt sai = "connection refused"**. SSH thường ở 22; chỉ đổi nếu VPS dùng cổng khác |
| `DEPLOY_PATH` | thư mục repo trên VPS | Workflow tự `git clone` vào đây nếu chưa có |
| `OAUTH2_PROXY_CLIENT_ID` | Client ID OAuth Google (B4) | — |
| `OAUTH2_PROXY_CLIENT_SECRET` | Client secret OAuth Google (B4) | — |
| `OAUTH2_PROXY_COOKIE_SECRET` | `openssl rand -base64 32` | Thiếu/sai → oauth2-proxy không khởi động |

Kiểm tra: `gh secret list --repo vanbienperu3107/deployHeadscale` → thấy đủ 8 dòng.

> **Không cần** tự cài Docker hay tự clone repo trên VPS — workflow deploy **tự bootstrap**: lần đầu nó tự cài `git/curl/docker` và `git clone` vào `DEPLOY_PATH`. Yêu cầu: `SSH_USER` là `root`, hoặc có `sudo` không cần mật khẩu.

---

## Bước 6 — Trỏ DNS

Tại nhà quản lý domain, tạo bản ghi **A**:

```
hs.example.com   A   <IP_VPS>
```

Đợi DNS lan (`nslookup hs.example.com` ra đúng IP). Bước này **bắt buộc trước** khi Caddy xin được chứng chỉ TLS.

---

## Bước 7 — Điền domain/IP thật rồi push

Trên **máy local**, trong repo `C:\Users\Hoanglong\deployHeadscale`, sửa placeholder:

**[config/config.yaml](../config/config.yaml):**
```yaml
server_url: https://hs.example.com          # ← domain thật
...
    ipv4: 203.0.113.10                       # ← IP public thật của VPS
...
  base_domain: tail.example.com              # ← base domain MagicDNS (khác server_url)
```

**[Caddyfile](../Caddyfile):**
```
hs.example.com {
    reverse_proxy headscale:8080
}
```

Commit + push:

```powershell
cd "$HOME\deployHeadscale"
git add -A
git commit -m "config: domain va IP that"
git push origin main
```

---

## Bước 8 — Xác nhận CI/CD tự deploy

Push xong, pipeline tự chạy. Theo dõi:

```powershell
gh run watch --repo vanbienperu3107/deployHeadscale
```

Hoặc xem trên tab **Actions**. Trình tự đúng:
1. **CI** → xanh ✅ (validate config)
2. **Deploy** tự kích hoạt → SSH vào VPS → `git reset --hard` + `docker compose up -d` → cuối log có bảng `docker compose ps` với `caddy` + `headscale` **Up**.

Kiểm tra cert + service:

```bash
curl https://hs.example.com/health        # → {"status":"pass"}
```

> Lần đầu Caddy mất ~30–60s để xin cert Let's Encrypt. Nếu lỗi cert: kiểm tra DNS (B6) và port 80/443 đã mở chưa.

---

## Bước 9 — Tạo user + pre-auth key

Chạy trên VPS (hoặc thêm vào Makefile rồi `make`):

```bash
cd /opt/deployHeadscale
docker exec headscale headscale users create myuser
docker exec headscale headscale preauthkeys create --user myuser --reusable --expiration 24h
# → in ra key dạng hskey-xxxxxxxx
```

---

## Bước 10 — Kết nối client + verify

**Linux:**
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --login-server=https://hs.example.com --authkey=hskey-xxxxxxxx
```

**Windows (CMD admin):**
```powershell
tailscale up --login-server=https://hs.example.com --authkey=hskey-xxxxxxxx
```

**Android (app Play Store mới đã bỏ ô custom server) — dùng web-auth:**
```bash
# Trên điện thoại bấm kết nối → app hiện 1 link/key đăng ký.
# Lấy key đó, chạy TRÊN VPS để gắn node vào user:
docker exec headscale headscale nodes register --user myuser --key <KEY_TỪ_ĐIỆN_THOẠI>
# Điện thoại không gửi hostname → node tên "invalid-xxxx", đổi lại:
docker exec headscale headscale nodes rename -i <ID> dien-thoai
```

**Verify:**
```bash
docker exec headscale headscale nodes list   # trên VPS: thấy node vừa join
tailscale status                             # trên client
ping 100.64.0.1                              # ping IP tailscale node khác
```

✅ Thấy node trong danh sách + ping thông = xong.

---

## Bước 11 — Đăng nhập Web UI `/admin`

Mở `https://hs.example.com/admin` → bị chuyển sang **đăng nhập Google** (chỉ email trong `oauth2-proxy/emails.txt` mới qua được). Đăng nhập xong, UI hỏi **URL + API key** của Headscale:

```bash
# Tạo API key trên VPS:
docker exec headscale headscale apikeys create --expiration 90d
```

Nhập vào màn hình **Settings** của UI:
- **URL**: `https://hs.example.com`
- **API Key**: chuỗi vừa tạo

Xong là quản lý được user/node/route bằng giao diện (giống admin console của Tailscale).

> ⚠️ Nếu UI báo **Not Authorized** dù key đúng: do lệch version `headscale` ↔ `headscale-admin`. Stack ghim cặp **headscale `0.27.1` + admin `v0.27`**; đừng nâng lẻ một bên.

> ℹ️ **Phân biệt 2 lớp đăng nhập Google khác nhau trong stack:** `/admin` (Headplane/headscale-admin, gác bởi `oauth2-proxy` OIDC ở Bước 4) dùng để quản lý headscale. Dashboard DERP riêng (`/app`, derp-backend/api-center — xem [DERP Management](derp-management.md)) có lớp auth **độc lập**: **chỉ Google OAuth** (server tạo session cookie httpOnly, FE gọi `GET /auth/me` để xác thực, chỉ email trong allowlist mới vào được) — **không có** đăng nhập email/mật khẩu hay access token lưu phía client.

---

## Vận hành thường ngày

Mọi thay đổi cấu hình từ giờ:

```
sửa file trong repo local → git commit → git push origin main → tự deploy
```

Không SSH vào VPS sửa tay (vì CD `git reset --hard` sẽ ghi đè). Secret thật (vd OIDC) để ở file gitignored trên VPS.

| Việc | Cách |
|------|------|
| Deploy lại không đổi code | tab Actions → Deploy → **Run workflow** |
| Xem nodes | `docker exec headscale headscale nodes list` |
| Backup DB | `docker cp headscale:/var/lib/headscale/db.sqlite ./backup/` |
| Xem log | `docker logs -f headscale` |

---

## Khắc phục sự cố (các lỗi đã thực gặp)

| Triệu chứng (trong log Deploy) | Nguyên nhân | Cách sửa |
|--------------------------------|-------------|----------|
| `dial tcp ***:***: connect: connection refused` | `SSH_PORT` sai | Đặt lại đúng cổng SSH của VPS (thường `22`) |
| `Permission denied (publickey)` | public key chưa lên VPS / `SSH_KEY` sai / sai `SSH_USER` | Làm lại B3; set lại `SSH_KEY` bằng pipe |
| `cd: ***: No such file or directory` | `DEPLOY_PATH` chưa tồn tại | Đã tự xử lý — workflow tự clone. Nếu vẫn lỗi: `SSH_USER` không có quyền tạo thư mục đó / không phải root |
| `docker: permission denied` | user chưa thuộc nhóm docker | Dùng `SSH_USER=root`, hoặc `usermod -aG docker <user>` rồi đăng nhập lại |
| Deploy không tự chạy sau CI | `ci.yml` chưa có trên `main`, hoặc CI fail | Push để CI lên main trước; xem CI fail vì sao |
| Caddy không có cert / `/health` lỗi | DNS chưa trỏ, hoặc chưa mở 80/443 | Làm B6; mở firewall |
| Headscale crash-loop | `config.yaml` còn placeholder (IP không hợp lệ) | Làm B7 (điền IP/domain thật) |
| `oauth2-proxy` thoát ngay (exit 2) | thiếu/sai 3 secret OIDC, hoặc sai flag (`--email-domain` số ít) | Kiểm tra 3 secret `OAUTH2_PROXY_*` ở B5 |
| Login Google báo `redirect_uri_mismatch` | redirect URI trong Google Console ≠ `https://<domain>/oauth2/callback` | Sửa lại đúng ô **Authorized redirect URIs** (B4) |
| `/admin` báo **Not Authorized** dù key đúng | lệch version headscale ↔ headscale-admin | Giữ cặp headscale `0.27.1` + admin `v0.27` |
| Đăng nhập Google xong vẫn không vào được `/admin` | email chưa có trong whitelist | Thêm email vào `oauth2-proxy/emails.txt` rồi push |
