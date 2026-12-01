# 05 — TunnelStarter

**Path:** `D:\TunnelStarter` · **Type:** self-hosted HTTP tunnel, CLI agent & traffic inspector ·
**Ports:** Relay API `:5098`, Blazor Inspector `:5099` · **Infra:** none (SQLite)

Use it when you need a self-hosted **`ngrok` / `cloudflared` / `kiri`** equivalent to expose a
local HTTP server behind NAT/firewalls, inspect incoming webhook payloads (Stripe, GitHub,
Telegram…), and replay captured HTTP requests with one click.

---

## 1. Solution map

```
src/
  SharedKernel/     Result/Error, Entity, IDateTimeProvider
  Domain/           Tunnels (SubdomainRules, TunnelInfo, TunnelErrors)
                    Protocol (TunnelFrame, TunnelHttpRequestPayload, TunnelHttpResponsePayload)
                    Inspector (CapturedExchange)
  Application/      Tunnels/ListActive · Proxy/Forward ·
                    Inspector/{ListExchanges,GetExchange,Replay}
                    Abstractions: ITunnelSessionManager, ITunnelDbContext
  Infrastructure/   Tunnels (WebSocketTunnelSessionManager, TunnelAgentBridge,
                             WebSocketFrameSerializer)
                    Database (TunnelDbContext, InitialCreate migration, design-time factory)
  Api/              Relay Server (:5098): /_tunnel/connect (WebSocket), /t/{subdomain}/{**path},
                    /api/tunnels, /api/inspector/*, /demo-target/*, Scalar UI
  Agent/            CLI Tunnel Agent (connects outbound via ClientWebSocket)
  Web/              Blazor Interactive Server Traffic Inspector & Replay Studio (:5099)
tests/              Unit (11) · Architecture (4) · Integration (3, real WebSocket bridge)
```

**Dependency flow:** `Web / Agent / Api → Infrastructure → Application → Domain → SharedKernel`.

---

## 2. Multiplexed WebSocket protocol & request flow

```
Developer machine (behind NAT)                 Public Relay Server (:5098)
┌────────────────────────────┐                 ┌───────────────────────────────────┐
│ src/Agent                  │ ── WebSocket ─► │ /_tunnel/connect?subdomain=demo   │
│ TunnelAgentBridge          │    (outbound)   │ WebSocketTunnelSessionManager     │
│   │                        │                 │   ▲                               │
│   ▼                        │                 │   │ correlate by Guid RequestId   │
│ Local target (:3000, etc.) │                 │ POST /t/demo/webhooks/stripe      │
└────────────────────────────┘                 └───────────────────────────────────┘
```

### Trace of one proxied webhook (`POST /t/demo/webhooks/stripe?env=test`)

1. `TunnelEndpoints.ProxyIngressAsync` reads the incoming method, path/query, headers, and
   body (base64-encoded) and dispatches `ForwardTunnelRequestCommand`.
2. `ForwardTunnelRequestCommandHandler` starts a `Stopwatch` and calls
   `ITunnelSessionManager.ForwardHttpRequestAsync("demo", payload)`.
3. `WebSocketTunnelSessionManager` looks up the active WebSocket for `"demo"`, registers a
   `TaskCompletionSource<TunnelHttpResponsePayload>` keyed by `RequestId`, and sends a
   `TunnelFrame(HttpRequest)` over the WebSocket (protected by a per-session `SemaphoreSlim`).
4. On the agent side, `TunnelAgentBridge` receives the frame, strips hop-by-hop headers,
   executes the HTTP request against the local target via `HttpClient`, and sends back a
   `TunnelFrame(HttpResponse)` with the same `RequestId`.
5. The relay completes the `TaskCompletionSource`, persists a `CapturedExchange` row to
   SQLite (including duration ms and up to 64 KB of request/response body), and writes the
   status, headers (`X-Tunnel-Exchange-Id`), and body back to the caller.

### One-click replay (`POST /api/inspector/exchanges/{id}/replay`)

