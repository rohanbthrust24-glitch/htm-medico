# HTM Medico — Go Backend Framework & Architecture Guide

> **Scope & Status:** Read-only technical deep dive into `apps/api` (Go backend). All file paths, line numbers, package versions, and snippets come directly from the repository files inspected during this investigation. Anything not directly verified is marked `UNKNOWN`.
>
> **Note on current tree:** `internal/inventory/` (migrations `0600_stock_items.sql`, `0601_seed_stock_item_permissions.sql`, `queries/inventory/stock_items.sql`, `gen/inventorydb/`, and `cmd/api/inventory.go`) already exists in the workspace for the Stock Code catalogue slice. Section 8 still uses Stock Code as the walkthrough example for creating/extending a module, without modifying any application code.

---

## 1. Exact Go Framework, Libraries & Tools

HTM Medico uses **no third-party Go HTTP web framework** (no Gin, Echo, Fiber, or Chi). It is built on the Go standard library **`net/http`** (`http.ServeMux` with method+path pattern routing such as `"GET /v1/customers/{id}"` and `r.PathValue("id")`), wrapped by a custom permission-enforcing router in `apps/api/internal/platform/httpx/router.go`.

### Summary Answers

| # | Question | Actual Implementation |
|---|---|---|
| 1 | Go version | `go 1.27.5` (`apps/api/go.mod:3`) |
| 2 | HTTP framework | None (stdlib `net/http`) |
| 3 | Router choice | Standard `net/http.ServeMux` wrapped by custom `httpx.Router` |
| 4 | Router package & version | `github.com/genicsolutions/htm-medico/apps/api/internal/platform/httpx` (in-repo, stdlib `net/http`) |
| 5 | Middleware | Pure `func(http.Handler) http.Handler` chained via `httpx.Chain` (`apps/api/internal/platform/httpx/middleware.go:164-169`, assembled in `apps/api/internal/app/handler.go:27-47`) |
| 6 | Dependency injection | Manual constructor injection via explicit `Infra` and `Deps` structs wired in `cmd/api/modules.go`, `cmd/api/customers.go`, `cmd/api/inventory.go`, and `cmd/worker/modules.go` (no Wire/Fx/Dig) |
| 7 | ORM / DB access | None (no GORM/Ent/sqlx). Raw `database/sql` + `github.com/go-sql-driver/mysql` + sqlc-generated typed queries |
| 8 | SQL migration tool | `github.com/pressly/goose/v3/cmd/goose` (`v3.30.2`, run via `make migrate` in `Makefile:63-66`) |
| 9 | OpenAPI generator | `github.com/oapi-codegen/oapi-codegen/v2/cmd/oapi-codegen` (`v2.9.0`, configured in `apps/api/oapi-codegen.yaml` and `apps/api/oapi-codegen.partner.yaml`) |
| 10 | SQL code generator | `github.com/sqlc-dev/sqlc/cmd/sqlc` (`v1.31.1`, configured in `apps/api/sqlc.yaml`) |
| 11 | Validation libraries | None in `go.mod` (no `go-playground/validator`). Handwritten domain validation (`internal/<module>/domain/`), manual strict decoding (`json.Decoder.DisallowUnknownFields()`), and `oapi-codegen` / `kin-openapi` contract checks |
| 12 | Logging & errors | Logging: stdlib `log/slog` via `internal/platform/logx`. Errors: typed module/service errors mapped to RFC 9457 `application/problem+json` via `httpx.WriteProblem` (`internal/platform/httpx/problem.go`) |
| 13 | Testing libraries | Stdlib `testing` + `go test -race`. Integration tests use custom Docker CLI helpers in `internal/testutil/containers/` (not `testcontainers-go`). Contract tests use `github.com/getkin/kin-openapi` |

### Detailed Dependency & Tool Inventory

#### Runtime Dependencies (`apps/api/go.mod`)

