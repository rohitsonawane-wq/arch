# BCD Japan Backend — Architecture & Service Communication

> Comprehensive reference for the `bcd-japan` backend stack: services, how they
> talk to each other, auth, data isolation, and deployment topology.
> Diagrams are [Mermaid](https://mermaid.js.org/) — they render on GitHub.

---

## 1. Overview

The platform is a **NestJS microservice system** behind a single HTTP edge.

- **One public HTTP entry point:** `api-gateway`. It terminates HTTP, validates
  Keycloak JWTs, enforces rate limits, and fans requests out to the right
  internal service.
- **Downstream services are TCP microservices** (`@nestjs/microservices`,
  `Transport.TCP`). They expose **no public HTTP API** — only NestJS
  `@MessagePattern` handlers — and are reachable only inside the Docker network.
- **One Postgres instance, schema-per-service** with a dedicated DB role per
  service. No cross-schema joins; cross-service data is resolved via TCP calls.
- **Keycloak** is the identity provider (OIDC). The gateway is the only
  component that verifies tokens.

### Service map

| Service | Repo | Internal TCP | Health (HTTP) | DB schema | DB role |
|---|---|---|---|---|---|
| api-gateway | `bcd-japan-backend-api-gateway` | — (HTTP `GATEWAY_PORT` 3000) | — | — | — |
| user-service | `bcd-japan-user-service` | 3001 | (HTTP 3000 in-container) | `users` | `user_svc` |
| booking-service | `bcd-japan-booking-service` | 3002 | 3012 | `booking` | `booking_svc` |
| lookup-service | `bcd-japan-lookup-service` | 3003 | 3013 (default) | `lookup` | `lookup_svc` |
| integration-service | `bcd-japan-integration-service` | (planned, same pattern) | — | `integration` | `integration_svc` |
| keycloak | upstream image | — | 8080 | own Postgres | — |
| postgres (app) | `postgres:17-alpine` | 5432 (host `5438`) | — | — | — |
| nginx-proxy | `nginx:alpine` | — | :3000 / :443 / :8444 | — | — |

> Note: the service-side HTTP ports (3012 etc.) are **health/liveness only** —
> they are not an API surface.

---

## 2. High-level architecture

```mermaid
flowchart TB
    Client["Web / Mobile Client"]

    subgraph Edge["Public edge"]
        Nginx["nginx-proxy<br/>:3000 / :443 / :8444<br/>TLS termination"]
    end

    subgraph DockerNet["Docker network (private)"]
        GW["api-gateway<br/>HTTP :3000<br/>JWT verify · throttle · routing"]

        subgraph Services["TCP microservices (no public HTTP)"]
            US["user-service<br/>TCP :3001"]
            BS["booking-service<br/>TCP :3002"]
            LS["lookup-service<br/>TCP :3003"]
            IS["integration-service<br/>(planned)"]
        end

        PG[("Postgres :5432<br/>schemas: users · booking · lookup · integration")]
    end

    KC["Keycloak<br/>OIDC · JWKS"]

    Client -->|HTTPS| Nginx
    Nginx -->|HTTP| GW
    GW -.->|"verify JWT via JWKS"| KC
    GW -->|"TCP ClientProxy.send(pattern, payload)"| US
    GW -->|"TCP ClientProxy.send(pattern, payload)"| BS
    GW -->|"TCP ClientProxy.send(pattern, payload)"| LS
    GW -->|"TCP"| IS
    US --> PG
    BS --> PG
    LS --> PG
    IS --> PG
    Client -.->|"login / token"| KC
```

**Key properties**

- The only way in is the gateway. Services trust the gateway and never see a
  JWT or an HTTP request.
- Services are isolated at the DB layer by role + schema, so a compromised
  service cannot read another service's data.
- The internal transport is a NestJS abstraction (message patterns), not raw
  sockets — the transport can be swapped later without rewriting handlers.

---

## 3. How services communicate (the canonical pattern)

Every gateway → service call follows the same shape:

```
HTTP controller (gateway)
   → ClientProxy.send(PATTERN, payload)        // TCP, request/response
      → @MessagePattern(PATTERN) (service)
         → service method → TypeORM → Postgres
      ← response object
   ← unwrapped via firstValueFrom()
← HTTP JSON response
```

### Sequence: create a booking

```mermaid
sequenceDiagram
    participant C as Client
    participant N as nginx
    participant G as api-gateway
    participant K as Keycloak (JWKS)
    participant B as booking-service
    participant DB as Postgres (booking schema)

    C->>N: POST /api/v1/bookings (Bearer JWT)
    N->>G: forward HTTP
    G->>K: fetch/verify signing key (cached JWKS)
    K-->>G: key
    G->>G: verify iss/aud, require sub + tenant_id
    G->>G: ThrottlerGuard + RolesGuard
    G->>B: TCP send("booking.create", dto)
    B->>B: @MessagePattern("booking.create")<br/>ValidationPipe (APP_PIPE)
    B->>DB: INSERT booking
    DB-->>B: row
    B-->>G: { success, data, ... }
    G-->>N: HTTP 200/201 JSON
    N-->>C: response
```

### Gateway side (HTTP → TCP)

```ts
// bcd-japan-backend-api-gateway/src/modules/booking/bookings.controller.ts
@Controller('bookings')
export class BookingsController {
  constructor(
    @Inject('BOOKING_SERVICE') private readonly bookingClient: ClientProxy,
  ) {}

  @Post()
  create(@Body() dto: any) {
    return firstValueFrom(this.bookingClient.send('booking.create', dto));
  }
}
```

The `ClientProxy` is wired per module via `ClientsModule.register([...])`
with `Transport.TCP` and host/port from env:

```ts
// bcd-japan-backend-api-gateway/src/modules/booking/booking.module.ts
ClientsModule.register([{
  name: 'BOOKING_SERVICE',
  transport: Transport.TCP,
  options: {
    host: process.env.BOOKING_SERVICE_HOST || 'localhost',
    port: parseInt(process.env.BOOKING_SERVICE_TCP_PORT ?? '3002'),
  },
}])
```

Client tokens per module: `BOOKING_SERVICE`, `lookup-service`, `user_service`.

### Service side (TCP handler)

```ts
// bcd-japan-booking-service/src/modules/bookings/bookings.controller.ts
@Controller()
export class BookingsController {
  @MessagePattern(BOOKING_PATTERN.CREATE)   // 'booking.create'
  create(@Payload() dto: CreateBookingDto) {
    return this.bookingsService.create(dto);
  }
}
```

Each service boots as a **hybrid app**: a TCP microservice plus a tiny HTTP
listener used only for health checks.

```ts
// bcd-japan-booking-service/src/main.ts (shape shared by all TCP services)
const app = await NestFactory.create(AppModule);
app.useGlobalPipes(new ValidationPipe({ transform: true, whitelist: true, ... }));
app.connectMicroservice<MicroserviceOptions>({
  transport: Transport.TCP,
  options: { host: '0.0.0.0', port: parseInt(process.env.TCP_PORT ?? '3002') },
}, { inheritAppConfig: true });
await app.startAllMicroservices();
await app.listen(parseInt(process.env.HEALTH_PORT ?? '3012')); // health only
```

> Pattern naming convention: `<domain>.<entity>.<action>`
> (e.g. `booking.create`, `lookup.campaigns.list`). Patterns are defined as
> `*.patterns.ts` constants and **duplicated** between the gateway and the
> owning service so both sides agree on the string.

---

## 4. Authentication & authorization

Auth is enforced **entirely at the gateway**. Downstream services trust it.

```mermaid
sequenceDiagram
    participant C as Client
    participant K as Keycloak
    participant G as api-gateway
    participant S as service (TCP)

    C->>K: login (OIDC)
    K-->>C: access token (JWT: sub, tenant_id, roles)
    C->>G: request + Bearer JWT
    G->>K: JWKS (cached) — verify signature
    G->>G: KeycloakAuthGuard: check issuer + audience,<br/>require sub & tenant_id → req.user
    G->>G: RolesGuard: @Roles() vs token roles
    G->>G: ThrottlerGuard: rate limit
    G->>S: TCP send(pattern, { ...payload, auth/tenant })
    S-->>G: result (no auth knowledge)
    G-->>C: JSON
```

- **`KeycloakAuthGuard`** (global `APP_GUARD`): verifies the JWT against
  Keycloak's JWKS, enforces `KEYCLOAK_ISSUER` + `KEYCLOAK_AUDIENCE`, and
  requires `sub` and `tenant_id` claims. Result is attached as `req.user`.
- **`RolesGuard`** (global `APP_GUARD`): enforces `@Roles(...)` metadata.
- **`@Public()`** decorator opts a route out of auth (used by some routes such
  as the bookings controller today).
- **`ThrottlerGuard`** (global): `THROTTLE_LIMIT` requests per `THROTTLE_TTL_MS`.
- **Tenant isolation:** `tenant_id` from the token is propagated into payloads;
  domain rows carry `tenantId` / `createdBy` so services scope their queries.

Services receive only message-pattern payloads — **no JWT, no HTTP, not
publicly reachable**. This is a deliberate trust boundary.

---

## 5. Services in detail

### api-gateway (`bcd-japan-backend-api-gateway`)
HTTP edge, global prefix `api/v1`, helmet, CORS. Modules:

| Module | Routes (prefix `/api/v1`) | Talks to | Client token |
|---|---|---|---|
| `AuthModule` | (guards/JWKS, global) | Keycloak | — |
| `UsersModule` | `/users` | user-service | `user_service` |
| `BookingModule` | `/bookings`, `/itineraries` | booking-service | `BOOKING_SERVICE` |
| `LookupModule` | `/lookup`, `/hotels`, `/jr`, `/cars`, `/places`, `/airlines/*`, `/campaigns` | lookup-service | `lookup-service` |

### user-service (`bcd-japan-user-service`) — TCP 3001, schema `users`
Owns the `User` entity (name, Japanese name, email, gender, metadata,
soft-delete). Single `users` module exposing user message patterns.

### booking-service (`bcd-japan-booking-service`) — TCP 3002, schema `booking`
Owns the booking lifecycle. Modules: `bookings`, `itineraries`, `health`.

- `BookingEntity` → `OneToMany` `ItineraryEntity`; itineraries split into
  online/offline + intl variants for flight/hotel/car/JR, plus
  `payment-instrument`.
- Booking lifecycle enums: `BookingStatus` (pending → booked → confirmed →
  completed → cancelled), `BookingApprovalStatus`.
- Every booking row carries `tenantId` and `createdBy`.

**Booking message patterns** (`booking.*`):

| Pattern | Action |
|---|---|
| `booking.create` | create booking |
| `booking.draft` | save draft |
| `booking.final` | submit final |
| `booking.preview` | preview by id |
| `booking.list` | list (query) |
| `booking.listCompletedTrips` | completed trips per traveller |
| `booking.findOne` | get by id |
| `booking.update` | update (id pinned from URL, not body) |
| `booking.remove` | delete |

Plus an `itineraries.*` pattern set (see `itineraries.patterns.ts`).

### lookup-service (`bcd-japan-lookup-service`) — TCP 3003, schema `lookup`
Reference/master data + campaigns. Modules: `airlines`
(carriers / flight-classes / seat-preference / ticket-types), `cars`
(company / size), `hotels`, `jr`, `places`, `campaigns`, `health`, plus a
`SeedService` (seeds when `RUN_SEED=true`) and TypeORM migrations.

**Campaign message patterns** (`lookup.campaigns.*`):

| Pattern | Action |
|---|---|
| `lookup.campaigns.create` | create campaign |
| `lookup.campaigns.list` | list campaigns |
| `lookup.campaigns.getOne` | get one (with auth context) |
| `lookup.campaigns.update` | update |
| `lookup.campaigns.delete` | soft-delete |

`CampaignEntity` is rich: bilingual (eng/jp) fields, `priority`/`priorityRank`,
`status`, post-period window, `jsonb` media/content/metadata/audience,
`tenantId`, `createdBy*`, soft-delete. A `campaigns.scheduler.ts` handles
status transitions over the post period.

### integration-service (`bcd-japan-integration-service`) — planned
Schema `integration`, role `integration_svc`. Same TCP/`@MessagePattern`
pattern. Intended for SAP/GL extract and sync-failure surfacing
(see `SERVICES-PLAN.md`).

---

## 6. Data isolation

```mermaid
flowchart LR
    subgraph PG["Postgres: bcd_japan"]
        S1["schema: users"]
        S2["schema: booking"]
        S3["schema: lookup"]
        S4["schema: integration"]
    end
    US["user-service<br/>role user_svc"] --> S1
    BS["booking-service<br/>role booking_svc"] --> S2
    LS["lookup-service<br/>role lookup_svc"] --> S3
    IS["integration-service<br/>role integration_svc"] --> S4
```

- `init-schemas.sql` creates the four schemas + one login role per service,
  each granted `USAGE, CREATE` only on its own schema.
- **No FKs or JOINs across schemas.** Cross-service references are logical:
  resolve via TCP message patterns, or store snapshot copies
  (e.g. `client_name_snapshot`). See `ENTITIES.md` / `SERVICES-PLAN.md`.
- Lookup-service uses `DB_USERNAME`/`DB_PASSWORD`; every other service uses
  `DB_USER`/`DB_PASS` (easy to mix up).

---

## 7. Deployment topology

```mermaid
flowchart TB
    Internet --> Nginx["nginx-proxy<br/>:3000 :443 :8444<br/>TLS (letsencrypt)"]
    Nginx --> GW["api-gateway :3000"]
    GW --> BS["booking-service :3002"]
    GW --> LS["lookup-service :3003"]
    GW --> US["user-service :3001"]
    GW -.-> KC["keycloak :8080 / :8444"]
    BS --> PG[("postgres :5432<br/>host-exposed :5438")]
    LS --> PG
    US --> PG
```

- Single Docker Compose stack (`docker-compose.yml`); Keycloak +
  its own Postgres + mailhog in `docker-compose.keycloak.yml`.
- `nginx-proxy` is the only container with published web ports; it terminates
  TLS and forwards to the gateway. Services publish **no** app ports
  (only booking-service exposes `3012` for health).
- Postgres has a healthcheck; services `depends_on` it being healthy.
- Deploy = `git pull && docker compose pull && docker compose up -d`
  (see `README.md`, `EC2_DEPLOYMENT_GUIDE.md`).

### Key environment variables

| Var | Used by | Purpose |
|---|---|---|
| `GATEWAY_PORT` / `PORT` | gateway | HTTP listen port |
| `BOOKING_SERVICE_HOST` / `_TCP_PORT` | gateway | booking ClientProxy target |
| `LOOKUP_SERVICE_HOST` / `_TCP_PORT` | gateway | lookup ClientProxy target |
| `USER_SERVICE_HOST` / `_TCP_PORT` | gateway | user ClientProxy target |
| `KEYCLOAK_ISSUER` / `_AUDIENCE` / `_JWKS_URI` | gateway | JWT verification |
| `THROTTLE_TTL_MS` / `THROTTLE_LIMIT` | gateway | rate limiting |
| `TCP_PORT` | each service | microservice listen port |
| `HEALTH_PORT` | booking/lookup | health HTTP port |
| `DB_HOST/PORT/NAME/SCHEMA` | all services | Postgres connection |
| `DB_USER`/`DB_PASS` (lookup: `DB_USERNAME`/`DB_PASSWORD`) | services | DB creds |
| `RUN_SEED` | lookup | seed reference data on boot |

---

## 8. Why TCP internally (not HTTP)

- It is the **idiomatic NestJS microservice pattern** — `@nestjs/microservices`
  `Transport.TCP` + `@MessagePattern`/`ClientProxy.send()`, not raw sockets.
- **Lower per-call overhead** and a natural RPC model for chatty
  service-to-service calls; persistent socket via `ClientProxy`.
- **Security boundary:** the gateway is the only HTTP/JWT surface; services
  have no public HTTP and live only on the private Docker network.
- **Low lock-in:** handlers are pattern-based, so the transport can be swapped
  (e.g. for a service mesh) without rewriting business logic.

See `SERVICES-PLAN.md` and `authguide.md` for deeper rationale.

---

## 9. Adding a new endpoint (recipe)

1. **Service:** add a `@MessagePattern('<domain>.<entity>.<action>')` handler
   + DTO; implement in the service + TypeORM repo (own schema only).
2. **Patterns:** add the constant to the service's `*.patterns.ts` **and**
   mirror it in the gateway's patterns file.
3. **Gateway:** add an HTTP route in the domain controller that calls
   `firstValueFrom(client.send(PATTERN, payload))`; apply `@Roles()` /
   `@Public()` as needed.
4. **Cross-service data:** never JOIN across schemas — call the owning
   service's pattern or store a snapshot.
5. Add a minimal `*.service.spec.ts`.

---

_Generated from the codebase. Diagrams render on GitHub; for VS Code install
the Mermaid preview extension._
