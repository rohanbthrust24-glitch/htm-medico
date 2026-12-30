# Stock Code: the Go code, file by file

Written for someone who knows Laravel and is learning Go. Every name below exists in the repository (branch
`feat/P5-02c-stock-codes`, 28/12/2026). Paths are relative to `apps/api/`.

## 1. Which HTTP framework? None: standard `net/http`

Verified, not guessed:
- `go.mod` has **no** Gin, Echo, Fiber, Chi or gorilla/mux (`grep` finds none).
- `internal/platform/httpx/router.go` line 22: the router holds `mux *http.ServeMux`, Go's built-in router. Since Go 1.22
  `ServeMux` understands method + path patterns such as `"POST /v1/stock-items"` and path values such as `{id}`
  (read with `r.PathValue("id")`).
- `httpx.Router` is the project's thin wrapper around it. Its `Handle(pattern, permission, handler)` refuses to start the
  program when a route has no permission (`panic("route ... has no permission declared")`) and checks the permission on
  every request before your handler runs.
- Middleware are plain functions `func(http.Handler) http.Handler` chained in `internal/app/handler.go` (`NewHandler`).

Why this fits: no framework magic to learn or upgrade, every module registers routes the same way, and the "every route
declares a permission" rule of CLAUDE.md is enforced by the router itself. The modular monolith keeps each module's
routes in its own `http` package; `internal/routes` only lists the modules.

Laravel comparison: `routes/api.php` + `->middleware('can:...')` is `rt.Handle("GET /v1/x", "perm", h)`;
a controller method is a handler function; a FormRequest is the strict JSON decode plus the domain validators;
Eloquent is replaced by hand-written SQL in `queries/` that **sqlc** turns into typed Go functions.

## 2. The layers and who may call whom

```
http (handler.go, imports.go, convert.go)   adapts HTTP <-> Go types (generated from the OpenAPI contract)
  -> service (service.go, items.go, imports.go, errors.go)   permissions, business rules, transactions, audit, events
       -> domain (item.go, csvimport.go)   pure rules: no database, no HTTP (unit-testable)
       -> store (store.go, imports.go)     database access through the sqlc code
            -> gen/inventorydb (generated)  one Go function per SQL query
module.go   the only thing other modules may use (interface Items)
```
Arrows point inward only (`apps/api/CLAUDE.md`). Other modules never read `stock_items`; they call `inventory.Items`.

## 3. The request lifecycle of `POST /v1/stock-items` (create a code)

```mermaid
flowchart TD
  A[React: StockCodeFormDialog -> stockItemsApi.create<br/>POST /v1/stock-items + Idempotency-Key] --> B[internal/app/handler.go NewHandler<br/>request id, security headers, body limit, CSRF]
  B --> C[identity authn.Authenticator.Middleware<br/>session cookie -> Principal in ctx]
  C --> D[httpx.Router.handle<br/>Authorizer.Allow stock_item.create? 401 / 403]
  D --> E[inventoryhttp.Handler.create<br/>decode strict JSON, read Idempotency-Key]
  E --> F[service.CreateItem<br/>authorise, domain checks, checkPicture]
  F --> G[service.once<br/>idempotency Begin: replay or new]
  G --> H[service.write: one MySQL transaction]
  H --> H1[store.InsertItem -> inventorydb.InsertStockItem]
  H1 --> H2[outbox.Writer.Add inventory.item.changed]
  H2 --> H3[idempotency CompleteTx]
  H3 --> H4[audit.Writer.Append stock_item.created]
  H4 --> I[commit; store.ItemByID reads the row back]
  I --> J[convert.itemOut: unitCost only with stock.read_cost]
  J --> K[send: 201 JSON, ETag, Cache-Control no-store]
  K --> L[React: notice 'Stock code X added.', list and counts refetched]
```

Step by step, with the real names:
1. **React** `apps/web/src/features/inventory/StockCodeFormDialog.tsx` builds the body with `createBody()` and calls
   `stockItemsApi.create(body, keyFor(body))` (`inventory-api.ts`), which uses the generated client `api.POST`.
2. **Middleware chain** `internal/app/handler.go` `NewHandler`: `WithRequestID`, `SecurityHeaders`, the body limit,
   `CSRF` (checks Origin and the `X-HTM-Medico-CSRF` header), then `d.Auth` = `authn.Authenticator.Middleware`
   (`internal/identity/authn/authn.go`), which turns the session cookie into an `authn.Principal` in the context.
