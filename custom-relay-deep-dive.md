<!-- markdownlint-disable MD032 MD040 MD060 -->
# Custom TCP↔UDP Hybrid Relay — Deep Dive

> ⚠️ **TRẠNG THÁI 2026-07-04 — TÀI LIỆU LỊCH SỬ / THIẾT KẾ THAM KHẢO.** Thiết
> kế relay hybrid TCP↔UDP dưới đây nhắm tới server vpn5 gốc (204.199.161.89,
> stack `relay-vpn5/`). Domain `vpn5.hangocthanh.io.vn` đã cutover sang
> `derper2` trên vpn4 (region 1002/1004, "vpn5-replay") ngày 2026-07-02→03
> trước khi thiết kế này được vận hành lâu dài, và bản thân region đó cũng đã
> **RETIRE ngày 2026-07-03** (derper2 nghe port 8443, itop proxy chỉ cho phép
> `CONNECT :443`). `vpn5` hiện đã bị xóa khỏi DB, toàn bộ DERP traffic hợp
> nhất về **vpn4 (region 1001), cổng 443**.
>
> DERPMap không còn cấu hình qua `config/derp.yaml` tĩnh (file này **đã bị
> xóa** khỏi repo) — nguồn duy nhất là bảng `derp_servers` (Neon) phục vụ qua
> `GET /derpmap.json`, headscale đọc động (`derp.urls` +
> `auto_update_enabled`). Việc deploy relay hiện discover node từ DB
> (matrix theo `/derpmap.json`, SSH secret theo từng node động) thay vì
> job hard-code theo từng server như mô tả ở Phần 8-10 dưới đây.
>
> Thiết kế kỹ thuật (DERP wire protocol, WireGuard packet parsing, session
> routing table, Go skeleton) **vẫn là tài liệu tham khảo hợp lệ** nếu tương
> lai cần build lại một relay hybrid TCP/UDP tương tự cho bất kỳ node nào —
> chỉ phần gắn cụ thể với vpn5 là lịch sử.

**Mục tiêu:** Build relay tự phát hiện node nào có UDP, node nào bị ép TCP.
Với node UDP-capable → dùng UDP (nhanh). Với node TCP-only → dùng DERP TCP (fallback).
End-to-end WireGuard encryption không bị phá vỡ trong mọi trường hợp.

---

## Tổng quan kiến trúc

```
                    vpn5  — HYBRID RELAY
 ┌──────────────────────────────────────────────────────────┐
 │                                                          │
 │   [DERP Server TCP:443]         [UDP Socket :41641]      │
 │          │                             ▲                 │
 │    ITOPS connects                votam replies           │
 │    (TCP-only)                    (UDP-capable)           │
 │          │                             │                 │
 │   PacketForwarder hook    ─────►  WGForwarder            │
 │          │                       (detect + route)        │
 │          │                             │                 │
 │   [ts-sidecar LocalAPI]               │                 │
 │   Status().Peer[key].CurAddr ─────────┘                 │
 │   (5s TTL cache)                                         │
 │                                                          │
 └──────────────────────────────────────────────────────────┘
         │                           │
    TCP:443 (DERP)              UDP:41641 (WireGuard)
         │                           │
      ITOPS                       votam
   (TCP-only)                  (UDP-capable)
```

---

## Phần 1: Phát hiện node nào cần UDP

### Vấn đề cần giải quyết

Relay nhận packet từ ITOPS qua DERP TCP (FrameSendPacket, dest=votam_pubkey).
Relay cần quyết định: gửi ra ngoài bằng **TCP hay UDP**?

### Cơ chế phát hiện: ts-sidecar LocalAPI

Relay chạy kèm một Tailscale sidecar (giống vpn4 đã có). Sidecar là Tailscale node thật trong tailnet — nó liên tục probes tất cả peer và biết ai reachable qua UDP.

```go
import "tailscale.com/client/local"
import "tailscale.com/ipn/ipnstate"

type EndpointCache struct {
    mu      sync.RWMutex
    peers   map[key.NodePublic]*ipnstate.PeerStatus
    updated time.Time
    lc      *local.Client
}
```

### Trường quan trọng trong PeerStatus

```go
type PeerStatus struct {
    PublicKey    key.NodePublic  // 32 bytes — khớp với DERP frame destKey
    CurAddr      string          // "1.2.3.4:41641" nếu UDP active, "" nếu không
    Relay        string          // "vpn5-us" nếu đang dùng DERP relay
    Addrs        []string        // tất cả endpoints đã biết
    LastHandshake time.Time      // WireGuard handshake gần nhất
    Active       bool            // có traffic trong 2 phút qua
    Online       bool
}
```