| Package | Version | Purpose | Where Used | Runtime / Dev |
|---|---|---|---|---|
| `github.com/go-sql-driver/mysql` | `v1.11.0` | MySQL driver for `database/sql` (error numbers `1062` dup key, `1213` deadlock) | `internal/platform/db/`, module `store/` packages | Runtime |
| `github.com/oapi-codegen/runtime` | `v1.10.0` | Runtime helper types (`types.UUID`, `types.Email`, etc.) imported by generated models & handlers | `gen/api/api.gen.go`, `gen/partner/partner.gen.go`, `internal/*/http/` | Runtime |
| `github.com/redis/go-redis/v9` | `v9.24.1` | Redis client (sessions, lockout, reveal/lookup rate limiters, consumer dedupe) | `internal/platform/redisx/`, `internal/identity/lockout/`, `internal/customers/store/limiter.go` | Runtime |
| `github.com/twmb/franz-go` | `v1.22.4` | Kafka/Redpanda producer & consumer client | `internal/platform/queue/`, `cmd/worker/` | Runtime |
| `github.com/twmb/franz-go/pkg/kadm` | `v1.20.1` | Kafka/Redpanda admin client | `internal/platform/queue/` | Runtime |
| `github.com/aws/aws-sdk-go-v2` (+ `config`, `credentials`, `feature/ec2/imds`, `service/kms`, `service/s3`, `smithy-go`) | `v1.51.2` / `v1.34.3` / `v1.22.3` / `v1.20.17` / `v1.66.0` / `v1.119.3` / `v1.32.0` | KMS envelope encryption, S3 object storage for files/exports, AWS role credentials | `internal/identity/kmskeys/`, `internal/platform/storage/`, `internal/platform/awsrole/` | Runtime |
| `github.com/prometheus/client_golang` | `v1.25.0` | Prometheus metrics registry & HTTP exporter | `internal/platform/metrics/`, `cmd/api/`, `cmd/worker/` | Runtime |
| `github.com/prometheus/client_model` | `v0.6.3` | Prometheus metric DTO types | `internal/platform/metrics/` | Runtime |
| `go.opentelemetry.io/otel` (+ `otlptracehttp`, `sdk`, `trace`) | `v1.48.0` | Distributed tracing via OTLP/HTTP | `internal/platform/otelx/`, `cmd/api/` | Runtime |
| `golang.org/x/crypto` | `v0.62.0` | Cryptographic primitives (password hashing, etc.) | `internal/identity/crypto/` | Runtime |
| `golang.org/x/text` | `v0.45.0` | Unicode normalisation (e.g. NFKC for `name_key`) | `internal/customers/domain/normalise.go` | Runtime |
| `github.com/getkin/kin-openapi` | `v0.154.0` | Loads & validates OpenAPI specs in contract tests | `internal/contracttest/contract_test.go` | Test-only (listed in `require`) |

#### Development & Build Tools (`Makefile:25-31`, `Makefile:96-103`)

| Tool | Pinned Version | Purpose | Command |
|---|---|---|---|
| `oapi-codegen` | `v2.9.0` | Generates `gen/api/api.gen.go` & `gen/partner/partner.gen.go` | `make gen` |
| `sqlc` | `v1.31.1` | Generates `gen/<module>db/` & `internal/platform/dbgen/` | `make gen` |
| `goose` | `v3.30.2` | Applies SQL migrations in `apps/api/migrations/` | `make migrate` |
| `golangci-lint` | `v2.16.0` | Static analysis + `depguard` architectural rules (`.golangci.yml`) | `make lint` |
| `govulncheck` | `v1.11.0` | Go vulnerability scanning | `make scan` |
| `gitleaks` | `v8.30.1` | Secret scanning | `make scan` |
| `openapi-typescript` | `7.13.0` | Generates `apps/web/src/api/gen/{api,partner}.d.ts` via `pnpm dlx` | `make gen-ts` |
| `apps/api/tools/migrationlint` | in-repo | Checks migration immutability, naming, no destructive DDL, bounded queries | `make migrate-lint` |
| `apps/api/tools/migratedsn` | in-repo | Validates `HTM_MIGRATE_DSN` TLS/host rules before `goose` runs | `make migrate` |
| `contracts/tools/lintspec` | in-repo | Verifies every OpenAPI operation has `x-permission` and error responses | `make contracts-lint` |
| `contracts/tools/eventcompat` | in-repo | Verifies event schema structure and additive compatibility | `make events-lint` / `make events-check` |

> **Discrepancy noted:** `apps/api/CLAUDE.md` mentions "testcontainers for store/service", but `go.mod` has no `testcontainers-go` dependency. Instead, `apps/api/internal/testutil/containers/containers.go` manages throwaway MySQL, Redis, and Redpanda containers directly via Docker CLI labels (`htm-medico-test=1`).

---

## 2. Complete Backend Architecture

The API follows a **modular monolith** with inward-pointing dependencies inside every module:

```text
http  ->  service  ->  domain
             |
             v
           store  ->  gen/<module>db  ->  MySQL
```

`depguard` in `.golangci.yml:11-20` enforces that `internal/*/domain/**` never imports `database/sql`, `net/http`, or `github.com/redis`. Cross-module calls must go through each module's exported `module.go` interfaces, never another module's tables or `store/` package.

### Request & Event Flow Diagram

