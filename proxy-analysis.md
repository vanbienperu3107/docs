# Phân tích hỗ trợ HTTP/HTTPS Proxy trong Tailscale

## Kết luận chính

**Tailscale đã có sẵn hệ thống proxy HTTP/HTTPS hoàn chỉnh** cho tất cả kết nối TCP outbound. Không cần patch lớn — chỉ cần đảm bảo build đúng cách và cấu hình env vars.

---

## Kiến trúc Proxy hiện tại

### Core Framework

| File | Vai trò |
|------|---------|
| `net/tshttpproxy/tshttpproxy.go` | Trung tâm proxy resolution — đọc `HTTP_PROXY`/`HTTPS_PROXY` env vars, hỗ trợ Windows WPAD/PAC, Synology |
| `feature/hooks.go` | 5 hooks: `HookProxyFromEnvironment`, `HookProxyInvalidateCache`, `HookProxyGetAuthHeader`, `HookProxySetSelfProxy`, `HookProxySetTransportGetProxyConnectHeader` |
| `feature/useproxy/useproxy.go` | Đăng ký hooks qua `init()`. Bị tắt nếu build tag `ts_omit_useproxy` được set |
| `net/netns/socks.go` | Hỗ trợ SOCKS proxy qua `ALL_PROXY` env var |

### Các kết nối đã được proxy

| Thành phần | File | Cách hoạt động |
|------------|------|----------------|
| **DERP** | `derp/derphttp/derphttp_client.go` | `dialNode()` → kiểm tra proxy → `dialNodeUsingProxy()` thực hiện HTTP CONNECT, hỗ trợ proxy auth |
| **Control Plane** | `control/controlhttp/client.go`, `control/controlclient/direct.go` | `http.Transport.Proxy` = `HookProxyFromEnvironment`, wired CONNECT header cho auth |
| **Log/Telemetry** | `logpolicy/logpolicy.go` | Transport có `Proxy` và CONNECT header hook |
| **DNS Fallback** | `net/dnsfallback/dnsfallback.go` | Transport có `Proxy` hook |

### Kết nối KHÔNG proxy (by design)

| Thành phần | Lý do |
|------------|-------|
| **STUN** (`net/netcheck/`) | UDP — không thể qua HTTP proxy |
| **WireGuard** (`wgengine/magicsock/`) | UDP direct peer connections |

→ Khi không có UDP (proxy-only network), traffic tự động fallback qua **DERP relay** (đã proxied).

### Không liên quan

- `proxymap/` — map localhost ports → Tailscale IPs cho **inbound** proxy, không phải outbound.

---

## Hướng patch / cấu hình

### Trường hợp 1: Chỉ cần dùng proxy (không cần patch code)

```bash
export HTTP_PROXY=http://proxy.example.com:8080
export HTTPS_PROXY=http://proxy.example.com:8080
export ALL_PROXY=socks5://proxy.example.com:1080  # optional, cho SOCKS
tailscaled
```

Đảm bảo build **KHÔNG** có tag `ts_omit_useproxy`.

### Trường hợp 2: Cần patch nếu muốn thêm tính năng

| Mục tiêu | Điểm patch | Độ khó |
|-----------|-----------|--------|
| Proxy cho ACE connections | `control/controlhttp/client.go` line ~467 (có TODO sẵn) | Thấp |
| Custom proxy config (không dùng env vars) | `net/tshttpproxy/tshttpproxy.go` — thêm đọc từ file config | Trung bình |
| Proxy authentication nâng cao (NTLM, Kerberos) | `net/tshttpproxy/` — hiện chỉ hỗ trợ Basic auth | Cao |
| Force all traffic qua proxy (bao gồm cả STUN) | Không khả thi — STUN là UDP | N/A |

### Trường hợp 3: Build custom với proxy luôn bật

```bash
# Build bình thường (proxy enabled by default)
go build ./cmd/tailscaled

# Verify proxy feature enabled
grep -r "HasUseProxy" feature/buildfeatures/
# → const HasUseProxy = true
```

---

## Flow diagram

```
Client → HTTP_PROXY/HTTPS_PROXY env var
          ↓
  net/tshttpproxy.ProxyFromEnvironment()
          ↓
  feature/hooks.HookProxyFromEnvironment
          ↓
  ┌───────────────────────────────────┐
  │ Callers set http.Transport.Proxy: │
  │  - DERP client                    │
  │  - Control client                 │
  │  - Log policy                     │
  │  - DNS fallback                   │
  └───────────────────────────────────┘
          ↓
  HTTP CONNECT tunnel → target server
```

---

## Khuyến nghị

1. **Nếu mục tiêu chỉ là chạy Tailscale qua corporate proxy** → Set env vars, không cần patch
2. **Nếu muốn config proxy từ file/UI thay vì env vars** → Patch `net/tshttpproxy/tshttpproxy.go`
3. **Nếu muốn proxy auth nâng cao** → Mở rộng `GetAuthHeader()` trong `tshttpproxy`
4. **Nếu gặp vấn đề ACE không qua proxy** → Patch `control/controlhttp/client.go` (TODO đã có sẵn)