### Logic phát hiện

```go
func (c *EndpointCache) RouteDecision(destKey key.NodePublic) (udpAddr netip.AddrPort, useUDP bool) {
    peer := c.getPeer(destKey) // refresh nếu TTL > 5s
    if peer == nil {
        return netip.AddrPort{}, false // unknown → fallback TCP DERP
    }

    // CurAddr != "" và không đang relay → node có UDP direct path
    if peer.CurAddr != "" && peer.Relay == "" {
        ap, err := netip.ParseAddrPort(peer.CurAddr)
        if err == nil {
            return ap, true // ✅ dùng UDP
        }
    }

    // CurAddr == "" hoặc Relay != "" → node TCP-only hoặc chưa establish UDP
    // Thử tất cả Addrs (có thể CurAddr chưa update nhưng có endpoint)
    for _, addr := range peer.Addrs {
        ap, err := netip.ParseAddrPort(addr)
        if err == nil && ap.Port() != 0 {
            return ap, true // thử UDP với endpoint đã biết, có thể fail → fallback
        }
    }

    return netip.AddrPort{}, false // → TCP DERP fallback
}
```

### Tại sao sidecar biết votam có UDP mà ITOPS thì không?

Sidecar (vpn5) gửi disco Ping đến tất cả peer qua UDP. votam nhận và trả Pong. ITOPS không nhận được vì firewall block UDP. Kết quả:
- `sidecar.Peer[votam_pubkey].CurAddr` = `"votam_ip:41641"` ← UDP hoạt động
- `sidecar.Peer[itops_pubkey].CurAddr` = `""`, `.Relay` = `"vpn5-us"` ← TCP only

---

## Phần 2: DERP Wire Protocol (chi tiết byte-level)

### Frame Header (5 bytes, tất cả frame)

```
Byte 0:    Frame type (uint8)
Bytes 1-4: Payload length (big-endian uint32)
```

### Frame types relay PHẢI xử lý

```
0x01 FrameServerKey   S→C  [8]magic + [32]serverPubKey
0x02 FrameClientInfo  C→S  [32]clientPubKey + [24]nonce + naclbox(json)
0x03 FrameServerInfo  S→C  naclbox(json ServerInfo)
0x04 FrameSendPacket  C→S  [32]destPubKey + []WireGuard_payload  ← CRITICAL
0x05 FrameRecvPacket  S→C  [32]srcPubKey + []WireGuard_payload   ← CRITICAL
0x06 FrameKeepAlive   S→C  (no payload) — respond or relay as-is
0x07 FrameNotePreferred C→S [1]byte — pass-through
0x08 FramePeerGone    S→C  [32]peerPubKey + [1]reason — pass-through
0x12 FramePing        both [8]data — phải reply FramePong (0x13)
0x13 FramePong        both [8]data (echo of ping)
```

### FrameSendPacket layout (0x04)

```
Bytes 0-4:   Header (type=0x04, length=32+len(payload))
Bytes 5-36:  destPubKey  [32]byte curve25519 — destination peer's WireGuard pubkey
Bytes 37-∞:  WireGuard ciphertext (relay KHÔNG đọc được)
```

### FrameRecvPacket layout (0x05, protocol v2)

```
Bytes 0-4:   Header (type=0x05, length=32+len(payload))
Bytes 5-36:  srcPubKey   [32]byte curve25519 — source peer's WireGuard pubkey
Bytes 37-∞:  WireGuard ciphertext (relay KHÔNG đọc được)
```

---

## Phần 3: WireGuard Packet Types (visible to relay)

Relay KHÔNG decrypt WireGuard. Nhưng WireGuard header một phần là plaintext:

### HandshakeInitiation (type=0x01, 148 bytes)

```
Byte 0:      message_type = 1        [uint8, plaintext]
Bytes 1-3:   reserved                [3 bytes]
Bytes 4-7:   sender_index            [uint32 LE, plaintext] ← ITOPS ngẫu nhiên chọn
Bytes 8-39:  unencrypted_ephemeral   [32 bytes, plaintext ephemeral pubkey]
Bytes 40-71: encrypted_static        [32+16 AEAD — ITOPS static pubkey, encrypted]
Bytes 72-..  encrypted_timestamp     [không đọc được]
...          mac1, mac2
```

`sender_index` là index ITOPS tự chọn, plaintext — relay đọc được.

### HandshakeResponse (type=0x02, 92 bytes)

