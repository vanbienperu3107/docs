# Patch Plan: File cấu hình Proxy cho Tailscale

## Mục tiêu

Thêm file cấu hình proxy (`proxy.conf`) cho phép on/off proxy, khi bật thì ép **mọi** kết nối TCP outbound (DERP, control plane, logs, DNS fallback) đi qua HTTP/HTTPS proxy — **không phụ thuộc env vars**.

---

## 1. File cấu hình: `proxy.conf`

### Vị trí

| Platform | Đường dẫn |
|----------|-----------|
| Linux | `/var/lib/tailscale/proxy.conf` |
| Windows | `C:\ProgramData\Tailscale\proxy.conf` |
| macOS | `/var/lib/tailscale/proxy.conf` |

Nằm cùng thư mục với `server-state.conf` (dùng `paths.DefaultTailscaledStateDir()`).

### Format (JSON)

```json
{
  "enabled": true,
  "httpProxy": "http://proxy.example.com:8080",
  "httpsProxy": "http://proxy.example.com:8080",
  "noProxy": "127.0.0.1,localhost,*.local",
  "proxyAuth": {
    "username": "user",
    "password": "pass"
  }
}
```

- `enabled: false` → proxy bị tắt hoàn toàn (bypass cả env vars)
- `enabled: true` → giá trị trong file **override** env vars
- File không tồn tại → fallback về behavior gốc (env vars)

---

## 2. Chiến lược Patch — Single choke point

### Tại sao chỉ cần patch 1 file chính

Tất cả 5 consumers (DERP, control/controlhttp, control/controlclient, logpolicy, dnsfallback) đều resolve proxy qua cùng 1 chain:

```
feature.HookProxyFromEnvironment → tshttpproxy.ProxyFromEnvironment()
                                         ↓
                                   getProxyFunc()  ← patch TẠI ĐÂY
                                         ↓
                                   httpproxy.Config.ProxyFunc()
```

**Chỉ cần patch `net/tshttpproxy/tshttpproxy.go`** — thay đổi cách `config` được khởi tạo trong `getProxyFunc()`. Thay vì luôn đọc từ `httpproxy.FromEnvironment()`, đọc từ `proxy.conf` trước.

---

## 3. Các file cần tạo/sửa

### File mới: `net/tshttpproxy/proxyconfig.go`

Chức năng: đọc, parse, watch file `proxy.conf`.

```go
package tshttpproxy

import (
    "encoding/json"
    "log"
    "os"
    "path/filepath"
    "sync"

    "golang.org/x/net/http/httpproxy"
    "tailscale.com/paths"
)

// ProxyConfig represents the proxy.conf file structure.
type ProxyConfig struct {
    Enabled    *bool           `json:"enabled"`    // nil = file không tồn tại, dùng env vars
    HTTPProxy  string          `json:"httpProxy"`
    HTTPSProxy string          `json:"httpsProxy"`
    NoProxy    string          `json:"noProxy"`
    ProxyAuth  *ProxyAuthConfig `json:"proxyAuth,omitempty"`
}

type ProxyAuthConfig struct {
    Username string `json:"username"`
    Password string `json:"password"`
}

var (
    configFileMu   sync.Mutex
    cachedFileConf *ProxyConfig
    configFileRead bool
)

// proxyConfigPath returns the path to proxy.conf.
func proxyConfigPath() string {
    dir := paths.DefaultTailscaledStateDir()
    if dir == "" {
        return ""
    }
    return filepath.Join(dir, "proxy.conf")
}

// loadProxyConfig reads proxy.conf from disk.
// Returns nil if file doesn't exist (= use env vars).
func loadProxyConfig() *ProxyConfig {
    configFileMu.Lock()
    defer configFileMu.Unlock()

    if configFileRead {
        return cachedFileConf
    }
    configFileRead = true

    path := proxyConfigPath()
    if path == "" {
        return nil
    }

    data, err := os.ReadFile(path)
    if err != nil {
        if !os.IsNotExist(err) {
            log.Printf("tshttpproxy: error reading %s: %v", path, err)
        }
        return nil
    }

    var conf ProxyConfig
    if err := json.Unmarshal(data, &conf); err != nil {
        log.Printf("tshttpproxy: error parsing %s: %v", path, err)
        return nil
    }

    log.Printf("tshttpproxy: loaded proxy config from %s (enabled=%v)", path, conf.Enabled)
    cachedFileConf = &conf
    return cachedFileConf
}

// ReloadProxyConfig forces re-read of proxy.conf on next call.
func ReloadProxyConfig() {
    configFileMu.Lock()
    configFileRead = false
    cachedFileConf = nil
    configFileMu.Unlock()

    // Also reset the main proxy state so it picks up new config
    mu.Lock()
    config = nil
    proxyFunc = nil
    mu.Unlock()

    InvalidateCache()
}

// configFromFile returns httpproxy.Config based on proxy.conf.
// Returns nil if file doesn't exist or enabled is not set.
func configFromFile() *httpproxy.Config {
    fc := loadProxyConfig()
    if fc == nil {
        return nil // no file → use env vars
    }
    if fc.Enabled != nil && !*fc.Enabled {
        // explicitly disabled → return empty config (no proxy)
        return &httpproxy.Config{}
    }
    // enabled (explicitly or implicitly)
    c := &httpproxy.Config{
        HTTPProxy:  fc.HTTPProxy,
        HTTPSProxy: fc.HTTPSProxy,
        NoProxy:    fc.NoProxy,
    }
    return c
}
```