```mermaid
flowchart TD
    Client["React Web / Native Client"] --> MW["app.NewHandler Middleware Chain"]

    subgraph MW_Chain["Outer-to-Inner Middleware (internal/app/handler.go)"]
        M1["WithRequestID"] --> M2["SecurityHeaders"]
        M2 --> M3["WithRouteHolder"]
        M3 --> M4["Tracing (OTel) & Metrics (Prometheus)"]
        M4 --> M5["RequestLog (slog)"]
        M5 --> M6["Shedder (MaxInFlight)"]
        M6 --> M7["Limits (BodyLimit + RequestTimeout)"]
        M7 --> M8["CSRF Check (cookie unsafe methods)"]
        M8 --> M9["identity.Middleware (authn Principal)"]
    end

    MW --> RT["httpx.Router (net/http.ServeMux + recoverer)"]
    RT --> AUTHZ["identity.Authorizer (permission check)"]
    AUTHZ --> H["Module HTTP Handler (internal/<mod>/http/)"]
    H --> SVC["Service Layer (internal/<mod>/service/)"]
    SVC --> DOM["Domain Layer (internal/<mod>/domain/)"]
    SVC --> TX["db.DB.WithTx (deadlock retry, primary)"]
    TX --> ST["Store Layer (internal/<mod>/store/)"]
    ST --> SQLC["Generated sqlc (gen/<mod>db/)"]
    SQLC --> MYSQL[("MySQL 8 (Primary + Replica)")]
    TX --> OUTBOX["outbox.Writer (outbox_events)"]
    TX --> AUDIT["audit.Writer (audit_log hash chain)"]
    TX --> IDEM["idempotency.Service (idempotency_keys)"]

    subgraph Async["Background Worker (cmd/worker)"]
        RELAY["Outbox Relay"] --> RP[("Redpanda")]
        RP --> CONS["Queue Consumers (identitymail, customermail, notification, retention)"]
        SCHED["Scheduler Jobs (approval_expire, audit partitions/checkpoints)"]
    end

    OUTBOX -.-> RELAY
```

### Layer Responsibilities

1. **API Entry Point (`apps/api/cmd/api/main.go`)**: Loads config (`config.FromOS()`), opens MySQL (`app.OpenDB`) and Redis (`app.OpenRedis`), sets up OTel tracing and Prometheus metrics, calls `buildModules(...)` (`cmd/api/modules.go`), registers routes via `routes.Register(...)`, wraps the router in `app.NewHandler(...)`, and handles graceful shutdown with readiness drain (`gate.Drain`).
2. **Application Bootstrap (`apps/api/cmd/api/modules.go`, `customers.go`, `inventory.go`)**: Wires `identity` first (because it owns field cipher, blind indexer, list cursor codec, and idempotency service), then `files` (`app.ConnectFiles`), `customers`, and `inventory`. If DB or Redis is nil (dev smoke mode), a `denyAll` authorizer is used and module handlers are registered with `nil` services so every route answers `503`.
3. **Router Registration (`apps/api/internal/routes/`)**: Single source of truth used by both `cmd/api` and `internal/contracttest`. Every route must declare a permission (`httpx.Public` for health/login, or a permission code like `customer.read`); empty permission or duplicate pattern **panics at startup** (`httpx/router.go:56-62`).
4. **Middleware (`apps/api/internal/app/handler.go:27-47`)**: Outermost to innermost: `WithRequestID` → `SecurityHeaders` → `WithRouteHolder` → OTel tracing → Prometheus metrics → `RequestLog` → load shedder → `rt.Limits` (per-route or default timeout + body limit) → `CSRF` → `identity.Middleware` (populates `authn.Principal` in request `context.Context`).
5. **Authentication & Authorization**: `identity.Middleware` resolves the session cookie or bearer token into `authn.Principal`. `httpx.Router` calls `authz.Allow(r, permission)` before invoking the handler (returning `401 auth.unauthenticated` or `403 auth.forbidden`). Sensitive permissions are also checked for step-up MFA freshness inside the service layer (`customers/service/service.go:118-140`).
6. **HTTP Handlers (`internal/<module>/http/`)**: Decode JSON/query/path/headers, enforce strict schemas (`DisallowUnknownFields`), call the service, set headers (`ETag`, `Cache-Control: no-store`), map typed errors to RFC 9457 `problem+json`, and serialize OpenAPI-generated response structs.
7. **Service Layer (`internal/<module>/service/`)**: Owns use cases, authorization/step-up checks, transaction boundaries, idempotency replay/completion, numbering allocation, outbox event emission, and audit logging.
8. **Domain Layer (`internal/<module>/domain/`)**: Pure business rules, state machines, field validation, normalisation, and permission constants. Zero DB, HTTP, or Redis imports.
9. **Store Layer (`internal/<module>/store/`)**: Thin adapter over `gen/<module>db`. Converts between `ids.ID` / `[]byte`, `sql.Null*`, domain structs, handles PII encryption/decryption & blind indexes, and maps MySQL error codes (`1062`, `sql.ErrNoRows`, 0 rows affected) to typed store errors (`ErrNotFound`, `ErrStale`, `ErrDup*`).
10. **Generated SQL Code (`gen/<module>db/`, `internal/platform/dbgen/`)**: Type-safe Go structs and query methods generated by `sqlc` from `queries/<module>/*.sql` and `migrations/*.sql`.
11. **Event Publishing & Worker (`apps/api/cmd/worker/`)**: Separate binary sharing `internal/app` and module packages. Runs the outbox relay (reads `outbox_events` → publishes to Redpanda), scheduled jobs (`approval_expire`, audit partition & checkpoint jobs), and queue consumers (`identitymail`, `customermail`, `notification`, `retention`).

