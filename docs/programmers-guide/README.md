# Programmer's Guide — .NET 10 Starter Suite

This guide covers the five production-shaped starters built in this workspace:

| # | Project | Path | What it is |
|---|---|---|---|
| 1 | **MicroserviceStarter** | `D:\MicroserviceStarter` | Clean-architecture microservice: CQRS, EF Core + PostgreSQL, MassTransit/RabbitMQ, transactional outbox, gRPC, K8s |
| 2 | **RagStarter** | `D:\RagStarter` | Local-first RAG chat over your documents: `Microsoft.Extensions.AI`, Ollama, SSE streaming, Blazor UI |
| 3 | **BlockchainStarter** | `D:\BlockchainStarter` | Blockchain node from scratch: SHA-256, Merkle SPV proofs, ECDSA P-256, PoW mining, Blazor explorer |
| 4 | **McpStarter** | `D:\McpStarter` | MCP server (stdio + Streamable HTTP) exposing tools, resources and prompts to AI clients |
| 5 | **TunnelStarter** | `D:\TunnelStarter` | Self-hosted HTTP tunnel (`ngrok` alternative): WebSocket relay, CLI agent, traffic inspector & replay studio |

They deliberately share the **same architecture and conventions**, so learning one teaches you the other four.

---

## 1. Which starter should I copy from?

```
Do you need message brokers, a database, gRPC, and deployment manifests?
  └─ yes ──► MicroserviceStarter        (service-to-service backend)

Does the app need an LLM, embeddings, document ingestion, or streaming answers?
  └─ yes ──► RagStarter                 (AI / RAG product)

Must an AI client (Claude, Copilot, Cursor) call your data or actions?
  └─ yes ──► McpStarter                 (MCP server, stdio + HTTP)

Do you need a verifiable, append-only ledger or cryptographic integrity?
  └─ yes ──► BlockchainStarter          (crypto / ledger / audit-trail style)

Do you need to expose local HTTP services, inspect webhooks, or replay traffic?
  └─ yes ──► TunnelStarter              (WebSocket relay + CLI agent + replay UI)

Otherwise ──► start from MicroserviceStarter and delete the Products slice.
```

| | MicroserviceStarter | RagStarter | BlockchainStarter | McpStarter | TunnelStarter |
|---|---|---|---|---|---|
| Projects | 8 | 9 | 9 | 8 | 10 |
| Databases | PostgreSQL | SQLite | SQLite | SQLite | SQLite |
| External infra | Postgres, RabbitMQ, Redis, Docker | none (Ollama optional) | none | none | none |
| Tests | 12 (needs Docker for integration) | 24 (no Docker) | 16 (no Docker) | 20 (no Docker) | 18 (no Docker) |
| API port | Kestrel default (`:5000`) | `:5080` | `:5090` | `:5095` (`/mcp`) | `:5098` |
| UI | none | Blazor `:5081` | Blazor `:5091` | none | Blazor `:5099` |
| Migrations included | ❌ (generate first) | ✅ | ✅ | ✅ | ✅ |

`McpStarter` is the only one that talks to an **AI client** rather than serving humans
directly; its "UI" is Claude Desktop / VS Code.

---

## 2. The shared architecture

All four use the same five layers and the same dependency rule:

```
Web / Api  →  Infrastructure  →  Application  →  Domain  →  SharedKernel
```

Dependencies **only** point inward. This is not a suggestion: each project has an
architecture test that fails the build if someone violates it.

### What lives where

| Layer | Contains | Must NOT contain |
|---|---|---|
| `SharedKernel` | `Result`, `Error`, `ValidationError`, `Entity`, `IDateTimeProvider` | anything else |
| `Domain` | entities, value objects, domain errors, pure algorithms, domain events | EF Core, HTTP, DI, logging |
| `Application` | use cases (vertical slices), abstractions (`I*`), validators, decorators | EF Core queries against provider types, HTTP, SDKs |
| `Infrastructure` | EF Core `DbContext`, external clients, provider SDKs, background services | business rules |
| `Api` / `Web` | endpoints, DI wiring, middleware, UI | business rules |