### File sửa: `net/tshttpproxy/tshttpproxy.go`

**Chỉ sửa hàm `getProxyFunc()`** — thêm đọc từ file config trước env vars:

```go
func getProxyFunc() func(*url.URL) (*url.URL, error) {
    mu.Lock()
    defer mu.Unlock()
    if config == nil {
        // Priority: proxy.conf > env vars
        if fileConf := configFromFile(); fileConf != nil {
            config = fileConf
            log.Printf("tshttpproxy: using proxy config from file")
        } else {
            config = httpproxy.FromEnvironment()
        }
    }
    if proxyFunc == nil {
        proxyFunc = config.ProxyFunc()
    }
    return proxyFunc
}
```

**Sửa `GetAuthHeader()`** — thêm đọc auth từ file config:

```go
func GetAuthHeader(u *url.URL) (string, error) {
    if fake := os.Getenv("TS_DEBUG_FAKE_PROXY_AUTH"); fake != "" {
        return fake, nil
    }

    // Check URL userinfo first
    if user := u.User.Username(); user != "" {
        pass, ok := u.User.Password()
        if !ok {
            return "", nil
        }
        req := &http.Request{Header: make(http.Header)}
        req.SetBasicAuth(user, pass)
        return req.Header.Get("Authorization"), nil
    }

    // NEW: Check proxy.conf auth
    if fc := loadProxyConfig(); fc != nil && fc.ProxyAuth != nil {
        if fc.ProxyAuth.Username != "" {
            req := &http.Request{Header: make(http.Header)}
            req.SetBasicAuth(fc.ProxyAuth.Username, fc.ProxyAuth.Password)
            return req.Header.Get("Authorization"), nil
        }
    }

    if sysAuthHeader != nil {
        return sysAuthHeader(u)
    }
    return "", nil
}
```

**Sửa `InvalidateCache()`** — thêm reload file config:

```go
func InvalidateCache() {
    mu.Lock()
    defer mu.Unlock()
    noProxyUntil = time.Time{}

    // Also allow re-reading proxy.conf
    configFileMu.Lock()
    configFileRead = false
    cachedFileConf = nil
    configFileMu.Unlock()
}
```

### (Optional) File sửa: `control/controlhttp/client.go`

Nếu muốn proxy cả ACE connections (hiện đang bị skip):

```go
// Line ~465-476: Bỏ điều kiện skip proxy cho ACE
// Trước:
if optACEHost != "" {
    tr.Proxy = nil
} else {
    ...
}

// Sau:
if buildfeatures.HasUseProxy {
    tr.Proxy = a.getProxyFunc()
    if set, ok := feature.HookProxySetTransportGetProxyConnectHeader.GetOk(); ok {
        set(tr)
    }
}
```

---

## 4. Build & Test

### Build bình thường (KHÔNG cần tag đặc biệt)

```bash
go build ./cmd/tailscaled
go build ./cmd/tailscale
```

Đảm bảo **KHÔNG** dùng `-tags ts_omit_useproxy`.

### Test thủ công

```bash
# 1. Tạo proxy.conf
sudo mkdir -p /var/lib/tailscale
sudo tee /var/lib/tailscale/proxy.conf <<'EOF'
{
  "enabled": true,
  "httpProxy": "http://your-proxy:8080",
  "httpsProxy": "http://your-proxy:8080"
}
EOF

# 2. Chạy tailscaled
sudo ./tailscaled --state=/var/lib/tailscale/tailscaled.state

# 3. Kiểm tra log
# Sẽ thấy: "tshttpproxy: loaded proxy config from /var/lib/tailscale/proxy.conf"
# Sẽ thấy: "tshttpproxy: using proxy "http://your-proxy:8080" for URL: ..."
```

### Tắt proxy

```json
{
  "enabled": false
}
```

Hoặc xóa file `proxy.conf` → fallback về env vars.

---

## 5. Tóm tắt thay đổi

| File | Thay đổi | Dòng ảnh hưởng |
|------|---------|----------------|
| `net/tshttpproxy/proxyconfig.go` | **MỚI** — đọc/parse/cache proxy.conf | ~100 LOC |
| `net/tshttpproxy/tshttpproxy.go` | Sửa `getProxyFunc()`, `GetAuthHeader()`, `InvalidateCache()` | ~20 LOC |
| `control/controlhttp/client.go` | (Optional) Bỏ ACE proxy skip | ~5 LOC |

**Không cần sửa**: DERP client, controlclient, logpolicy, dnsfallback — tất cả tự động đi qua proxy vì chúng đều gọi `ProxyFromEnvironment()` → `getProxyFunc()`.

---

## 6. Rủi ro & Lưu ý

1. **Proxy auth trong file plaintext** — password nằm trong `/var/lib/tailscale/proxy.conf`. File này nên có permission `0600` owned by root.
2. **Hot reload** — Hiện tại config chỉ được đọc 1 lần (cached). Nếu muốn hot reload, cần gọi `ReloadProxyConfig()` khi nhận signal hoặc qua LocalAPI.
3. **SetSelfProxy vẫn hoạt động** — Nếu tailscaled chạy outbound proxy và config trỏ về chính nó, `SetSelfProxy` sẽ clear proxy (tránh loop). Behavior này vẫn đúng.
4. **`enabled: false` khác với xóa file** — `false` = tắt proxy hoàn toàn (kể cả env vars). Xóa file = fallback về env vars.