---

## 3. Complete Folder Structure (`apps/api/`)

| Directory | Handwritten / Generated | Purpose |
|---|---|---|
| `cmd/api/` | Handwritten | HTTP API binary entry point (`main.go`) and module wiring (`modules.go`, `customers.go`, `inventory.go`) |
| `cmd/worker/` | Handwritten | Background worker binary: outbox relay, scheduler jobs, Redpanda consumers, and operator commands |
| `cmd/htm-medico-bootstrap/` | Handwritten | One-time CLI to create the first administrator, perform break-glass MFA reset, or wrap new data keys |
| `internal/app/` | Handwritten | Shared HTTP middleware chain (`handler.go`), DB/Redis connectors (`connect.go`), file-service wiring (`files.go`), key loader (`keys.go`), and mail adapters (`customermail/`, `identitymail/`) |
| `internal/routes/` | Handwritten | Central route registration (`routes.go`, `identity.go`, `customers.go`, `files.go`, `inventory.go`) |
| `internal/platform/` | Handwritten (except `dbgen/`) | Shared infra: `audit`, `awsrole`, `clock`, `config`, `db`, `health`, `httpx`, `idempotency`, `ids`, `listing`, `logx`, `metrics`, `naming`, `numbering`, `optional`, `otelx`, `outbox`, `queue`, `redisx`, `retention`, `safehttp`, `scheduler`, `shed`, `storage`, `tlsx` |
| `internal/platform/dbgen/` | **Generated** (`sqlc`) | Generated SQL code from `queries/platform/*.sql` |
| `internal/identity/` | Handwritten | Authn, RBAC, sessions, MFA, crypto (`FieldCipher`, `BlindIndexer`), KMS keys, lockout, admin APIs, strict server handlers |
| `internal/customers/` | Handwritten | Customers, sites, contacts, CSV imports/exports, PII reveal/anonymisation, retention |
| `internal/files/` | Handwritten | S3 presigned uploads/downloads, ClamAV scanning, Office active-content checks |
| `internal/approval/` | Handwritten | Approval policies, requests, decisions, document locks (worker job `approval_expire`) |
| `internal/notification/` | Handwritten | Email notification templates, providers, deliveries, consumer group |
| `internal/inventory/` | Handwritten | Stock-code catalogue module (already present in workspace; mirrors `customers/` pattern) |
| `internal/contracttest/` | Handwritten | Tests real HTTP stack & route table against `contracts/openapi/api.yaml` and `pending_operations.txt` |
| `internal/testutil/` | Handwritten (test-only) | Docker container harness (`containers/`), test certs, KMS/identity/idempotency test helpers |
| `gen/api/`, `gen/partner/` | **Generated** (`oapi-codegen`) | OpenAPI models, strict server interfaces, embedded specs (`api.gen.go`, `partner.gen.go`) |
| `gen/<module>db/` | **Generated** (`sqlc`) | Per-module typed DB queries & models (`approvaldb`, `customersdb`, `filesdb`, `identitydb`, `inventorydb`, `notificationdb`, `retentiondb`, `shareddb`) |
| `migrations/` | Handwritten | Forward-only goose SQL migrations (`0001_...` through `0601_...`) |
| `queries/` | Handwritten | sqlc query files grouped by module (`approval/`, `customers/`, `files/`, `identity/`, `inventory/`, `notification/`, `platform/`, `platform_shared/`, `retention/`) |
| `tools/` | Handwritten | Repo CLI tools: `migrationlint`, `migratedsn`, `hadrill` |

---

## 4. Where Each Development Task Goes

The project does **not** use traditional MVC "controllers". The equivalent is a module HTTP `Handler` in `apps/api/internal/<module>/http/`.

