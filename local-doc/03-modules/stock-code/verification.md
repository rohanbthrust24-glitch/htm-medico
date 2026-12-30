# Stock Code: verification (28/12/2026, real output, after the integration merge of 389e03d)

| Check | Command | Result |
| --- | --- | --- |
| Code generation | `make gen gen-ts` | tracked generated code unchanged; `gen/inventorydb` new (untracked until committed) |
| `make verify` | `make verify` | stops at `gen-check`: "untracked generated files" = `gen/inventorydb`, expected before the commit. The other gates run one by one below |
| Lint (contracts, events, migrations, vet, golangci-lint) | `PATH=$HOME/go/bin:$PATH make lint` | exit 0; golangci-lint `0 issues` (after listing `gen/inventorydb` in `.golangci.yml` and `infra/buildspec/generated-paths.txt`) |
| Gate lists consistent | `bash infra/buildspec/tests/gates_test.sh` | 201 checks, 0 failed |
| API tests | `make test` and `make verify-fast` (vet + race, whole API) | exit 0 (the earlier `TestPingNeedsAWriter` flake did not come back) |
| Integration, MySQL + Redis containers | `go test -tags integration -race -count=1 -run StockCode ./internal/inventory/` | 8 tests PASS: Flow, Access, ConcurrentCreate, Import, ImportKeys, CreateKeys, ImportStepUp, ImportJobs |
| Contract test | `go test ./internal/contracttest` | ok |
| Web | `make web-verify` (eslint, prettier, tsc, vitest) | exit 0; 62 files, 766 tests |
| Browser, real API, worker, MySQL, Redis (own containers) | `cd apps/web && ./node_modules/.bin/playwright test -c playwright.real.config.ts stock-codes` | 3 passed: first administrator; admin journey (Settings link, add, duplicate refused, edit, deactivate, reactivate, exact search, CSV import with SAP headers and step-up, commit); office staff (no add, import, cost; API POST 403) and technician (no access) |
| Screenshot vs reference | `test-results/screens/stock-codes-list.png`, `stock-code-add-dialog.png`, `stock-code-import.png` against the reference Settings card and Add stock code modal | same shell, tokens, columns of 10.4, button names, SGD format; deviations listed in `implementation-notes.md` |
| Security scans | `make scan` | gitleaks: 5 findings, all in `client-docs/phase-1/aed-database-145 1.html` of commit 231e02e7 (history, not this work); govulncheck run separately: "No vulnerabilities found." |
| AI review (project `reviewer` agent, working tree) | 2 rounds | round 1 FAIL (3 blockers: recovery did not re-check the creator; upload replay status; missing step-up and job tests), all fixed; round 2 **PASS**; its one real nit (expiring a job being committed) fixed and tested afterwards. The stamp (`scripts/review-stamp.sh`) needs the staged tree, so it is done at commit time |

## EXPLAIN of `ListStockItems` (28/12/2026; throwaway `mysql:8.4.13`, all migrations, fictional rows, `ANALYZE TABLE`)
Spec 6 assumes 10^3 items; measured at 10^3 and 10^4, page size 26, also as a server-side prepared statement (how the
Go driver sends it; `performance_schema.events_statements_history`).

| Filter | 10^3 rows | 10^4 rows |
| --- | --- | --- |
| none (first page) | table scan + top-26 sort, 1026 rows examined, 0.5 ms | `uq_items_code` range, 26 rows, no sort, 0.2 ms |
| status = active | table scan + top-26 sort, 0.5-0.7 ms | `uq_items_code` + filter (or `ix_items_list` on a deep page), 26 rows, 0.07-0.2 ms |
| status = inactive | sort of 33 rows, 0.07 ms | sort of 333 rows, 0.6 ms |
| status + type | `ix_items_type` range, no sort, 26 rows | same, 0.1 ms |
| type only | `ix_items_type_all` range, no sort | same |
| exact code | const lookup on `uq_items_code` | same |
| tracking only (no own index) | `uq_items_code` range + filter, 254 rows read, 0.7 ms | same, 0.35 ms |
| summary (KPI) | covering scan of `ix_items_type`, 0.5 ms | 2.2 ms |

Findings: every case is far below the 200 ms budget (inventory spec 6, R1-01 300 ms). The `(col = ? OR ? IS NULL)`
form does not stop index use: MySQL folds the constant part, also for prepared statements. At 10^3 the optimizer
prefers a scan of the whole small table plus a top-N sort for the unfiltered and status pages (cost-based, 0.5 ms); from
10^4 on it walks the index without sorting (spec N1 "range, no sort" holds at volume). The inactive filter sorts a few
hundred rows at 10^4 because `ix_items_list` is not chosen; still under 1 ms. No index change proposed. Risk: with
`log_queries_not_using_indexes` on, the 10^3 full-scan case would appear in the slow log although it is fast.

## Migrations
| File | Creates | Depends on | Applied where |
| --- | --- | --- | --- |
| 0600_stock_items | `stock_items`, unique `code_key`, 3 list indexes, CHECKs (I1, I4, money, cabinet, expiry, deactivation) | nothing | test containers; **your dev DB `htm_medico_dev` since 28/12/2026 17:10** (at your request) |
| 0601_seed_stock_item_permissions | 6 permissions (ids 000206...), role grants (DEC-10) | identity `permissions`, `roles`, `role_permissions` (0100 range, on integration) | same |
| 0602_inventory_imports | `inventory_imports` (with `attempts`), `inventory_import_errors`, `inventory_import_rows` | nothing outside itself | same |
- Range: inventory owns 0600-0699 (`docs/plan/WORK-LANES.md`); no duplicate numbers; `make migrate-lint` ok; goose
  `-allow-missing` orders them after 0412 and before 0700 on a fresh database (verified: fresh container to 702).
- Not applied to any shared environment (UAT, production, a teammate's database): not by me; your dev DB is local.
- Strategy: forward-only (files start with `-- irreversible`, `docs/standards/database-design.md`). No down migration.
  A mistake is fixed by a new file 0603+; 0600-0602 are now frozen because they are applied in your dev DB.
- Generated code: `gen/inventorydb` regenerated and compared byte for byte (fresh); listed in `.golangci.yml` and
  `infra/buildspec/generated-paths.txt` (gates_test.sh 201/201). Untracked until the commit: it must be committed with
  the queries, or `make verify` fails at gen-check.

## Final tree of dev-rohan (eb5a9ac, 30/12/2026)
| Check | Result |
| --- | --- |
| `make verify` (gen-check, lint, migrate-lint, test, web-verify) | exit 0, "verify OK"; golangci 0 issues; web 73 files / 829 tests |
| `make verify-fast` | exit 0 (merge tree) |
| Integration tests inventory, technicians, zones, customers, contracttest | all ok (merge tree) |
| Real browser `stock-codes.spec.ts` | 3 passed (merge tree) |
| govulncheck | no vulnerabilities |
| gitleaks on the staged merge | 5 findings, all in `client-docs/phase-1/aed-database-145 1.html` from integration 0657919; values are browser-storage key names (`word.word.v1`), false positives like the allowlisted reference file; allowlisting needs the owner (2 approvals) |
| AI review | PASS for a9d130c (merge) and 85867b4 (test fix); stamped |
| goose status, dev DB | 0600-0602 applied (found in the new folder); 25 others from integration pending (not applied: read-only check) |
