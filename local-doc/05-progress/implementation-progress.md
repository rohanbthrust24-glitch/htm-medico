# Implementation progress (central)

| Date | Module | What | State |
| --- | --- | --- | --- |
| 28/12/2026 | docs | `local-doc` reorganised into folders | done |
| 28/12/2026 | Stock Code | decision report `../02-planning/module-priority-and-sequence.md` | done |
| 28/12/2026 | Stock Code | backend: migration, seed, queries, domain, store, service, HTTP, module interface, wiring | done, tested, not committed |
| 28/12/2026 | git | `origin/integration` 389e03d merged into `feat/P5-02c-stock-codes` (stash, fast-forward, pop, 4 conflicts kept both sides) | done |
| 28/12/2026 | Stock Code | Settings > Stock codes on the shared DataGrid and form kit, aligned with spec 10.3/10.4 and the reference | done, tested in a real browser, not committed |
| 28/12/2026 | Stock Code | SAP CSV import: backend, worker jobs, import page with step-up | done, tested in a real browser, not committed |
| 28/12/2026 | Stock Code | picture purpose and port (backend) | done; upload UI blocked (picture metadata decision) |
| 28/12/2026 | Stock Code | Go code explanation `../03-modules/stock-code/go-code-explanation.md` | done |
| next | AED Register | migrations and core backend | TODO (gates in `../04-decisions-and-blockers/unresolved-blockers.md`) |

Stock Code is functionally done for CRUD and import; not merge-ready until the blockers (owner action 98/94, second
developer's OK on the migrations PR) are cleared and the picture decision is made. Checks: `../03-modules/stock-code/verification.md`.

## Why Stock Code is not visible in your local app, and how to see it
Root cause (checked 28/12/2026): the API on 127.0.0.1:8080 (`go run ./cmd/api`, started before the inventory code
existed) is an old build: `GET /v1/stock-items` answers 404 `route.not_found`. The dev database has not had migrations
0600-0602, so `/v1/me` carries no `stock_item.read`, and the Settings row and the page are hidden by design. The
frontend wiring (route, Settings row, permission) is correct: it shows in the isolated e2e stack.

Commands, in order (repository root unless said):
1. Backend, **modifies the dev database** (and freezes migrations 0600-0602 there; later fixes then need new
   migration files): `HTM_ENV=dev HTM_MIGRATE_DSN='<your dev migrate DSN>' make migrate`.
2. Backend, restart needed: stop the running `go run ./cmd/api` (Ctrl+C in its terminal) and start it again the way you
   started it (`cd apps/api && go run ./cmd/api`, with your usual environment). Restart `go run ./cmd/worker` too (import
   recovery and expiry jobs).
3. Frontend: Vite (5173) needs no restart; reload the browser tab.
4. Sign out and sign in again, so `/v1/me` carries the new permissions (administrator: all stock-code permissions).
5. Open Administration > Settings > Stock codes (`/settings/stock-codes`).
Safe alternative without touching the dev database: `cd apps/web && ./node_modules/.bin/playwright test -c
playwright.real.config.ts stock-codes` (own containers, all migrations, removed afterwards).

## Git state (28/12/2026, 17:45)
- `dev-rohan` fast-forwarded to 389e03d, then commit **b208a76** "feat(inventory): P5-02c stock-code catalogue, SAP CSV
  import and Settings screen" (62 files, AI review PASS, stamped tree 2795ea5). Not pushed (your decision).
- Merge of `origin/integration` **b12f3fd** tried: 2 conflicts (routes/identity.go, routes/routes.go) resolved keeping
  both sides; lint, tests, integration (inventory, technicians), web 766/766 green. Review FAIL: integration's new rule
  puts new migrations in `internal/<module>/migrations`; the safety hook blocks moving committed migrations. Merge
  **aborted** on your decision; dev-rohan is back at b208a76.
- To finish: the three files must move unchanged to `apps/api/internal/inventory/migrations/` (by a person, the hook
  refuses it to the agent) and sqlc.yaml inventory `schema: [migrations, internal/inventory/migrations]`; then redo the
  merge, review, commit; push and a pull request to `integration` with a second developer's OK.
- Not committed on purpose: `.gitignore` (local-doc ignore), `PROJECT_CONTEXT.md`. Stash `stash@{0}` kept.

## Git state (30/12/2026)
- `dev-rohan`: b208a76 (Stock Code) -> **0a5463d** merge of `origin/integration` f27f4e1 (technicians module, zones,
  migrations per module, owner rules 29/12) -> **eb5a9ac** test fix in technicians. Pushed: `origin/dev-rohan` = eb5a9ac.
- Conflicts (3, both sides kept): routes/identity.go, routes/routes.go, web/src/app/router.tsx.
- Migrations 0600-0602 moved unchanged to `apps/api/internal/inventory/migrations/` (git mv by Rohan; SHA-256 equal;
  migrate-lint ok; dev DB still shows them applied). sqlc inventory schema updated; README (next number 0603).
- StockCodesPage: ExactSearchField is now the DataGrid `search` (owner rule 29/12: every grid has a search).
- Backup branch `backup/stock-code-b208a76`; stash `stash@{0}` kept; `.gitignore` and `PROJECT_CONTEXT.md` local only.
- Not done (approval needed): PR dev-rohan -> integration (CodeCommit console; second developer, 2 approvals by
  human-approval.sh for module migrations and infra; owner action 94/98). Then integration -> dev only by the `promote`
  skill and a PR with owner approval (git-workflow.md: no direct push to dev).