```
Byte 0:      message_type = 2        [uint8, plaintext]
Bytes 1-3:   reserved
Bytes 4-7:   sender_index            [uint32 LE, plaintext] ← votam tự chọn
Bytes 8-11:  receiver_index          [uint32 LE, plaintext] ← = ITOPS's sender_index
Bytes 12-43: unencrypted_ephemeral   [32 bytes, plaintext]
...          encrypted_nothing (empty + AEAD tag)
...          mac1, mac2
```

`receiver_index` bytes 8-11 = ITOPS's sender_index from step 1 → relay biết reply này thuộc session nào.

### TransportData (type=0x04, variable)

```
Byte 0:      message_type = 4        [uint8, plaintext]
Bytes 1-3:   reserved
Bytes 4-7:   receiver_index          [uint32 LE, plaintext] ← ai nhận packet này
Bytes 8-15:  counter                 [uint64 LE, plaintext nonce]
Bytes 16+:   encrypted payload       [KHÔNG đọc được]
```

`receiver_index` bytes 4-7 — relay dùng cái này để biết packet này thuộc session ITOPS↔votam hay session khác.

**⚠️ Tất cả index là little-endian:**
```go
senderIdx := binary.LittleEndian.Uint32(payload[4:8])   // HandshakeInit
receiverIdx := binary.LittleEndian.Uint32(payload[8:12]) // HandshakeResponse
receiverIdx := binary.LittleEndian.Uint32(payload[4:8])  // TransportData
```

---

## Phần 4: Routing Table Design

### Bảng routing cần duy trì

```go
type Session struct {
    itopsDerpConn   *derpConn         // TCP conn ITOPS
    votamPubKey     key.NodePublic     // votam's WireGuard pubkey
    votamUDPAddr    netip.AddrPort     // votam's UDP endpoint
    udpSocket       *net.UDPConn       // per-session ephemeral UDP socket trên vpn5
    
    // WireGuard session indexes (little-endian uint32, plaintext)
    itopsSenderIdx  uint32             // ITOPS assigned, seen in HandshakeInit bytes 4-7
    votamSenderIdx  uint32             // votam assigned, seen in HandshakeResponse bytes 4-7
    // Sau handshake:
    // votam→relay: TransportData.receiver_index == itopsSenderIdx
    // relay→ITOPS: wrap as FrameRecvPacket(src=votam_pubkey)
}

// DERP pubkey → session (for routing ITOPS→votam)
var derpToSession = map[key.NodePublic]*Session{}

// WireGuard receiver_index → ITOPS DERP conn (for routing votam UDP reply → ITOPS TCP)
// Key: votam's sender_index (seen in HandshakeResponse bytes 4-7)
// = ITOPS's receiver_index in all subsequent TransportData from votam
var wgIdxToSession = map[uint32]*Session{}
```

### Lifecycle của session

```
Phase 1 — HandshakeInit (ITOPS→votam):
  ITOPS sends via DERP:  FrameSendPacket(dest=votam_pubkey, payload=WG_HandshakeInit)
  relay reads:           itopsSenderIdx = payload[4:8] (LE)
  relay stores:          initiatorIdx[itopsSenderIdx] = ITOPS_conn
  relay sends to votam:  UDP → WG_HandshakeInit (raw bytes, không wrap thêm gì)
  
Phase 2 — HandshakeResponse (votam→ITOPS):
  votam sends UDP to:    vpn5:udpPort (ephemeral socket)
  relay reads:           votamSenderIdx = payload[4:8] (LE)
                         echoed ITOPS idx = payload[8:12] (LE) == itopsSenderIdx
  relay stores:          wgIdxToSession[votamSenderIdx] = session
                         (vì tất cả TransportData từ votam → receiver_index = votamSenderIdx)
  relay wraps + sends:   FrameRecvPacket(src=votam_pubkey, payload=WG_HandshakeResp) → ITOPS TCP

Phase 3 — Data (bidirectional):
  ITOPS→votam:  FrameSendPacket(dest=votam, payload=TransportData)
                → lookup: derpToSession[votam_pubkey]
                → send UDP payload to votamUDPAddr
                
  votam→ITOPS:  UDP TransportData arrives at vpn5:udpPort
                → read receiver_index = payload[4:8]
                → lookup: wgIdxToSession[receiver_index]
                → wrap as FrameRecvPacket(src=votam_pubkey) → ITOPS TCP
```

---

## Phần 5: Go Implementation Skeleton

### Cấu trúc project

