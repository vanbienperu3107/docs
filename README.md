# Tailscale Self-Host Docs

Tài liệu kỹ thuật hệ thống self-host Tailscale: headscale control plane, DERP relay network, admin dashboard, deployment CI/CD.

**[→ Xem index.html](index.html)** — trang điều hướng với đầy đủ liên kết.

---

## Tổng quan hệ thống

| Tài liệu | Định dạng | Mô tả |
|---|---|---|
| [System Overview](system-overview.html) | HTML | Kiến trúc tổng thể: headscale, DERP relay, dashboard, collector |
| [System Overview](system-overview.md) | MD | Phiên bản Markdown |
| [Architecture Modules](architecture-modules.html) | HTML | Chi tiết từng repo: TailscaleRemote, shadcn-admin, deployHeadscale, tailscale_mod |
| [Architecture Target](architecture-target.html) | HTML | Kiến trúc mục tiêu sau khi hoàn thiện |

## DERP Relay

> **Nguồn DERPMap = DB** (bảng `derp_servers` trên Neon Postgres). `api-center`/`derp-backend` phục vụ công khai `GET /derpmap.json`; headscale đọc **động** qua `config.yaml` (`derp.urls` + `auto_update_enabled` ~10s + `paths: []`) — **không còn** file `config/derp.yaml` tĩnh (đã xoá). Thêm/sửa/xoá region làm qua Dashboard DERP UI hoặc API (`PATCH/POST/DELETE /api/derp`), không sửa YAML, không restart headscale. Region **999 (embedded vpn2/"controller")** hiện **tắt chủ động** (`derp.server.enabled: false`) — failover dựa vào nhiều region động khác trong DB. CI deploy relay node cũng tự "discover" danh sách từ `/derpmap.json` (xem [CICD.md](CICD.md#workflow-bổ-sung--derp-relay-nodes)).

| Tài liệu | Định dạng | Mô tả |
|---|---|---|
| [DERP Architecture](derp-architecture.html) | HTML | Multi-DERP: vpn2/3/4/6, priority score, RegionScore |
| [Force DERP Priority](derp-client-detection-force.html) | HTML | Ép client dùng DERP region ưu tiên (exponential RegionScore) |
| [Force DERP Priority](derp-client-detection-force.md) | MD | Phiên bản Markdown: `scoreFromPriority` formula |
| [Custom Relay Deep Dive](custom-relay-deep-dive.md) | MD | *(Lịch sử)* Relay binary tự build (vpn5/vpn6) vs derper chuẩn — vpn5-replay đã retired 2026-07-03 |
| [Deploy DERP on Existing Docker](DEPLOY-DERP-EXISTING-DOCKER.md) | MD | Thêm DERP relay vào VPS đã có Docker stack |
| [DERP Management](derp-management.md) | MD | Quản lý DERP node qua dashboard (DB-backed) |
| [VPN5 Architecture Comparison](vpn5-architecture-comparison.md) | MD | *(Lịch sử — 2026-07-03)* So sánh relay tự build vs derper cho vpn5; vpn5-replay đã retired, gộp vào vpn4:443 |
| [VPN5 DERP Sequence (ITOP)](vpn5-derp-sequence-itops.md) | MD | *(Lịch sử — 2026-07-03)* Sequence diagram ITOP → DERP relay → votam qua vpn5 (đã retired) |

## Triển khai & CI/CD

| Tài liệu | Định dạng | Mô tả |
|---|---|---|
| [Deployment Guide](DEPLOYMENT.md) | MD | Deploy headscale + Caddy + DERP lên VPS từ đầu |
| [CI/CD Pipeline](CICD.md) | MD | GitHub Actions: CI validate, deploy SSH, SMOKE gate, rollback, discover-from-DB relay deploy |
| [Self-Host Plan](self-host-plan.md) | MD | Kế hoạch tổng thể self-host Tailscale |
| [Migration Guide](MIGRATION.md) | MD | Di chuyển headscale sang VPS mới |

## Admin Dashboard

| Tài liệu | Định dạng | Mô tả |
|---|---|---|
| [Admin Dashboard](admin-dashboard.html) | HTML | shadcn-admin + Fastify + Neon Postgres — quản lý node, latency, client config |

## Ping Reporter / Node Collector

| Tài liệu | Định dạng | Mô tả |
|---|---|---|
| [NetNS Fix](ping-reporter-netns-fix.html) | HTML | Fix collector tách khỏi tailscale sidecar netns |
| [NetNS Fix](ping-reporter-netns-fix.md) | MD | Phiên bản Markdown |

## Proxy / Client Agent

| Tài liệu | Định dạng | Mô tả |
|---|---|---|
| [Proxy Analysis](proxy-analysis.md) | MD | Phân tích proxy chain: SOCKS5 + gost + Squid |
| [Proxy Patch Plan](proxy-patch-plan.md) | MD | Kế hoạch patch proxy.conf, active_ports, Squid |

---

## Repos

- [deployHeadscale](https://github.com/vanbienperu3107/deployHeadscale) — headscale + Caddy + DERP relay trên vpn2
- [shadcnAdminCustom](https://github.com/vanbienperu3107/shadcnAdminCustom) — admin dashboard (derp-backend)
- [TailscaleRemote](https://github.com/vanbienperu3107/TailscaleRemote) — client agent + api-center
- [tailscale_mod](https://github.com/vanbienperu3107/tailscale_mod) — Tailscale fork v1.98.4
- [headscale](https://github.com/vanbienperu3107/headscale) — headscale fork (Feature B per-node DERPMap)