| Development task | Exact location | Responsibility |
|---|---|---|
| Controller / HTTP handler | `apps/api/internal/<module>/http/handler.go` (+ `codec.go`, `convert.go`) | Adapts `http.Request` / `http.ResponseWriter` to service calls; no business logic |
| Request DTO (wire contract) | `contracts/openapi/api.yaml` → generated into `apps/api/gen/api/api.gen.go` | OpenAPI-generated JSON request structs (e.g. `api.CreateCustomerRequest`, `api.UpdateCustomerRequest`) |
| Response DTO (wire contract) | `contracts/openapi/api.yaml` → generated into `apps/api/gen/api/api.gen.go` | OpenAPI-generated JSON response structs (e.g. `api.Customer`, `api.CustomerPage`) |
| Service input / patch structs | `apps/api/internal/<module>/service/*.go` | Handwritten internal structs (e.g. `service.CreateCustomerInput`, `service.CustomerPatch`) decoupled from HTTP/JSON |
| Business logic | `apps/api/internal/<module>/service/` + `domain/` | Use cases, transactions, state machines, audit/outbox emission |
| Repository / Store | `apps/api/internal/<module>/store/` | Wraps `gen/<module>db`, maps DB rows/errors, handles PII encryption |
| SQL queries | `apps/api/queries/<module>/*.sql` | Annotated sqlc queries (`-- name: Foo :one/:many/:exec/:execrows`) |
| Database migration | `apps/api/migrations/<NNNN>_<snake_case>.sql` | Forward-only goose DDL / seed SQL |
| API contract | `contracts/openapi/api.yaml` (and `partner.yaml`) | Source of truth for endpoints, `x-permission`, request/response schemas |
| Generated API models | `apps/api/gen/api/api.gen.go` (and `gen/partner/partner.gen.go`) | Never hand-edit; regenerate with `make gen` |
| Generated SQL code | `apps/api/gen/<module>db/` & `internal/platform/dbgen/` | Never hand-edit; regenerate with `make gen` |
| Permissions | Seed migration `migrations/<NNNN>_seed_*_permissions.sql` + `internal/<module>/domain/permission.go` + `x-permission` in `api.yaml` | Keeps DB grants, router registration, service checks, and OpenAPI spec in sync |
| Validation | `internal/<module>/domain/validate.go` (rules) + `internal/<module>/http/codec.go` (shape/headers/strict JSON) | Returns typed `validation_failed` with field pointers; never echoes input values |
| Tests | Unit: `*_test.go` beside code; Integration: `*_integration_test.go` (`-tags integration`); Contract: `internal/contracttest/` | Domain/service unit tests, real Docker MySQL/Redis/Redpanda integration tests |
| Module registration | `apps/api/internal/routes/<module>.go` + `routes.go` + `apps/api/cmd/api/<module>.go` + `cmd/api/modules.go` | Wires module dependencies and declares routes |

---

## 5. Database Migration & sqlc Workflow

1. **Location:** `apps/api/migrations/`.
2. **Naming:** Four-digit prefix + lowercase `snake_case`: `^(\d{4})_[a-z0-9]+(_[a-z0-9]+)*\.sql$` (enforced by `apps/api/tools/migrationlint/lint.go:27`).
3. **Numbering ranges:** Lanes reserve ranges so parallel work avoids collisions (hence `goose -allow-missing` in `Makefile:66`):
   - `0001–0099`: platform tables (`outbox_events`, `idempotency_keys`, `audit_log`, `scheduler_job_slots`)
   - `0100–0199`: `identity`
   - `0300–0399`: shared platform modules (`numbering`, `notification`, `approval`, `retention`, `files`)
   - `0400–0499`: `customers`
   - `0600–0699`: `inventory` (stock codes)
4. **Up / Down policy:** Migrations are **forward-only** (expand/contract). Files begin with `-- irreversible: forward-only policy, see docs/standards/database-design.md` and `-- +goose Up` (see `apps/api/migrations/0400_customers.sql:1-2` and `0600_stock_items.sql:1-2`). `migrationlint` rejects empty Down sections, `DROP`, `TRUNCATE`, `RENAME`, `ENUM`, `CHAR(36)`, `FLOAT/DOUBLE` money columns, and `SELECT *`.
5. **Execution:** `make migrate` builds `apps/api/tools/migratedsn` to validate `HTM_MIGRATE_DSN` TLS/host rules, then runs `goose -dir apps/api/migrations -allow-missing up` (`Makefile:63-66`).
6. **Testing migrations:** `make migrate-lint` checks immutability, naming, destructive DDL, and bounded queries against `origin/integration` (or `MIGRATE_BASE`). Integration tests apply migrations to a fresh Docker MySQL container.
7. **How sqlc reads SQL:** `apps/api/sqlc.yaml` defines one `sql:` block per module pointing `queries: queries/<module>` and `schema: migrations` (`sqlc` reads all Up sections and ignores Down sections). Nullable `BINARY(16)` and encrypted `VARBINARY`/`BLOB` columns are explicitly overridden to `[]byte` so they never become `sql.NullString`.
8. **Updating generated code:** Run `make gen` after editing `contracts/openapi/*.yaml`, `migrations/*.sql`, or `queries/**/*.sql`. Run `make gen-ts` for TypeScript API types.
9. **Committed?** **Yes.** `make gen-check` (`Makefile:46-48`) fails CI if `apps/api/gen`, `apps/api/internal/platform/dbgen`, or `apps/web/src/api/gen` differs from git.
10. **Never edit manually:** Anything under `apps/api/gen/`, `apps/api/internal/platform/dbgen/`, or `apps/web/src/api/gen/`.

### Key Commands