```
derp-relay-hybrid/
├── cmd/
│   └── relay/
│       └── main.go
├── relay/
│   ├── server.go        # DERP server setup, HTTP handler
│   ├── forwarder.go     # PacketForwarder implementation
│   ├── udp.go           # UDP socket management, receive loop
│   ├── session.go       # Session + routing table
│   └── endpoint.go      # Endpoint cache (sidecar LocalAPI)
├── go.mod               # require tailscale.com v1.86+
└── Dockerfile
```

### go.mod

```
module vpn5-relay

go 1.23

require (
    tailscale.com v1.86.0
)
```

### relay/endpoint.go — UDP capability detection

```go
package relay

import (
    "context"
    "net/netip"
    "sync"
    "time"

    "tailscale.com/client/local"
    "tailscale.com/ipn/ipnstate"
    "tailscale.com/types/key"
)

type EndpointCache struct {
    mu      sync.RWMutex
    peers   map[key.NodePublic]*ipnstate.PeerStatus
    updated time.Time
    lc      *local.Client
}

func NewEndpointCache(socketPath string) *EndpointCache {
    return &EndpointCache{
        peers: make(map[key.NodePublic]*ipnstate.PeerStatus),
        lc:    &local.Client{Socket: socketPath},
    }
}

// Refresh mỗi 5 giây hoặc on-demand
func (c *EndpointCache) refresh(ctx context.Context) {
    st, err := c.lc.Status(ctx)
    if err != nil {
        return
    }
    c.mu.Lock()
    defer c.mu.Unlock()
    c.peers = st.Peer
    c.updated = time.Now()
}

// Trả về (udpAddr, useUDP=true) nếu node có UDP
// Trả về (_, false) nếu node chỉ TCP hoặc không xác định được
func (c *EndpointCache) Resolve(ctx context.Context, destKey key.NodePublic) (netip.AddrPort, bool) {
    c.mu.RLock()
    fresh := time.Since(c.updated) < 5*time.Second
    peer, exists := c.peers[destKey]
    c.mu.RUnlock()

    if !fresh {
        c.refresh(ctx)
        c.mu.RLock()
        peer, exists = c.peers[destKey]
        c.mu.RUnlock()
    }

    if !exists || peer == nil {
        return netip.AddrPort{}, false // unknown node
    }

    // Best case: sidecar đang dùng UDP path đến node này
    if peer.CurAddr != "" && peer.Relay == "" {
        ap, err := netip.ParseAddrPort(peer.CurAddr)
        if err == nil {
            return ap, true // ✅ confirmed UDP
        }
    }

    // Fallback: thử endpoint đã biết (có thể sidecar chưa establish nhưng endpoint valid)
    for _, addr := range peer.Addrs {
        ap, err := netip.ParseAddrPort(addr)
        if err == nil && !ap.Addr().IsLoopback() && !ap.Addr().IsPrivate() {
            return ap, true // thử UDP, ForwardPacket sẽ fallback nếu fail
        }
    }

    return netip.AddrPort{}, false // → TCP DERP fallback
}

// Background refresh loop
func (c *EndpointCache) Run(ctx context.Context) {
    t := time.NewTicker(5 * time.Second)
    defer t.Stop()
    for {
        select {
        case <-ctx.Done():
            return
        case <-t.C:
            c.refresh(ctx)
        }
    }
}
```

### relay/forwarder.go — PacketForwarder hook

```go
package relay

import (
    "context"
    "encoding/binary"
    "log"
    "net"
    "net/netip"
    "sync"

    "tailscale.com/types/key"
)

// WGForwarder implements derpserver.PacketForwarder
// Intercepts packets destined for votam, routes via UDP
type WGForwarder struct {
    destKey    key.NodePublic  // votam's pubkey
    cache      *EndpointCache  // for UDP endpoint lookup
    sessions   *SessionTable
    selfClient SelfClient      // để inject FrameRecvPacket về ITOPS (xem Option A)
}

func (f *WGForwarder) String() string { return "wg-udp-forwarder:" + f.destKey.String()[:8] }

// ForwardPacket được gọi bởi derpserver khi ITOPS gửi packet đến votam
// payload = raw WireGuard bytes (HandshakeInit / TransportData)
func (f *WGForwarder) ForwardPacket(src, dst key.NodePublic, payload []byte) error {
    if len(payload) < 8 {
        return nil
    }

    // Parse WireGuard message type
    msgType := payload[0]
    
    // Đọc sender_index từ HandshakeInit để build routing table
    if msgType == 0x01 { // HandshakeInitiation
        senderIdx := binary.LittleEndian.Uint32(payload[4:8])
        f.sessions.TrackInitiation(senderIdx, src, dst)
    }

    // Lookup votam UDP endpoint
    udpAddr, ok := f.cache.Resolve(context.Background(), dst)
    if !ok {
        // votam không có UDP → không làm gì, derpserver sẽ fallback
        // (derpserver tự route qua votam's TCP DERP conn nếu có)
        log.Printf("forwarder: %s has no UDP endpoint, skipping (derpserver handles TCP)", dst.String()[:8])
        return nil // trả nil để derpserver KHÔNG retry, nhưng nó sẽ route qua TCP nếu votam connected
    }

    // Gửi WireGuard payload qua UDP đến votam
    sess := f.sessions.GetOrCreate(src, dst, udpAddr)
    _, err := sess.udpConn.WriteToUDP(payload, net.UDPAddrFromAddrPort(udpAddr))
    if err != nil {
        // UDP failed → xóa cache entry, derpserver sẽ dùng TCP
        f.cache.Invalidate(dst)
        return nil
    }

    return nil
}
```

