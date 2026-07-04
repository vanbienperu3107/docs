# Quản lý DERP node động (DB Postgres) — Dashboard + API

Tính năng: **lưu toàn bộ node DERP vào database**, **bật/tắt (ON/OFF), thêm, xóa, tạm dừng, đặt độ ưu tiên**
qua giao diện web (theo mockup [`admin-dashboard.html`](admin-dashboard.html), tab **DERP Regions**), và
**client Tailscale tự phát hiện chuyển node — KHÔNG cần reload**.

> Bản đầy đủ trong repo (link tương đối hoạt động): [`../shadcn-admin/docs/derp-management.md`](../shadcn-admin/docs/derp-management.md).
> File này là bản lưu tại thư mục `docs/` chung.

## 1. Kiến trúc

```
[Dashboard SPA] --login Google--> [derp-backend (Fastify)] --OAuth2--> [Google]
      |  TanStack Query (optimistic + invalidate, KHÔNG reload)   |
      |  PATCH/POST /api/derp/...                                 | lưu user + token Google
      v                                                          v
[derp-backend] <------------------------------------------> [Neon Postgres (cloud)]
      |  GET /derpmap.json (dựng từ DB)
      v
[Headscale vpn2] --derp.urls poll ~10s--> /derpmap.json --long-poll--> [Clients tự chuyển node]
```

- **derp-backend**: Node.js + Fastify trong repo `shadcn-admin/server/`. Phục vụ `/api/*`, `/derpmap.json`,
  và SPA tĩnh (prod). DB = Postgres trên **Neon** (cloud) → backend deploy ở đâu cũng được.
- **Headscale** dùng `derp.urls` + `auto_update_enabled: true` + `update_frequency: 10s` + `derp.paths: []`
  (cấu hình trong `deployHeadscale/config/config.yaml`) → tự fetch lại `/derpmap.json`, đẩy map mới xuống
  client **không restart**. Bật/tắt 1 node = thêm/bỏ node khỏi JSON; fork tailscale phát hiện node chết ~5s.
  Region nhúng **999 (embedded vpn2) chủ đích bị disable** (`derp.server.enabled: false`) — failover dựa vào
  nhiều region DB động, không phải embedded DERP.

> **Cập nhật 2026-07-04:** file tĩnh `config/derp.yaml` **đã bị xóa khỏi repo** — DB (`derp_servers`) là
> **nguồn duy nhất** của DERPMap, không còn cách nào khác để sửa map ngoài Dashboard/API ở trên. Nếu thấy
> tài liệu cũ nào (vd `derp-architecture.html`, `DEPLOY-DERP-EXISTING-DOCKER.md`) nhắc sửa `derp.yaml` trực
> tiếp thì đó là hướng dẫn đã lỗi thời.

## 2. Thành phần chính

| Phần | Đường dẫn |
|------|-----------|
| Backend API + derpmap + auth | `shadcn-admin/server/src/` |
| Dựng derpmap (pure, có test) | `shadcn-admin/server/src/lib/build-derpmap.ts` |
| Cấp region_id không trùng (test) | `shadcn-admin/server/src/lib/region-id.ts` |
| Frontend feature DERP | `shadcn-admin/src/features/derp/` |
| Đăng nhập Google | `shadcn-admin/src/features/auth/sign-in/index.tsx` |
| Image gộp SPA + backend | `shadcn-admin/Dockerfile` |
| Tích hợp headscale | `deployHeadscale/{config/config.yaml, docker-compose.yml, Caddyfile, .github/workflows/deploy.yml}` |

## 3. Cách "không reload" hoạt động

- Thao tác trên UI → backend đổi DB → `/derpmap.json` phản ánh ngay → headscale poll (≤10s) → đẩy map →
  client `setDERPMap` đóng region cũ, ReSTUN, chuyển. Không restart headscale, không reload client.
- `priority` (số nhỏ = ưu tiên cao) → `HomeParams.RegionScore` (trọng số latency).
- Region **999** (embedded vpn2) read-only, không vào derpmap; region_id mới tự cấp 1000–1099, không trùng.

## 4. Triển khai prod lên vpn2 (tóm tắt)

1. Push `main` repo shadcn-admin → CI test + build image `ghcr.io/vanbienperu3107/derp-backend:latest`.
2. Đặt GHCR package **Public**.
3. GitHub Secrets cho repo deployHeadscale: `DERP_DATABASE_URL`, `DERP_SESSION_SECRET`, `DERP_ALLOWED_EMAILS`.
4. DNS A record `dashboard.hangocthanh.io.vn` → IP vpn2; Google OAuth thêm redirect URI
   `https://dashboard.hangocthanh.io.vn/api/auth/google/callback`.
5. Deploy deployHeadscale (push/dispatch) → `docker compose pull derp-backend && up -d`. Caddy tự cấp TLS.

> **Deploy node relay mới (server chạy `derper`/`derp-relay`, không phải backend DB):** CI/CD không còn
> hardcode từng node theo tên (vd `deploy-derp-vpn5.yml`). Workflow `module-derp-relay` có job `discover`
> đọc `/derpmap.json` rồi sinh `matrix` gồm mọi node đang có trong DB, và job `deploy-relay` deploy từng
> node trong matrix, tự tra SSH credentials qua secrets `VPN{N}_HOST` / `VPN{N}_USER` / `VPN{N}_SSH_KEY`.
> Thêm node mới vào DB (qua Dashboard) rồi khai 3 secret tương ứng là đủ để CI tự deploy — không cần sửa
> workflow. Xem thêm [`DEPLOY-DERP-EXISTING-DOCKER.md`](DEPLOY-DERP-EXISTING-DOCKER.md).

## 5. Di chuyển sang server mới (server migration)

Backend không gắn chặt vpn2 (DB ở Neon cloud). Chuyển host khác: chạy lại container `derp-backend` với cùng
env (`DATABASE_URL`, `GOOGLE_*`, `SESSION_SECRET`, `ALLOWED_EMAILS`, `PUBLIC_URL`), trỏ DNS `dashboard...` sang
IP mới, thêm redirect URI Google nếu đổi domain, và cập nhật `derp.urls` trong `config.yaml` nếu backend đổi
địa chỉ (cùng compose network thì giữ `http://derp-backend:8787/derpmap.json`). DB Neon giữ nguyên → node/user/
session đi theo, không seed lại. Đổi Postgres khác: dump/restore + đổi `DATABASE_URL` (bảng tự tạo + seed lại).

## 6. Bảo mật

- `DATABASE_URL`, `GOOGLE_*`, `SESSION_SECRET` chỉ ở `.env`/GitHub Secrets — không commit.
- ⚠ **Connection string Neon đã từng dán plaintext → nên ROTATE password Neon** rồi cập nhật secret + `server/.env`.
- `/derpmap.json` public (headscale fetch); route ghi `/api/derp/*` cần session Google hợp lệ (whitelist email).