### The `Result` pattern (read this first)

No exceptions for expected failures. Every use case returns `Result` or `Result<T>`:

```csharp
Result<Product> result = await handler.Handle(command, cancellationToken);

if (result.IsFailure)
{
    // result.Error.Code / .Description / .Type
}

var product = result.Value; // throws if the result is a failure
```

`Error.Type` maps directly to HTTP in `CustomResults.Problem`:

| `ErrorType` | HTTP |
|---|---|
| `Validation`, `Problem` | 400 |
| `NotFound` | 404 |
| `Conflict` | 409 |
| `Failure` | 500 |

`ValidationError` additionally serialises to a problem-details `errors` array.

### Vertical slices, not layers-in-folders

Every use case is one folder:

```
Application/Products/Create/
    CreateProductCommand.cs          ← the request (record)
    CreateProductCommandHandler.cs   ← the logic
    CreateProductCommandValidator.cs ← FluentValidation rules
```

Handlers are **auto-registered by Scrutor** — you never edit `DependencyInjection.cs`
when adding a use case. Every handler is wrapped, in order, with:

1. `ValidationDecorator` — runs validators, short-circuits into a `ValidationError`
2. `LoggingDecorator` — logs start/finish and failures

Registrations use `TryDecorate` (not `Decorate`) so an interface with **zero**
implementations does not crash startup at design time.

---

## 3. Shared conventions

| Topic | Convention |
|---|---|
| Use case naming | `<Verb><Noun>Command` / `<Verb><Noun>Query` |
| Handler visibility | `internal sealed class` + `InternalsVisibleTo` the test projects |
| Validation | FluentValidation in a separate `Validator` class, never in the handler |
| Errors | static `XxxErrors` class returning `Error.Xxx(...)` with a stable code like `Products.NotFound` |
| Time | inject `IDateTimeProvider`, never call `DateTime.UtcNow` directly |
| Endpoints | one `MapXxxEndpoints` static class per area, called from `Program.cs` |
| HTTP errors | `result.Match(Results.Ok, CustomResults.Problem)` — never hand-roll responses |
| Tests | one folder per concern: `UnitTests`, `ArchitectureTests`, `IntegrationTests` |

---

## 4. Toolchain: build it correctly

The machine has **.NET SDK 8.0.203 on `PATH`**, which cannot target `net10.0`.
The working SDK is installed at `D:\dotnet` (10.0.403).

Set these for every shell session:

```powershell
$env:DOTNET_ROOT='D:\dotnet'
$env:DOTNET_CLI_HOME='D:\dotnet-cli-home'
$env:NUGET_PACKAGES='D:\nuget-packages'
$env:DOTNET_SKIP_FIRST_TIME_EXPERIENCE='1'
$env:TMP='D:\dotnet-tmp'; $env:TEMP='D:\dotnet-tmp'
```

Then always invoke the explicit binary:

```powershell
& 'D:\dotnet\dotnet.exe' build <project>.slnx
& 'D:\dotnet\dotnet.exe' test <project>.slnx
& 'D:\dotnet\dotnet.exe' run --project src/Api
```

**EF Core tooling:** the globally installed `dotnet-ef` is **7.0.5** and cannot touch
EF Core 10 projects. RagStarter and BlockchainStarter ship a local manifest
(`dotnet-tools.json`) pinning `dotnet-ef` 10.0.9:

```powershell
& 'D:\dotnet\dotnet.exe' tool restore
& 'D:\dotnet\dotnet.exe' tool run dotnet-ef migrations add <Name> `
    --project src/Infrastructure --startup-project src/Api --output-dir Database/Migrations