### relay/udp.go — Receive loop từ votam

```go
package relay

import (
    "context"
    "encoding/binary"
    "log"
    "net"

    "tailscale.com/types/key"
)

// ReceiveUDP nhận packets từ votam qua UDP và inject về ITOPS qua DERP
func (sess *Session) ReceiveUDP(ctx context.Context, selfClient SelfClient) {
    buf := make([]byte, 65535+32) // MaxPacketSize + WG overhead
    for {
        n, addr, err := sess.udpConn.ReadFromUDP(buf)
        if err != nil {
            select {
            case <-ctx.Done():
                return
            default:
                log.Printf("udp recv error: %v", err)
                continue
            }
        }

        // Validate source (chỉ accept từ votam IP)
        if !addrMatchesExpected(addr, sess.votamUDPAddr) {
            continue
        }

        payload := buf[:n]
        if len(payload) < 8 {
            continue
        }

        msgType := payload[0]

        // HandshakeResponse: extract votam's sender_index để build routing table
        if msgType == 0x02 { // HandshakeResponse
            votamSenderIdx := binary.LittleEndian.Uint32(payload[4:8])
            sess.table.TrackResponse(votamSenderIdx, sess)
        }

        // Inject vào DERP server để ITOPS nhận được
        // selfClient là derphttp.Client dùng votam's keypair, connected to same derpserver
        // Khi selfClient.Send(itops_pubkey, payload), derpserver tạo FrameRecvPacket(src=votam_pubkey)
        if err := selfClient.Send(sess.itopsPubKey, payload); err != nil {
            log.Printf("selfclient send error: %v", err)
        }
    }
}
```

### relay/server.go — DERP server + PacketForwarder setup

```go
package relay

import (
    "context"
    "log"
    "net/http"

    derpserver "tailscale.com/derp/derpserver"
    derphttp "tailscale.com/derp/derphttp"
    "tailscale.com/types/key"
    "tailscale.com/types/logger"
)

type HybridRelay struct {
    derpSrv    *derpserver.Server
    cache      *EndpointCache
    sessions   *SessionTable
    selfClient *derphttp.Client  // connects to own derpSrv using votam keypair
    
    // Config
    serverKey  key.NodePrivate
    votamKey   key.NodePublic    // pubkey của votam
    votamUDP   netip.AddrPort    // initial UDP addr (override by cache)
}

func New(cfg Config) *HybridRelay {
    serverKey := key.NewNode()
    
    srv := derpserver.New(serverKey, logger.WithPrefix(log.Printf, "derp: "))
    srv.SetVerifyClient(false) // accept tất cả clients
    
    r := &HybridRelay{
        derpSrv:  srv,
        cache:    NewEndpointCache(cfg.TailscaleSocket),
        sessions: NewSessionTable(),
        serverKey: serverKey,
    }
    
    return r
}

func (r *HybridRelay) RegisterPeer(destKey key.NodePublic) {
    fwd := &WGForwarder{
        destKey:  destKey,
        cache:    r.cache,
        sessions: r.sessions,
    }
    // Mỗi lần destKey kết nối vào tailnet → register forwarder
    // Với mọi packet từ bất kỳ ai gửi đến destKey → WGForwarder.ForwardPacket()
    r.derpSrv.AddPacketForwarder(destKey, fwd)
}

func (r *HybridRelay) ServeHTTP(w http.ResponseWriter, req *http.Request) {
    derpserver.Handler(r.derpSrv).ServeHTTP(w, req)
}

func (r *HybridRelay) Run(ctx context.Context) error {
    // Start endpoint cache refresh loop
    go r.cache.Run(ctx)
    
    // Register all known peers (hoặc dynamic khi peer connect)
    // Đơn giản nhất: register tất cả node từ sidecar Status()
    go r.autoRegisterPeers(ctx)
    
    return nil
}

// autoRegisterPeers đọc peer list từ sidecar và register forwarder cho mỗi peer
func (r *HybridRelay) autoRegisterPeers(ctx context.Context) {
    // Refresh mỗi 30s, thêm forwarder cho peer mới
    // Peer với CurAddr != "" → UDP forwarder
    // Peer với CurAddr == "" → không register, derpserver dùng TCP tự nhiên
}
```