`ReplayCapturedExchangeCommandHandler` loads the original `CapturedExchange` from SQLite and
invokes `ForwardTunnelRequestCommand` with `IsReplay = true` and `ReplayedFromId = original.Id`.
The request travels through the live agent WebSocket again and records a new linked exchange.

---

## 3. Configuration & CLI arguments

### Relay Server (`src/Api/appsettings.json`)

| Key | Default | Notes |
|---|---|---|
| `Urls` | `http://localhost:5098` | Relay + public ingress + Inspector REST API |
| `ConnectionStrings:Database` | `Data Source=tunnel.db` | SQLite database for captured traffic |

### CLI Agent (`src/Agent`)

| Flag | Default | Purpose |
|---|---|---|
| `--relay` | `ws://localhost:5098` | Base WebSocket URL of the relay server |
| `--subdomain` | `demo` | Public tunnel slug (`3–32` lowercase alphanumeric/hyphen chars) |
| `--target` | `http://localhost:5098/demo-target` | Local HTTP server to forward requests to |

---

## 4. Run

```powershell
cd D:\TunnelStarter

# 1. Start the Relay Server (:5098, Scalar at /scalar/v1)
& 'D:\dotnet\dotnet.exe' run --project src/Api

# 2. Start the CLI Tunnel Agent
& 'D:\dotnet\dotnet.exe' run --project src/Agent -- --relay ws://localhost:5098 --subdomain demo --target http://localhost:5098/demo-target

# 3. Start the Blazor Traffic Inspector & Replay Studio (:5099)
& 'D:\dotnet\dotnet.exe' run --project src/Web
```

Send a test webhook through the tunnel:

```powershell
curl.exe -i -X POST http://localhost:5098/t/demo/webhooks/stripe?env=test `
  -H "Content-Type: application/json" `
  -d "{\"event\":\"invoice.paid\",\"amount\":4900}"
```

Open `http://localhost:5099` to inspect the captured headers/bodies and click **Replay**.

---

## 5. Extending it

**Authenticate tunnel agents** — add a bearer token or API key check in `/_tunnel/connect`
before calling `AcceptWebSocketAsync()`, and pass the header via
`ClientWebSocket.Options.SetRequestHeader("Authorization", ...)` in `src/Agent/Program.cs`.

**Route by `Host` header (`{subdomain}.tunnel.example.com`)** — add a small middleware before
`MapTunnelEndpoints` that checks `httpContext.Request.Host.Host`, extracts the leading label,
and rewrites the path to `/t/{subdomain}{path}`.

**Filter / clear captured exchanges** — add a `DeleteCapturedExchangesCommand` slice in
`Application/Inspector/` and wire a "Clear History" button in `Inspector.razor`.

---

## 6. Tests

```powershell
& 'D:\dotnet\dotnet.exe' test          # 18 tests, no Docker, no external servers
```

- **Unit (11):** subdomain validation, normalization, length bounds, and reserved-word guards.
- **Architecture (4):** Clean Architecture inward-only dependency rules.
- **Integration (3):** uses `WebApplicationFactory<Program>` +
  `TestServer.CreateWebSocketClient()` to connect a real in-memory WebSocket agent running
  `TunnelAgentBridge.RunBridgeLoopAsync`, posts a webhook to `/t/payments/webhooks/stripe`,
  verifies the response and SQLite capture, and executes `/replay`.

---

## 7. Known limits / production checklist

1. **`/_tunnel/connect` is unauthenticated by default.** Require a shared secret or per-user
   token before exposing the relay on a public IP.
2. **Request and response bodies are buffered in memory** (and truncated at 64 KB in the
   SQLite inspector table). For large file uploads or SSE/WebSocket passthrough, switch the
   wire protocol to chunked binary frames.
3. **Single-instance relay state.** Active WebSocket sessions live in `WebSocketTunnelSessionManager`
   in process memory; horizontal scaling requires sticky routing or a backplane.
4. **No rate limiting or per-subdomain bandwidth quotas.** Add ASP.NET Core rate-limiting
   middleware on `/t/{subdomain}` in production.