```

**Packages:** all four use Central Package Management (`Directory.Packages.props`).
Add a version there once, then reference it by name only. Never put a version in a
`.csproj`.

---

## 5. Recipe: add a new feature (works in all four)

1. **Domain** — add the entity + a `XxxErrors` class (+ a domain event if other code cares).
2. **Infrastructure** — add `IEntityTypeConfiguration<T>` in `Database/Configurations`
   (or `Database/XxxConfiguration.cs` in MicroserviceStarter).
3. **Application** — create `Application/<Area>/<UseCase>/` with request, handler and
   validator. No DI edits: Scrutor finds it.
4. **Api** — add the endpoint to `Endpoints/<Area>Endpoints.cs` and confirm
   `Map<Area>Endpoints()` is called in `Program.cs`.
5. **Migration** — `dotnet-ef migrations add <Name>` (see above). RagStarter and
   BlockchainStarter apply migrations on startup.
6. **Tests** — unit test for the handler + validator, integration test for the HTTP
   round-trip. The architecture tests need no changes and will catch layering mistakes.
7. **Docs** — update `requests.http` and the project `README.md`.

> Rule of thumb: if you find yourself editing `DependencyInjection.cs` for a normal
> use case, something is off — only new *infrastructure* belongs there.

---

## 6. Gotchas we already hit (save yourself the debugging)

| # | Symptom | Cause / fix |
|---|---|---|
| 1 | `NETSDK1045: does not support net10.0` | You used the system `dotnet` 8.0.203. Use `D:\dotnet\dotnet.exe`. |
| 2 | `NU1605: detected package downgrade` | A transitive package needs a newer `Microsoft.Extensions.*`. Bump the pin in `Directory.Packages.props`. |
| 3 | `Could not find registered services for ICommandHandler<TCommand>` at `dotnet ef` time | Scrutor `Decorate` throws when an interface has zero implementations. Use `TryDecorate`. |
| 4 | Integration tests silently use the wrong provider/connection | Config read at registration time is too early for `WebApplicationFactory`. Read config **inside** the factory lambda. |
| 5 | Hashes change after saving to SQLite | SQLite returns `DateTimeKind.Unspecified`; `"O"` format then drops the `Z`. Normalize with `DateTime.SpecifyKind(x, DateTimeKind.Utc)`. |
| 6 | `Block #0 Hash or Proof-of-Work is invalid` after reload | Same as #5, or transaction order lost. Persist an explicit `PositionInBlock` and sort by it. |
| 7 | SSE test fails on a phrase that is clearly present | Tokens stream separately; parse the `data:` frames and concatenate `Delta` texts. |
| 8 | `HybridCache` throws when a cached factory returns `null` | It does not cache nulls. Catch `InvalidOperationException` and return `default`. |
| 9 | Health check for RabbitMQ won't compile | `AspNetCore.HealthChecks.Rabbitmq` 9.x takes a connection factory, and RabbitMQ.Client 7 is async (`CreateConnectionAsync`). |
| 10 | `AddRabbitMQ`/versioning build errors | MassTransit 9 and `Asp.Versioning` 10 changed APIs (`Asp.Versioning.Builder`). Copy the working calls from the project. |

---

## 7. Testing strategy

Every project uses the same three test projects and the same intent:

| Project | Proves | Needs |
|---|---|---|
| `ArchitectureTests` (NetArchTest) | layer boundaries are intact | nothing |
| `UnitTests` (xUnit + Shouldly + NSubstitute/EF InMemory) | handlers, validators, domain algorithms | nothing |
| `IntegrationTests` (`WebApplicationFactory`) | the real HTTP + DB round trip | MicroserviceStarter: **Docker**; the other two: nothing |

Run everything:

```powershell
foreach ($p in 'D:\MicroserviceStarter','D:\RagStarter','D:\BlockchainStarter') {
    Push-Location $p
    & 'D:\dotnet\dotnet.exe' test
    Pop-Location
}
```

**What is *not* covered** (by design — check the per-project guides): no load tests, no
auth tests, no chaos/network-partition tests, no real-model tests in RagStarter, and no
multi-node consensus test in BlockchainStarter.

---

## 8. Per-project guides

- [`01-microservice-starter.md`](01-microservice-starter.md)
- [`02-rag-starter.md`](02-rag-starter.md)
- [`03-blockchain-starter.md`](03-blockchain-starter.md)
- [`04-mcp-starter.md`](04-mcp-starter.md)
- [`05-tunnel-starter.md`](05-tunnel-starter.md)