---

## Phần 6: Data Flow đầy đủ

### ITOPS → votam (ITOPS gửi, votam nhận qua UDP)

```
1. ITOPS   ──TCP:443──►  sslh ──► Traefik ──► derpserver (vpn5)
           FrameSendPacket(dest=votam_pubkey, payload=WG_HandshakeInit)

2. derpserver kiểm tra: votam có CONNECTED qua TCP không?
   - Nếu CÓ TCP conn: derpserver sẽ gửi qua TCP (bình thường)
   - Nếu KHÔNG có TCP conn: gọi PacketForwarder

3. PacketForwarder.ForwardPacket(src=itops, dst=votam, payload=WG_HandshakeInit):
   a. Đọc sender_index từ payload[4:8]
   b. Lookup cache: votam_udp_addr = cache.Resolve(votam_pubkey) → "3.4.5.6:41641"
   c. Gửi WG_HandshakeInit qua UDP đến 3.4.5.6:41641

4. votam nhận UDP WireGuard HandshakeInit từ vpn5:randomPort
   - WireGuard: decryption success (đúng keypair ITOPS↔votam)
   - votam ghi nhớ: "ITOPS đang ở vpn5:randomPort" (endpoint roaming)
   - votam gửi HandshakeResponse về vpn5:randomPort

5. vpn5 UDP socket nhận HandshakeResponse:
   - Đọc votam's sender_index = payload[4:8]
   - Đọc echoed ITOPS index = payload[8:12]
   - Build routing: wgIdx[votam_senderIdx] → ITOPS DERP conn
   - Gọi selfClient.Send(itops_pubkey, payload)

6. derpserver nhận Send từ selfClient (có votam_pubkey làm sender):
   - Tạo FrameRecvPacket(src=votam_pubkey, payload=HandshakeResponse)
   - Gửi qua TCP conn của ITOPS

7. ITOPS nhận HandshakeResponse ✅ — WireGuard session established!

8. Data packets: lặp lại steps 1→3 và 5→6 (TransportData thay vì Handshake)
```

### votam → ITOPS (votam gửi, ITOPS nhận qua DERP TCP)

```
(Sau khi WireGuard session established — votam biết ITOPS "ở" vpn5:randomPort)

1. votam   ──UDP──►  vpn5:randomPort
           WireGuard TransportData
           (receiver_index = votam_senderIdx đã track từ bước 5 trên)

2. vpn5 UDP socket nhận:
   - Đọc receiver_index = payload[4:8]
   - Lookup: wgIdx[receiver_index] → session → ITOPS DERP conn

3. selfClient.Send(itops_pubkey, payload)
   → derpserver tạo FrameRecvPacket(src=votam_pubkey) → ITOPS TCP

4. ITOPS nhận FrameRecvPacket ✅ — WireGuard decrypts (đúng keypair)
```

### Node votam có kết nối DERP TCP vào relay không?

**Không cần thiết!** Trong thiết kế này:
- ITOPS kết nối vào relay qua TCP DERP (bắt buộc, vì ITOPS TCP-only)
- votam KHÔNG cần kết nối vào relay qua TCP
- votam chỉ giao tiếp qua **UDP trực tiếp** với relay's UDP socket
- Relay biết votam's UDP endpoint qua ts-sidecar

Nếu votam cũng muốn kết nối vào relay qua DERP TCP (ví dụ để receive messages từ các peer khác), nó có thể — relay xử lý bình thường. Nhưng với ITOPS↔votam relay, UDP là đủ.

---

## Phần 7: Multi-peer support (nhiều node)

### Relay phục vụ nhiều client đồng thời

```
ITOPS_1 (TCP) ──►  relay  ──UDP──► votam (có UDP)
ITOPS_2 (TCP) ──►  relay  ──UDP──► server_A (có UDP)
laptop (TCP)  ──►  relay  ──TCP──► phone (TCP only, qua DERP khác)
```