3. **Router** `httpx.Router.handle` (`router.go` lines 72 to 89): `rt.authz.Allow(r, "stock_item.create")`; no session =
   401 `auth.unauthenticated`, no permission = 403 `auth.forbidden`. The handler never runs then.
4. **Handler** `internal/inventory/http/handler.go` `create`: `decode[api.CreateStockItemRequest]` refuses unknown
   fields, wrong content type, bodies over 8 KB; `idem(r, raw)` checks the `Idempotency-Key` (8 to 128 characters).
   It maps the generated request type to `domain.Fields` and calls the service.
5. **Service** `internal/inventory/service/items.go` `CreateItem`:
   - `s.authorise(ctx, domain.PermItemCreate)` checks again (defence in depth; the service is also called without HTTP).
   - `errs.Code(...)`, `f.Check(...)`, `money(...)` apply I2, I4 and the field limits (`domain/item.go`).
   - `s.once(...)` (`service.go`): the idempotency service either replays the first answer for the same key and body, or
     lets this request run.
   - `s.write(...)` (`service.go`) runs **one transaction** through `db.DB.WithTx` (retries a MySQL deadlock):
     your function inserts the row; then the collected outbox events are written (`outbox.Writer.Add`), the
     idempotency key is completed (`Idem.CompleteTx`) and the audit entries are appended **last**
     (`audit.Writer.Append`), because the audit chain head is one global row lock (shortest possible hold).
6. **Store** `internal/inventory/store/store.go` `InsertItem` calls the generated `q.InsertStockItem`. A duplicate
   `code_key` (MySQL error 1062 on `uq_items_code`) becomes `store.ErrDupCode`, then `service.ErrDuplicateCode` = 409
   `stock_item.duplicate_code`. This unique index is what makes I1 safe under concurrency (8 parallel creates: one 201).
7. **Response** `convert.go` `itemOut(it, service.SeesCost(ctx))` leaves `unitCost` out for users without
   `stock.read_cost` (DEC-10). `send` writes JSON with `ETag: "<version>"` and `Cache-Control: no-store`.
8. **Errors** become problem+json in `handler.go` `problem`: stable `code`, field errors with codes only, never values.

## 4. File by file

### Database
Since 30/12/2026 (team rule in `.claude/rules/sql-migrations.md`, from integration b12f3fd) the module's migrations live in
`apps/api/internal/inventory/migrations/` (moved unchanged); `make migrate` collects `apps/api/migrations` and every
`internal/*/migrations` into one folder for goose, ordered by number. sqlc reads `[migrations, internal/inventory/migrations]`.
**`internal/inventory/migrations/0600_stock_items.sql`** (new). Creates `stock_items`. Why: the catalogue table (spec 4). Owns: columns,
`uq_items_code (code_key)` for I1, list indexes `(status, code_key, id)` and `(status, item_type, code_key, id)` for
keyset paging, CHECK constraints (tracking follows type = I4, cabinet type only on cabinets, expiry only on lot items,
money >= 0, deactivation fields consistent with status). Run by goose (`make migrate`); forward-only.

**`internal/inventory/migrations/0601_seed_stock_item_permissions.sql`** (new). Inserts the permissions `stock_item.read/create/update/
deactivate/import` and `stock.read_cost` with fixed ids, and the role grants of DEC-10 (administrator all; office staff
read; auditor and manager read and cost). `stock_item.import` is marked sensitive (step-up), like `customer.import`.
Without this file the Settings row stays hidden, because `/v1/me` would not list `stock_item.read`.

**`internal/inventory/migrations/0602_inventory_imports.sql`** (new). `inventory_imports` (one job), `inventory_import_errors` (report lines:
row, column, code; never a value), `inventory_import_rows` (the checked new codes waiting for the commit).
`live_key` + its unique index make "the same file of the same user within 24 h is the same job" race-free.

### SQL and generated code
**`queries/inventory/stock_items.sql`**, **`queries/inventory/imports.sql`** (new). Every query, with a `-- name: X :one|
:many|:exec|:execrows` comment. Guarded updates: `UpdateStockItem ... WHERE id = ? AND version = ? AND (item_type = ?
OR used_at IS NULL)` (optimistic locking + I5); `SetImportStatus ... WHERE id = ? AND status = ?` (state machine).
**`sqlc.yaml`** (modified): the `inventory` block tells sqlc to read these queries and the migrations and write Go to
`gen/inventorydb`. **`gen/inventorydb/*.go`** (generated by `make gen`, never edited): `db.go` (the `DBTX` interface:
anything with `ExecContext/QueryContext`, so a `*sql.DB` or a `*sql.Tx`), `models.go` (row structs such as
`StockItem`, `InventoryImport`), `stock_items.sql.go` and `imports.sql.go` (one method per query, e.g.
`(*Queries).InsertStockItem(ctx, InsertStockItemParams)`). Laravel analogy: a query builder you write once as SQL;
sqlc checks it against the schema at generation time.