```bash
# Lint migrations and sqlc queries
make migrate-lint

# Apply migrations (local dev example)
export HTM_ENV=dev
export HTM_MIGRATE_DSN='<user>:<password>@tcp(127.0.0.1:3306)/<database>?parseTime=true'
make migrate

# Regenerate Go OpenAPI models + strict server + sqlc code
make gen

# Regenerate TypeScript API types
make gen-ts

# Verify generated files match what is committed
make gen-check
```

---

## 6. End-to-End API Request & Response Flow (`GET /v1/customers`)

Tracing a real list call from the `customers` module:

```text
React Frontend
  -> apps/web/src/api/client.ts (openapi-fetch typed with gen/api.d.ts; cookie credentials + CSRF header on unsafe methods)
  -> HTTP GET /v1/customers?limit=20&status=Active
  -> app.NewHandler middleware chain (RequestID -> SecurityHeaders -> RouteHolder -> Tracing -> Metrics -> RequestLog -> Shed -> Limits -> CSRF -> identity.Middleware)
  -> httpx.Router (matches "GET /v1/customers", calls authz.Allow(r, "customer.read"))
  -> customershttp.Handler.listCustomers (apps/api/internal/customers/http/handler.go:100-119)
  -> query parser (apps/api/internal/customers/http/codec.go:118-172)
  -> customers/service.Service.ListCustomers (apps/api/internal/customers/service/customers.go:81-118)
  -> customers/store.Store.ListCustomers (apps/api/internal/customers/store/store.go:349-375)
  -> gen/customersdb.Queries.ListCustomersByNameStatus (from apps/api/queries/customers/customers.sql:114-123)
  -> MySQL (Reader replica with fallback to Primary)
  -> Store.decorateCustomers (batch masks + site counts, no N+1)
  -> Handler.send -> JSON api.CustomerPage + Cache-Control: no-store
  -> React Frontend (typed response / ApiError on RFC 9457 problem+json)
```

### Real Contract Excerpt (`contracts/openapi/api.yaml:2044-2120`, `15144-15180`)

**Request:** `GET /v1/customers?limit=20&status=Active&sort=name` (cookie session authenticated, requires `customer.read`).

**Response (`200 OK`, `Cache-Control: no-store`):**
```json
{
  "items": [
    {
      "id": "01950000-0000-7000-8000-000000000001",
      "customerNo": "CUS-00001",
      "name": "Example Healthcare Pte Ltd",
      "accountOwnerUserId": "01950000-0000-7000-8000-000000000010",
      "industry": "healthcare",
      "classification": "enterprise",
      "status": "Active",
      "archived": false,
      "billingAddress": {
        "postalCode": "123456",
        "country": "SG",
        "line1": "10 Example Road"
      },
      "phoneMasked": "+65 ****1234",
      "emailMasked": "j***@e****.sg",
      "siteCount": 3,
      "version": 1,
      "createdAt": "2026-12-01T08:00:00.000Z",
      "updatedAt": "2026-12-01T08:00:00.000Z"
    }
  ],
  "nextCursor": "..."
}
```
*(Values above are illustrative matching the exact `CustomerPage` / `Customer` schema in `contracts/openapi/api.yaml:15144-15180`.)*

### How Key Mechanics Work on This Endpoint
- **Authentication & Permissions:** `identity.Middleware` attaches `authn.Principal`. `httpx.Router` checks `customer.read` before the handler runs; `service.ListCustomers` re-checks `s.authorise(ctx, domain.PermCustomerRead)` as defense in depth.
- **Validation:** Query parameters are bounded and checked for duplicates/length (`codec.go:118-172`); `sort` and `status` are validated in `ListCustomers` (`service/customers.go:86-96`).
- **Pagination:** Keyset pagination `(sortKey, id)` using signed cursors (`listing.Codec`) and `FetchLimit = limit + 1` look-ahead row; no `OFFSET`.
- **Writes & Transactions (`POST /v1/customers`):** Decodes `api.CreateCustomerRequest` with `DisallowUnknownFields()`, reads required `Idempotency-Key` header, runs `s.once(...)` → `s.write(...)` → `numbering.RunTx` (which wraps `db.DB.WithTx` with deadlock retry), writes customer row, emits outbox event, completes idempotency key in-tx, and appends audit chain entry **last** (to minimize holding the global `audit_chain_head` lock).
- **Error Responses:** Typed `*service.Error` maps to RFC 9457 `application/problem+json` (`type`, `title`, `status`, `code`, `traceId`, optional `errors[]` or `stepUp`). Unexpected errors return `500 internal_error` without leaking internals.

---

## 7. The Two Existing Handler Styles