### Forwarder registration — Dynamic per peer

```go
// Khi ITOPS connect và gửi FrameClientInfo → relay biết ITOPS's pubkey
// Khi ITOPS gửi FrameSendPacket(dest=votam_pubkey):
// 1. derpserver kiểm tra có forwarder registered cho votam_pubkey chưa
// 2. Nếu chưa → relay auto-register (từ sidecar peer list)
// 3. Nếu votam có UDP → WGForwarder (route qua UDP)
// 4. Nếu votam không có UDP → không register, derpserver route qua TCP DERP (nếu votam connected)

func (r *HybridRelay) handleNewDestination(destKey key.NodePublic) {
    _, useUDP := r.cache.Resolve(context.Background(), destKey)
    if useUDP {
        fwd := &WGForwarder{destKey: destKey, cache: r.cache, sessions: r.sessions}
        r.derpSrv.AddPacketForwarder(destKey, fwd)
        log.Printf("registered UDP forwarder for %s", destKey.String()[:8])
    }
    // else: leave derpserver to handle via TCP (normal DERP behavior)
}
```

### Per-session UDP socket

Mỗi (src_peer, dst_peer) pair có một ephemeral UDP socket riêng:
- ITOPS_1 ↔ votam → socket A (vpn5:portA)
- ITOPS_2 ↔ votam → socket B (vpn5:portB)
- votam phân biệt 2 clients qua WireGuard session (receiver_index khác nhau)

---

## Phần 8: Docker Compose cho vpn5

```yaml
services:
  # Custom hybrid relay
  relay:
    build:
      context: ./relay
      dockerfile: Dockerfile
    container_name: relay-vpn5
    restart: unless-stopped
    command:
      - --server-addr=:8080
      - --ts-socket=/var/run/tailscale/tailscaled.sock
      - --log-level=info
    ports:
      - "41641:41641/udp"    # UDP WireGuard → votam leg
    volumes:
      - ts_sock:/var/run/tailscale
    networks:
      - pangolin_net
    depends_on:
      - tailscale

  # Tailscale sidecar (giống vpn4)
  tailscale:
    image: tailscale/tailscale:latest
    container_name: ts-vpn5
    hostname: vpn5
    restart: unless-stopped
    environment:
      - TS_AUTHKEY=${TS_AUTHKEY:-}
      - TS_EXTRA_ARGS=--login-server=https://vpn2.hangocthanh.io.vn --hostname=vpn5 --accept-dns=false
      - TS_STATE_DIR=/var/lib/tailscale
      - TS_USERSPACE=false
      - TS_SOCKET=/var/run/tailscale/tailscaled.sock
    volumes:
      - tailscale_vpn5:/var/lib/tailscale
      - ts_sock:/var/run/tailscale
    devices:
      - /dev/net/tun
    cap_add:
      - NET_ADMIN
    networks:
      - pangolin_net

networks:
  pangolin_net:
    external: true
    name: pangolin_network

volumes:
  tailscale_vpn5:
  ts_sock:
```

### Traefik config (TCP:443 → relay:8080)

```yaml
# traefik-relay-vpn5.yml — giống DERP config cũ
http:
  routers:
    relay-vpn5:
      rule: "Host(`vpn5.hangocthanh.io.vn`)"
      entryPoints:
        - websecure
      service: relay-vpn5
      tls:
        certResolver: letsencrypt
  services:
    relay-vpn5:
      loadBalancer:
        servers:
          - url: "http://relay-vpn5:8080"
        passHostHeader: true
```

**UDP:41641 mở trực tiếp ra ngoài** (không qua Traefik, vì Traefik không route UDP).

---

## Phần 9: Challenges & Gotchas

### 1. PacketForwarder chỉ được gọi khi dest NOT locally connected

`derpserver.AddPacketForwarder(destKey, fwd)` — forwarder chỉ được gọi khi destKey KHÔNG có TCP DERP connection đến server này.

**Nếu votam cũng kết nối vào relay qua TCP DERP**, forwarder sẽ KHÔNG được gọi — derpserver sẽ route qua votam's TCP conn (bình thường, không qua UDP).

Giải pháp: **votam không connect vào relay**. Headscale config để votam dùng DERP region khác (vpn3/vpn4). Relay chỉ nhận ITOPS.

Hoặc: Fork derpserver để có hook cho cả locally-connected peers.

### 2. Inject reply về ITOPS — selfClient trick