### Domain (pure rules)
**`internal/inventory/domain/item.go`** (new). Permission names (`PermItemCreate` ...), `PicturePurpose`, field codes
(`CodeRequired`, `CodeTooLong` ...), `ItemType` and `TrackingOf` (I4), `Status`, `CodeKey` (lowercase, I1),
`LooksLikeNRIC`, validators on `Errors` (`Code`, `Text`, `Reason`, `Money`, `Expiry`) and `Fields.Check`, which trims
texts, sets defaults (unit "Unit", expiry 60 for lot items) and refuses cabinet type / expiry where they do not belong.
Called by the service and by the CSV parser. Example: `TrackingOf(TypeConsumable) == TrackLot`.
**`internal/inventory/domain/csvimport.go`** (new). `ParseItemImport(data)`: UTF-8 check, BOM removed, header equal to
`ImportColumns` (SAP names `Item No.`, `Item Description` accepted), at most 5000 rows and 5 MB, each row checked with
the same rules as the form (`checkRow` uses `Errors.Code` and `Fields.Check`). Returns `[]ImportRow` with column-named
errors. Duplicates and existing codes need the database, so the service decides those.
**`domain/item_test.go`, `domain/csvimport_test.go`**: table-driven unit tests (no database).

### Store (database access)
**`internal/inventory/store/store.go`** (new). Turns sqlc rows into module types (`Item`, `Summary`), ids
`[]byte <-> ids.ID`, MySQL errors into `ErrNotFound`, `ErrStale` (0 rows changed by a guarded update), `ErrDupCode`.
Methods: `ItemByID`, `ItemByCode`, `ItemsByIDs`, `InsertItem`, `UpdateItem`, `Deactivate`, `Reactivate`, `MarkUsed`,
`ListItems` (keyset `After{Key, ID}`), `Summary`, `ExistingCodes`. `WithTx(tx)` returns the same store bound to a
transaction. **`store/imports.go`** (new): `Import`, `RowError`, `ImportItem`, `InsertImport` (job + report + rows),
`ImportByID`, `LiveImport`, `ImportReport`, `ImportItems`, `DeleteImportItems`, `SetImportStatus` (guarded),
`StaleCommits`, `ExpiredImports`, `AddImportReport`.

