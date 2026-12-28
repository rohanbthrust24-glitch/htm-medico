# Database design (MySQL 8)
- PK `id BINARY(16)` UUIDv7 from Go; human numbers in separate unique columns from the numbering service.
- `DECIMAL(19,4)` money; `DATETIME(3)` UTC; booleans `TINYINT(1)`; status as checked VARCHAR or lookup (no ENUM); `version INT` for optimistic locking.
- Index from the query list: equality columns first, then range/sort; covering where cheap. Max about 5 indexes per hot table. Each list query: write the SQL, run `EXPLAIN FORMAT=TREE`, paste in PR.
- Pagination: keyset `(sort_col, id)`. No OFFSET beyond small admin tables. Always `LIMIT`.
- Transactions short; fixed lock order (table then id); retry on 1213/1205 via shared helper; isolation READ COMMITTED.
- Stock: append-only ledger + guarded balance update `UPDATE ... SET qty=qty-? WHERE id=? AND qty>=?`, check rows affected.
- Numbers: one counter row per type; invoice numbers gapless on the strict single-row path.
- Append-only: stock ledger, audit, SLA events, assignment history, outbox archive; partition by month; no UPDATE/DELETE.
- Reads: replica (`db.Reader()`) for lists/reports/exports; primary when read-your-writes matters, chosen explicitly per query. The audit log is always read from the primary: a lagging replica would silently miss entries.
- Slow query log 200 ms; connection pool bounded; ProxySQL in front; online DDL (gh-ost) on big tables.

## Migrations, queries and lint (P1-03)
- Files: `apps/api/migrations/NNNN_snake_case.sql`, goose format, one change per file (MySQL DDL is not transactional, so a failed
  multi-change file leaves a half-applied state that cannot be retried).
- Forward-only policy: every file has `-- +goose Up` and states reversibility explicitly, either a non-empty `-- +goose Down` or a
  line `-- irreversible: <why>`. The repo default is the irreversible marker; fixes ship as a new migration (expand, deploy, contract).
- Markers checked by `apps/api/tools/migrationlint` (run `go run ./tools/migrationlint --base <ref>` from `apps/api`):
  `-- approved-by: <owner>` (DROP, RENAME, TRUNCATE in Up), `-- fk-index: <index name>` (above or on each FOREIGN KEY; the index must be
  defined in the same file), `-- unbounded-ok: <why>` (`:many` query without LIMIT), `-- offset-ok: <why>` (OFFSET on a small table).
- Also enforced: no applied-file edits (`--base`), no `SELECT *`, no ENUM, no `CHAR(36)`/`VARCHAR(36)` ids, no FLOAT/DOUBLE for money-like names.
- sqlc: `apps/api/sqlc.yaml`, one `sql:` block per module; queries in `queries/<module>/`, output in `gen/<module>db` (used by `internal/<module>/store`)
  (platform tables: `queries/platform` -> `internal/platform/dbgen`). Schema = the migrations directory.

### Platform tables
- `outbox_events`: hot queue, not partitioned; relay claims with `FOR UPDATE SKIP LOCKED ... LIMIT`, purge job deletes published rows.
- `idempotency_keys`: PK `(scope, key_hash)`, hashes only, `expires_at` purge. Plain INSERT, error 1062 means already seen.
- `number_counters`: strict single-row pattern, `SET next_value = LAST_INSERT_ID(next_value) + 1` inside the business transaction.
  Row lock until commit gives gapless numbers; no blocks, no caching.
- `audit_log`: append-only (grants: INSERT, SELECT only), `RANGE COLUMNS(created_at)` monthly partitions, hash chain `prev_hash`/`row_hash`.
  Partitioning constraints: the partition column must be in every PRIMARY/UNIQUE key (so PK is `(id, created_at)` and id alone is not
  DB-unique), and partitioned InnoDB tables cannot have foreign keys. The worker job `audit_partitions` keeps 3 future
  months by splitting `pmax`, with an account that has only ALTER on this table (`docs/runbooks/mysql.md` §5.6).