derpserver không expose `InjectRecvPacket()`. Cách inject FrameRecvPacket về ITOPS:
- Chạy một `derphttp.Client` với **votam's private key** (hoặc dedicated relay key) kết nối vào chính derpserver
- Khi UDP reply từ votam đến, gọi `selfClient.Send(itops_pubkey, payload)`
- derpserver thấy message từ "votam" → tạo FrameRecvPacket(src=votam) → gửi về ITOPS

**Lưu ý**: relay phải giữ votam's private key để selfClient có thể impersonate votam. Đây là acceptable vì relay và votam đều là infrastructure do bạn control. Hoặc dùng dedicated relay key (không phải votam key) — nhưng khi đó ITOPS sẽ thấy src != votam pubkey.

### 3. WireGuard index lifetime

Handshake index thay đổi sau mỗi ~180 giây (WireGuard rekeying). Routing table phải xử lý:
- Index cũ expires → new HandshakeInit → new sender_index → new table entry
- Xóa entry cũ khi session idle > 5 phút

### 4. votam behind symmetric NAT

Nếu votam ở sau symmetric NAT: mỗi destination sẽ có external port khác nhau. Port trong `PeerStatus.CurAddr` (từ sidecar) là port votam dùng để nói chuyện với **sidecar**. Với relay's UDP socket (different source port), votam's NAT có thể map khác.

Giải pháp: gửi UDP packet đến Addrs list, chờ reply. Reply source port là correct endpoint.

### 5. DERP-Fast-Start header

ITOPS client v1.86+ có thể gửi `DERP-Fast-Start: 1` header. `derpserver.Handler()` tự handle, nhưng nếu tự handle HTTP Upgrade thì phải check header này.

### 6. Headscale v0.27 bug #2846

Headscale v0.27.1 không propagate peer endpoints → sidecar có thể không biết votam's UDP addr (nếu sidecar dùng Headscale để get peer list). Giải pháp:
- Sidecar dùng **DERP để exchange disco** với votam (không cần endpoint propagation)
- Khi sidecar và votam đã disco xong, sidecar có CurAddr của votam
- Headscale bug chỉ ảnh hưởng peer list đồng bộ, không ảnh hưởng disco probing thực tế

---

## Phần 10: Implementation plan

### Giai đoạn 1 — Proof of concept (tuần 1-2)

```
[x] Go module setup với tailscale.com dependency
[x] Basic derpserver.New() + HTTP handler (chạy được DERP TCP)
[x] ts-sidecar kết nối, LocalClient.Status() đọc được CurAddr
[ ] PacketForwarder cơ bản: log packets, detect dest có UDP
[ ] WGForwarder: gửi WireGuard payload qua UDP đến votam
[ ] selfClient trick: inject reply về ITOPS TCP
[ ] Test: ITOPS ping votam qua relay
```

### Giai đoạn 2 — Session management (tuần 2-3)

```
[ ] SessionTable: track sender_index / receiver_index
[ ] Proper routing table cho multi-client
[ ] UDP socket per session
[ ] Handle WireGuard rekeying (index rotation)
[ ] Fallback: UDP fail → TCP DERP (error handling)
```

### Giai đoạn 3 — Production hardening (tuần 3-4)

```
[ ] Docker container + CI/CD (giống vpn4 pattern)
[ ] Metrics (Prometheus): packets/s, UDP vs TCP ratio, active sessions
[ ] ~~Headscale derp.yaml entry (region 1002 vpn5)~~ — lịch sử: `derp.yaml` đã bị xóa (2026-07-04), DERPMap nay lấy từ DB qua `/derpmap.json` + `auto_update_enabled`
[ ] Health check endpoint /relay/probe
[ ] Integration tests: ITOPS→votam roundtrip, rekeying, reconnect
```

---

## Tham khảo quan trọng

- `tailscale.com/derp/derpserver` — `Server`, `PacketForwarder` interface
- `tailscale.com/derp/derphttp` — `Client` để connect vào derpserver
- `tailscale.com/client/local` — `LocalClient.Status()` cho endpoint discovery
- `tailscale.com/ipn/ipnstate` — `PeerStatus.CurAddr`, `PeerStatus.Relay`
- `tailscale.com/types/key` — `NodePublic`, `NodePrivate`, `NodePublicFromRaw32()`
- WireGuard whitepaper: HandshakeInitiation/Response field layout (little-endian uint32)
- Headscale #2846: endpoints null bug (không ảnh hưởng disco probing)
- Headscale #2841: Peer Relay support (target v0.29, không cần cho approach này)