### Service (use cases)
**`internal/inventory/service/service.go`** (new, extended today). `Deps` (what the service needs: `Tx`, `Store`,
`Reader`, `Audit`, `Outbox`, `Idem`, `Cursors`, `Files`, `Session`, `Clock`, `Log`) and `New`. `authorise` (staff +
permission), `authoriseStepUp` (also a fresh MFA, for the `x-step-up` import routes), `SeesCost`. `unit` collects the
audit entries (`audit`, `auditOn`) and events (`changed`) of one transaction; `write` runs it; `once` wraps idempotency;
`Wait` lets shutdown wait for import commits running in the background. `onceStatus` is `once` that also returns the
first answer's status, so a replay of the import upload gives back the same 201 or 200. Ports: `TxRunner`, `Files`
(pictures), `Users` (`StaffCan`, implemented by identity's service and passed in by `cmd/api` and `cmd/worker`).
**`service/items.go`** (new): `CreateItem`, `GetItem`, `UpdateItem` (version check, patch, I5 type lock, no write when
nothing changed), `SetActive` (deactivate with reason / reactivate, I7), `ListItems` (keyset through
`listing.Spec`), `Summary`, `MarkUsed` (called by other modules through `module.go`).
**`service/imports.go`** (new today): `ImportTemplate`, `CreateImport` (step-up; parse; same file = same job; sort rows
into errors / existing (skipped, `already_exists`) / duplicates in the file (`duplicate_in_file`) / new; store the job;
audit `stock_item_import.checked`), `GetImport`, `ImportErrors` (CSV `rowNo,column,code,message`, formula characters
neutralised), `CommitImport` (only the creator, only `dry_run_ok`, guarded move to `committing`, then a goroutine),
`runCommit` (all new codes, their audit entries and events and the end state in **one** transaction; if a code was
created by someone else since the check, the transaction rolls back and `failCommit` ends the job as `commit_failed`
with `already_exists` lines), `RecoverImports` (worker job: takes each stale commit with the guarded `ClaimStaleCommit`, attempts + 1; if the creator
may no longer import (`Users.StaffCan`) or the job had 5 runs, `giveUp` ends it as `commit_failed` with an audit row;
otherwise `runCommit` again) and `ExpireImports` (closes jobs past 24 hours with `expire`: rows deleted and status changed
in one transaction; the upload uses the same `expire` for a job past 24 hours that the sweep has not reached).
**`service/errors.go`** (new): `Error{Status, Code, Title, Fields}` and every refusal (`ErrForbidden`,
`ErrDuplicateCode`, `ErrInUse`, `ErrStepUpRequired`, `ErrImportFile` ...). The handler turns them into problem+json.

### HTTP
**`internal/inventory/http/handler.go`** (new): `Register` lists the 12 routes with their permissions; `decode`,
`pathID`, `ifMatch`, `idem`, `param`; handlers `list`, `summary`, `create`, `get`, `update`, `setActive`; `problem` and
`send`. **`http/imports.go`** (new today): multipart reading (one part `file`, CSV types, 5 MB), `createImport` (201 new
job, 200 same file), `getImport`, `importErrors` and `importTemplate` (CSV downloads), `commitImport` (202), `importOut`.
**`http/convert.go`** (new): generated API types out of module types (`itemOut`, `detailOut`, `staff`).
The request and response structs (`api.CreateStockItemRequest`, `api.StockItem`, `api.InventoryImport`) are
**generated** from `contracts/openapi/api.yaml` into `gen/api` (oapi-codegen): the contract is the source of truth.

### Module surface and wiring
**`internal/inventory/module.go`** (new): `Infra`, `New` (builds store, service, handler), `ItemRef` and the `Items`
interface (`ItemsByID`, `ItemByCode`, `MarkItemUsed`) for other modules. **`internal/inventory/pictures.go`** (new
today): `PicturePurpose()`, the `stock_item_picture` file purpose (JPEG, PNG; upload with create/update; read with
`stock_item.read`). **`internal/app/files.go`** (modified): registers the purposes for API and worker alike
(`purposes()`), and `Files.ForInventory()` adapts the file service to inventory's `Files` port (a picture must be a
released `stock_item_picture` of the same user). **`internal/routes/inventory.go`** (new, `WithInventory`,
`RegisterInventory`), **`routes/routes.go`** and **`routes/identity.go`** (modified: one line each). **`cmd/api/
inventory.go`** (new: `addInventory`, registers the routes and the shutdown wait), **`cmd/api/modules.go`** (modified:
calls it), **`cmd/worker/inventory.go`** (new: jobs `inventory_import_recover` every minute, `inventory_import_expire`
every 15 minutes), **`cmd/worker/modules.go`** (modified: calls it).
**`internal/contracttest/pending_operations.txt`** (modified): the 12 served operations removed; the contract test
fails if a route and the contract disagree.

### Tests
**`internal/inventory/flow_integration_test.go`** (build tag `integration`): a real MySQL and Redis in containers
(`identitytest.New`), real sign-in with TOTP, then HTTP requests through the real middleware chain: full lifecycle,
access per role (401, 403, cost hidden), 8 concurrent creates. Helpers `newEnv`, `raw`, `raw2`, `do`, `login`, `role`,
`count`. **`import_integration_test.go`** (new today): template, a file with errors (report without values, same file =
same job, commit refused), a clean file (skips the existing code, other user's commit refused, commit, 3 events, audit),
a code created after the check (all-or-none), whole-file refusals (header, 5001 rows), access for office staff,
manager, technician and no session. `TestIntegrationStockCodeImportKeys` and `...CreateKeys` (replay, same key with another
body, four requests with one key at once), `...ImportStepUp` (401 `auth.step_up_required` once the MFA proof is older
than 10 minutes), `...ImportJobs` (recovery: resumed, too many runs, creator deactivated, still running; expiry).

## 5. Events and audit, concretely
- Event `inventory.item.changed` v1, payload `{stock_item_id, actor_id}`, written to `outbox_events` in the same
  transaction; the worker's outbox relay publishes it to Redpanda later. No personal data.
- Audit `audit_log` rows: `stock_item.created/updated/deactivated/reactivated` (before/after values), and for imports
  `stock_item_import.checked/commit_started/committed/commit_failed` (counts only).
