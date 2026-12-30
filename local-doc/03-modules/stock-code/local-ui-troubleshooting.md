# Stock Code: seeing it in the local app (checked on 28/12/2026)

## Root cause (verified on the running machine, not assumed)
Three things together hid the screen. The frontend code and routes were correct.
1. **Database not migrated.** `htm_medico_dev` (MySQL container `htm-medico-dev-mysql`, 127.0.0.1:13306) had
   migrations 0600, 0601, 0602 (and 0700-0702 from integration) **Pending** (`goose status`). Without 0601 no
   `stock_item.*` permission exists, so `/v1/me` has no `stock_item.read`; the Settings row "Stock codes" and the page
   `/settings/stock-codes` are shown only with that permission (by design: `RequirePermission`).
2. **Old API build.** The API on 127.0.0.1:8080 was a `go run ./cmd/api` started at 12:02, before the inventory code:
   `GET /v1/stock-items` answered **404 `route.not_found`** (also the technicians routes from integration).
3. **A second web app on port 5174.** `http://localhost:5174` is another checkout,
   `/var/www/html/projects/AED/check/HTM-Medico`, on branch `main` (commit 231e02e). It has no inventory feature at all.
   Port 8095 (`htm-medico-web-1` container) is also a different app. **Only `http://localhost:5173` is this branch.**

## What was done (28/12/2026, 17:10)
- `make migrate` on `htm_medico_dev` (the database named in `~/.htm-medico-dev.sh` and used by the running API; checked
  by host and database name, no secret printed): 0600, 0601, 0602, 0700, 0701, 0702 applied, version 702.
  Consequence: these migrations are now applied in your dev database; a later change needs a new migration file.
- Checked: role `administrator` holds stock_item.read/create/update/deactivate/import and stock.read_cost; 1 active
  administrator exists.
- Old API stopped; API and worker started again from this branch with `~/.htm-medico-dev.sh`.
  Now `GET /v1/stock-items` answers **401** (route present, sign-in needed) instead of 404.
- No code was changed for this; no file in the repository changed.

## Start everything yourself (each in its own terminal)
All from the repository root `/var/www/html/projects/AED/HTM-Medico`. Settings come from your private file
`~/.htm-medico-dev.sh` (16 `export` lines with your local keys; never share or commit it).

| Step | Where | Command | What it does | Touches |
| --- | --- | --- | --- | --- |
| 1 | repo root | `source ~/.htm-medico-dev.sh && make migrate` | applies new database migrations (only after a pull with new ones) | backend, **dev database** |
| 2 | repo root | `cd apps/api && source ~/.htm-medico-dev.sh && go run ./cmd/api` | compiles the current Go code and runs the API on 127.0.0.1:8080 | backend |
| 3 | repo root | `cd apps/api && source ~/.htm-medico-dev.sh && go run ./cmd/worker` | background jobs (import recovery and expiry, outbox) on 127.0.0.1:8081 | backend |
| 4 | repo root | `cd apps/web && npx --yes pnpm@12.30.1 dev` | the web app on http://localhost:5173, proxies `/v1` to 8080 | frontend |

`go run` compiles at start: **after any Go change or pull, stop it (Ctrl+C) and run it again**, otherwise the old code
keeps running. Vite (step 4) reloads frontend changes by itself; a browser reload is enough.

Environment variables (names only; values are in `~/.htm-medico-dev.sh`): `HTM_ENV`, `HTM_DB_DSN`, `HTM_MIGRATE_DSN`,
`HTM_DB_PARTITION_DSN`, `HTM_REDIS_ADDR`, `HTM_HTTP_ADDR`, `HTM_HTTP_ALLOWED_ORIGINS`, `HTM_SESSION_COOKIE_DEV_INSECURE`,
`HTM_REDPANDA_BROKERS`, `HTM_REDPANDA_TLS`, `HTM_WORKER_RELAY_ENABLED`, `HTM_WORKER_SCHEDULER_ENABLED`,
`HTM_IDENTITY_MASTER_KEY`, `HTM_IDENTITY_WRAPPED_DATA_KEYS`, `HTM_IDENTITY_BLIND_INDEX_KEYS`, `HTM_IDENTITY_PEPPER`.

## Open it
1. Browser: **`http://localhost:5173`** (exactly `localhost`, not `127.0.0.1`: the API accepts only the origin in
   `HTM_HTTP_ALLOWED_ORIGINS`, and sign-in fails otherwise). Not 5174, not 8095.
2. **Sign out and sign in again** as your administrator (the one you created with `cmd/htm-medico-bootstrap`), so the
   session carries the new permissions. Role needed: `administrator` (office staff, manager, auditor: read only).
3. Sidebar **Settings** > row **Stock codes** > page `http://localhost:5173/settings/stock-codes`.
   "Upload stock codes" opens `/settings/stock-codes/import` (asks for your authenticator code: step-up).

## Is the right backend running?
- `curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/v1/stock-items` must print **401**. 404 = old build:
  restart step 2.
- In the browser DevTools > Network, `GET /v1/me` must list `stock_item.read` in `permissions`. Missing = migration
  0601 not applied (step 1) or you did not sign in again.
- `ss -ltnp | grep -E ':(5173|5174|8080)'` shows which program owns each port (`readlink /proc/<pid>/cwd` shows its folder).

## If it happens again
1. Page or row missing: check `/v1/me` permissions (above); then `source ~/.htm-medico-dev.sh && GOOSE_DRIVER=mysql
   GOOSE_DBSTRING="$HTM_MIGRATE_DSN" ~/go/bin/goose -dir apps/api/migrations
   -allow-missing status` (read only) for `Pending` lines; `make migrate` if any.
2. Page shows "could not load": the API is old (404) or down: restart step 2.
3. Nothing changed after a code change: restart `go run` (step 2/3); hard-reload the browser.
4. Wrong app: check the port and folder (above).
5. Worker log "could not verify that topics exist ... 9092": Redpanda is not running in your local stack (`make up`
   starts it). It does not affect the Stock Code screen; events wait in the outbox until a broker runs.
