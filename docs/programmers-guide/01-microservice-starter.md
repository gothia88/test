# 01 — MicroserviceStarter

**Path:** `D:\MicroserviceStarter` · **Type:** production-shaped service backend ·
**Ports:** Kestrel default (configure explicitly) · **Infra:** PostgreSQL, RabbitMQ, Redis

Use it when the problem is *service-to-service*: APIs, persistence, messaging,
deployment. Delete the sample `Products` slice and build your domain in its place.

---

## 1. Solution map

```
src/
  SharedKernel/     Result/Error, Entity + domain events, IDateTimeProvider
  Domain/           Products aggregate, ProductErrors, ProductCreatedDomainEvent
  Application/      Products/{Create,GetById,List,Delete}
                    Abstractions: IApplicationDbContext, ICacheService, IEventBus,
                                  IDomainEventsDispatcher, PagedList
                    Behaviors: ValidationDecorator, LoggingDecorator
                    Persistence: DomainEventsDbContext
                    Contracts: ProductCreatedIntegrationEvent
  Infrastructure/   Database (EF Core 10 + Npgsql, snake_case)
                    Caching (HybridCache + Redis)
                    Messaging (MassTransit 9 + RabbitMQ, ProductCreatedConsumer)
                    Outbox (OutboxMessage, OutboxEventBus, OutboxProcessorBackgroundService)
  Api/              versioned endpoints, JWT, health, OTel, Scalar, gRPC service
k8s/                Kustomize: namespace, configmap, secret, postgres, rabbitmq, redis, api + HPA
tests/              Architecture (4), Application.UnitTests (8), IntegrationTests (Testcontainers)
```

**Dependency flow:** `Api → Infrastructure → Application → Domain → SharedKernel`.

---

## 2. Trace one request end to end

`POST /api/v1/products` with a product payload:

1. `Api/Endpoints/Products/ProductEndpoints.cs` — the versioned group binds
   `CreateProductCommand` and resolves `ICommandHandler<CreateProductCommand, Guid>`.
2. `ValidationDecorator` runs `CreateProductCommandValidator`.
3. `CreateProductCommandHandler` checks the SKU is unique, creates the `Product`,
   raises `ProductCreatedDomainEvent`, adds it to `IApplicationDbContext`.
4. Because the context derives from `DomainEventsDbContext`, `SaveChangesAsync`
   dispatches domain events after saving.
5. The integration event is **staged in the outbox** (not published inline), then saved
   in the same transaction as the product.
6. `OutboxProcessorBackgroundService` (a hosted service, 2s poll) publishes
   `ProductCreatedIntegrationEvent` through MassTransit to RabbitMQ.
7. `ProductCreatedConsumer` receives it and logs.

That is the whole "no dual-write" story: **product + outbox commit together**.

### Reading paths

`GET /api/v1/products/{id}` goes through `GetProductByIdQueryHandler`, which uses
`ICacheService` (HybridCache: L1 memory, L2 Redis). `DELETE` is `RequireAuthorization()`.

---

## 3. Configuration

| Key | Default | Notes |
|---|---|---|
| `ConnectionStrings:Database` | `Host=localhost;Port=5432;...` | PostgreSQL |
| `ConnectionStrings:Redis` | `localhost:6379` | empty ⇒ memory-only cache |
| `Messaging:Transport` | `RabbitMQ` | set `InMemory` for tests / single-node dev |
| `Messaging:Host` / `Username` / `Password` | `localhost` / `guest` / `guest` | |
| `Jwt:Secret` / `Issuer` / `Audience` | dev placeholders | **move to secrets** |

There is **no `Urls` key and no `launchSettings.json`**, so Kestrel uses its default
binding. Be explicit:

```powershell
$env:ASPNETCORE_URLS='http://localhost:5080'
& 'D:\dotnet\dotnet.exe' run --project src/Api
```

---

## 4. Run

```powershell
cd D:\MicroserviceStarter
docker compose up -d                      # postgres :5432, rabbitmq :5672/:15672, redis :6379
$env:ASPNETCORE_URLS='http://localhost:5080'
& 'D:\dotnet\dotnet.exe' run --project src/Api
```

- Scalar UI: `http://localhost:5080/scalar/v1`
- Health: `http://localhost:5080/health`
- RabbitMQ UI: `http://localhost:15672`

Docker publish path uses port **8080** (`docker-compose.yml`).

### ⚠️ First-run requirement: migrations

This project has **no EF migration yet**. Nothing will create the schema.
Generate it before the first real run:

```powershell
& 'D:\dotnet\dotnet.exe' tool restore
& 'D:\dotnet\dotnet.exe' tool run dotnet-ef migrations add InitialCreate `
    --project src/Infrastructure --startup-project src/Api
& 'D:\dotnet\dotnet.exe' tool run dotnet-ef database update `
    --project src/Infrastructure --startup-project src/Api
```

(The integration tests do not need this — they use `EnsureCreated()` against a
Testcontainers PostgreSQL.)

---

## 5. Extending it

**Pattern for a new aggregate** — replace `Product` with your own:

| Step | File |
|---|---|
| 1 | `src/Domain/<Area>/<Entity>.cs` + `<Area>Errors.cs` |
| 2 | `src/Infrastructure/Database/<Entity>Configuration.cs` |
| 3 | `src/Application/<Area>/<UseCase>/…` (auto-registered) |
| 4 | `src/Api/Endpoints/<Area>/<Area>Endpoints.cs` + `.Map<Area>Endpoints()` |
| 5 | migration (above) |
| 6 | `tests/…/Application.UnitTests` + `IntegrationTests` |

**Add caching** — inject `ICacheService` into a query handler:

```csharp
Product? product = await cacheService.GetOrCreateAsync($"product:{id}",
    async ct => await context.Products.SingleOrDefaultAsync(p => p.Id == id, ct),
    TimeSpan.FromMinutes(5), cancellationToken);
```

**Publish an event** — call `IEventBus.PublishAsync(msg, ct)`. It stages into the outbox,
so **call it before `SaveChangesAsync`** (the current handler does exactly that).

**Add a gRPC method** — extend `Protos/products.proto`, implement the base in
`Api/Services/ProductGrpcService.cs`, `MapGrpcService` is already wired.

**Add a K8s secret** — edit `k8s/secret.yaml` locally only; use External Secrets /
Sealed Secrets / Vault in production.

---

## 6. Tests

```powershell
& 'D:\dotnet\dotnet.exe' test --filter "FullyQualifiedName!~IntegrationTests"   # 12 fast
& 'D:\dotnet\dotnet.exe' test --filter "FullyQualifiedName~IntegrationTests"    # needs Docker
```

- **Architecture (4):** each layer may not reference the ones above it.
- **Unit (8):** create handler (success + duplicate SKU), validator, `Result`.
- **Integration:** upload → create → get-by-id over real HTTP + Postgres container.

---

## 7. Known limits / next steps

1. **No migration** — the single biggest gap; generate it as shown in §4.
2. **Outbox is at-least-once, naïve polling.** No per-message retry/backoff, no
   poison-message quarantine, no "processing" lease. Duplicates are possible if the
   process dies between publish and marking processed. Harden it (retry + dead-letter,
   or MassTransit's built-in EF outbox) before relying on exactly-once-ish semantics.
3. **No identity feature.** JWT validation is wired; token issuance/user store is yours.
4. **Secrets are placeholders** (`Jwt:Secret`, DB password).
5. **MassTransit 9 / Asp.Versioning 10 are very new.** If your team prefers stability,
   pin older majors and expect API differences.