| Aspect | Style A: Generated Strict Server (`identity`) | Style B: Direct `httpx.Router` + Generated DTOs (`customers`, `files`, `inventory`) |
|---|---|---|
| Files | `internal/identity/http/handler.go`, `routes.go` | `internal/customers/http/handler.go`, `codec.go`, `convert.go`; `internal/files/http/handler.go`; `internal/inventory/http/handler.go` |
| Interface | Implements `api.StrictServerInterface` via `strict{api.StrictServerInterface; h *Handler}` (embeds nil interface for unimplemented ops) | Plain methods `func (h *Handler) foo(w http.ResponseWriter, r *http.Request) error` |
| Route registration | `api.NewStrictHandlerWithOptions(...)` wrapped with `withRequest` (to stash `*http.Request` in context) and `withCookieWriter`, then passed to `rt.Handle(...)` | Local helper `on(pattern, perm, fn)` inside `h.Register(rt)` calling `rt.Handle(pattern, perm, ...)` |
| Request models | Generated `api.<Op>RequestObject` decoded by `oapi-codegen` wrapper | Generated `api.<Schema>` decoded manually with `decode[T]` (`DisallowUnknownFields()`, trailing-data check, byte cap) |
| Response mapping | Generated `api.<Op>200JSONResponse{Body, Headers}` | `h.send(w, r, status, version, api.<Schema>{...})` setting `ETag` and `Cache-Control: no-store` |
| Why both exist | `identity` was built first using `oapi-codegen`'s strict server (with cookie/request context adapters) | Newer modules (`customers`, `files`, `inventory`) needed direct control over `If-Match`, `Idempotency-Key`, `ETag`, `DisallowUnknownFields`, raw body hashing, multipart/CSV streaming, and `optional.Value[T]` PATCH semantics |

**Which style should new modules follow?**
Follow **Style B** (`customers` / `inventory` style): direct `httpx.Router` handlers using **generated `api.*` DTOs**. Do not introduce a third handler pattern.

---

## 8. How to Create a New Module (Walkthrough: Stock Code)

> **Reference implementation:** `apps/api/internal/inventory/` is the cleanest, smallest example of this pattern (and `apps/api/internal/customers/` is the full-featured reference for PII, imports/exports, and cross-module hooks).

1. **Create module directories** under `apps/api/internal/<module>/`:
   - `domain/` (entities, validation, state rules, `permission.go`)
   - `service/` (use cases, `errors.go`, `service.go`, `ports.go`)
   - `store/` (`store.go` wrapping `gen/<module>db`)
   - `http/` (`handler.go`, `convert.go`, optional `codec.go`)
   - `module.go` (the **only** exported surface for other modules)
2. **Domain layer (`domain/`):** Define pure Go types, status/type enums with `Valid()`, validation returning `domain.Errors`, and permission constants. Keep it free of `database/sql`, `net/http`, and `redis`.
3. **Database migration (`apps/api/migrations/`):** Add `<NNNN>_<table>.sql` and `<NNNN>_seed_<module>_permissions.sql` in your reserved number range. Include `-- irreversible: ...` and `-- +goose Up`, explicit `CHECK` constraints, `BINARY(16)` IDs, `DECIMAL(19,4)` for money, and keyset indexes `(filter_cols..., sort_col, id)`.
4. **SQL query files (`apps/api/queries/<module>/`):** Write explicit-column queries with `LIMIT` and expanded keyset predicates (`-- name: Foo :one/:many/:exec/:execrows`). Add a `sql:` block in `apps/api/sqlc.yaml` targeting `gen/<module>db` with `[]byte` overrides for nullable binary columns.
5. **Run `make gen` and `make migrate-lint`:** Generates `apps/api/gen/<module>db/` and checks migration/query rules.
6. **API contract (`contracts/openapi/api.yaml`):** Add paths (each with `x-permission` and error responses), schemas, and `optional.Value[T]` (`x-go-type`) for nullable PATCH fields. Run `make contracts-lint` and `make gen`.
7. **Store layer (`store/`):** Wrap `<module>db.DBTX` with `WithTx`, convert `ids.ID` ↔ `[]byte`, map `1062` / `sql.ErrNoRows` / 0-row updates to `ErrDup*` / `ErrNotFound` / `ErrStale`.
8. **Service layer (`service/`):** Inject `TxRunner`, `Store`, `Reader`, `Audit`, `Outbox`, `Idem`, `Cursors`, `Clock`, `Log`. Keep transactions short, enforce optimistic `version` checks, emit outbox events & audit entries inside the tx, and never make network calls inside a tx.
9. **HTTP handlers (`http/`):** Follow Style B — `on(pattern, perm, fn)` in `Register(rt)`, strict `decode[api.*]`, `pathID`, `ifMatch`, `idem`, `h.send(...)` with `ETag`, and `h.problem(...)` for RFC 9457 responses.
10. **Module surface (`module.go`):** Export `Infra`, `Module`, `New(Infra)`, and narrow read/command interfaces for other modules (like `inventory.Items` or `customers.Customers`).
11. **Wire routes and startup:**
    - Add `apps/api/internal/routes/<module>.go` (`With<Module>`, `Register<Module>` handling `nil` handler cleanly).
    - Call `Register<Module>(rt, o.<module>)` in `apps/api/internal/routes/routes.go`.
    - Add `apps/api/cmd/api/<module>.go` and call it from `cmd/api/modules.go`.
12. **Update contract test pending list:** Remove implemented `METHOD /path` entries from `apps/api/internal/contracttest/pending_operations.txt` so `make test-contract` verifies them.
13. **Write tests:** Table-driven domain unit tests, integration tests (`*_integration_test.go`, `//go:build integration`) using `internal/testutil/containers`, and contract tests (`make test-contract`).
14. **Frontend integration:** Run `make gen-ts` to update `apps/web/src/api/gen/api.d.ts`, then call endpoints via the typed `openapi-fetch` client in `apps/web/src/api/client.ts`.

---

## 9. Transactions, Security & Error Patterns

| Pattern | Implementation | What a New CRUD Module Must Do |
|---|---|---|
| **Transaction management** | `db.DB.WithTx` / `WithTxOpts` (`internal/platform/db/tx.go:47-55`) | Keep transactions strictly in `service/`. Never perform HTTP/S3/Redpanda calls inside a tx. |
| **Deadlock retries** | Automatic retry only on MySQL error `1213` (up to 4 attempts, jittered exponential backoff 20ms–400ms; `db/tx.go:17-25`, `84-98`) | Ensure the `WithTx` closure is safe to re-run (no external side effects, no mutating caller state). |
| **Optimistic locking** | `version INT NOT NULL DEFAULT 1` column + `WHERE id = ? AND version = ?` (`queries/customers/customers.sql:68-74`) | Return `store.ErrStale` → `409 Conflict` when `RowsAffected() == 0`. |
| **ETag & If-Match** | `ETag: "<version>"` on responses; strict regex `^"([1-9][0-9]*)"$` on `If-Match` (`customers/http/codec.go:80-97`) | Require `If-Match` on `PATCH` updates; reject wildcards/weak tags with `400 validation_failed`. |
| **Idempotency keys** | `internal/platform/idempotency/idempotency.go` (`Begin` autocommit → `CompleteTx` inside business tx → `Release` on error) | Require `Idempotency-Key` (8–128 chars) on retryable `POST` creates; pass body hash; re-authorize before replaying. |
| **Audit logging** | `internal/platform/audit/audit.go` (append-only SHA-256 hash chain; requires `*sql.Tx`) | Call `Audit.Append` **last** inside the transaction (global `audit_chain_head` lock); store ids/codes/masked values only (no PDPA plaintext). |
| **Transactional outbox** | `internal/platform/outbox/writer.go` (`outbox_events` table; relayed by `cmd/worker`) | Call `Outbox.Add` inside the business transaction; emit ids/status only (no PII). |
| **Permission enforcement** | `httpx.Router` enforces declared permission on every route (`httpx/router.go:71-84`); service re-checks `s.authorise` + step-up MFA where sensitive | Seed permissions in a migration, declare constants in `domain/permission.go`, match `x-permission` in `api.yaml`. |
| **CSRF protection** | `httpx.CSRF` (`internal/platform/httpx/middleware.go:76-100`): checks Origin/Referer/Sec-Fetch-Site + custom header (`X-HTM-Medico-CSRF`) on unsafe cookie requests | Automatic for all routes registered behind `app.NewHandler`. |
| **Standard errors** | RFC 9457 `application/problem+json` via `httpx.WriteProblem` / `WriteProblemErrors` / `WriteStepUpProblem` (`internal/platform/httpx/problem.go`) | Map `*service.Error` to problem JSON; never echo submitted values or raw MySQL error strings. |
| **Personal data encryption** | `identity/crypto` (`FieldCipher` + `BlindIndexer` with per-table/column/row AAD; wrapped in `customers/store/pii.go`) | If storing PII, store `*_enc` ciphertext, `*_bidx` blind index, and `*_masked` display value; audit every reveal. |

---

## 10. Notable Exceptions & Unknowns

- **Hand-written SQL exceptions:** `internal/platform/outbox/writer.go:5-6` and `internal/platform/audit/audit.go:18-21` contain deliberate hand-written SQL (documented in their package comments) rather than sqlc output.
- **Test container doc mismatch:** `apps/api/CLAUDE.md` says "testcontainers", while `internal/testutil/containers/` invokes the `docker` CLI directly with no `testcontainers-go` dependency.
- **Cross-module enforcement:** `apps/api/CLAUDE.md:13` notes that no `depguard` rule currently blocks importing another module's internal packages; it relies on code review.
- **Picture uploads for `stock_items`:** `apps/api/cmd/api/inventory.go:12-13` notes that `stock_item_picture` is not yet registered with the file service (`Files` port passed as `nil`).
- **Legal-hold source for retention:** `apps/api/cmd/worker/modules.go:196-205` keeps retention in report-only mode until a legal-hold source exists.
