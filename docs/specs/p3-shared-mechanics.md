# P3-01 Shared mechanics: numbering, idempotency, keyset listing

Status: design note for the service layer (no HTTP routes yet). Code: `apps/api/internal/platform/{numbering,idempotency,listing}`.
Migrations 0300, 0301, 0302. Queries `apps/api/queries/platform_shared/*.sql` generate into `apps/api/gen/shareddb`.
No personal data is stored, keyed or logged by any of these.

## 1. Numbering (`numbering`)

**Decision.** One row per type in `number_sequences` (prefix, pad_width, year_reset, gapless, period, next_value). The render
template per type lives in code (`AED` -> `AED-000112`, `JOB` -> `JOB-26-0001`, `INV` -> `INV-26-000001`). Allocation is one guarded
statement: `UPDATE ... SET next_value = LAST_INSERT_ID(IF(year_reset=1 AND period < ?year, 1, next_value)) + 1, period = ...
WHERE seq_type = ? AND (year_reset = 0 OR period <= ?year)`. The issued number is `LastInsertId()`. The yearly reset happens in
the same statement (Singapore business year), so there is no check-then-act race. The legacy `number_counters` table (0003) is left for
existing users; new code uses `number_sequences`.

Two paths:
- `Next(ctx, tx, type)`: runs in the caller's transaction. The UPDATE takes the row lock and holds it until commit or rollback, so a
  rollback returns the number: gapless. This is the only path allowed for `gapless = 1` types (invoices). The explicit
  `SELECT ... FOR UPDATE` is unnecessary because the UPDATE takes the same exclusive lock in one round trip.
- `NextFast(ctx, type)`: own short transaction on the pool; the lock is held for three round trips. A later business failure burns the
  number (gap), so it refuses gapless types (`numbering.gapless_required`, the allocation is rolled back).

**Invariants.** No duplicates under any concurrency. Gapless path: committed numbers are exactly 1..N, a rolled-back number is reused.
`RowsAffected` must be 1, otherwise `LastInsertId` is stale and is never used: 0 rows means unknown type
(`numbering.unknown_type`) or a clock earlier than the stored period (`numbering.clock_regression`). Template and row must agree on
yearly vs plain (`numbering.bad_configuration`).

**Trade-off (hot row).** On the gapless path every transaction that allocates the same type queues behind the previous one until it
commits. Keep that transaction short and allocate as late as possible (after validation, before the inserts that use the number).
Throughput is bounded by commit latency (measured about 650 per second with 32 workers on a laptop container, race detector on). Do not use gapless for
types that do not legally need it. 

**Lock order (every module).** Numbers first, audit last. Inside one transaction: allocate numbers (several types in ascending
`seq_type` order), write business and outbox rows, `approval.SubmitTx` if needed, `idempotency.CompleteTx`, and append to the audit
log last, because its chain head is one row shared by all transactions. `SubmitTx` itself appends to the audit log, so when it is
used `CompleteTx` may follow it: that row belongs to this request only.

**New Year.** A transaction that read the clock just before the Singapore year change can find the sequence already in the new
year and gets `numbering.clock_regression`. The whole transaction must be re-run so that its dates and number agree:
`numbering.RunTx(ctx, db, fn)` does it, at most 4 runs with 50, 100 and 200 ms waits. `NextFast` retries by itself.

**Use.**
```go
svc := numbering.New(db, clock.System{})
err := numbering.RunTx(ctx, d, func(ctx context.Context, tx *sql.Tx) error {
    n, err := svc.Next(ctx, tx, numbering.TypeInvoice)   // n.Text == "INV-26-000001"
    ...
})
n, err := svc.NextFast(ctx, numbering.TypeAED)             // own transaction
```
Add a type: constant + template in `numbering.go` and a seeding migration (`INSERT INTO number_sequences ...`).
`RunTx` may re-run `fn` after a deadlock or a New Year regression; that is safe because the rolled-back allocation is returned.

## 2. Idempotency (`idempotency`)

**Decision.** Reuses `idempotency_keys` (0002): primary key `(scope, key_hash)`, hashes only (`key_hash` SHA-256, `request_hash` HMAC-SHA-256), `response_status`
(NULL = in flight), `response_body_ref` (a reference, never the body), `expires_at`, plus `owner_token` (0302, nullable expand step).

**Flow.** `Begin` (autocommit, so duplicates see the in-flight row at once): INSERT; on duplicate (1062) try the atomic reclaim of an
expired row; else read the row: different `request_hash` -> `idempotency.key_reused` (422); still in flight ->
`idempotency.in_progress` (409); completed -> replay (`Outcome{Replay, Status, BodyRef}`). A new owner gets `Outcome.Owner`.
`CompleteTx` stores status and reference in the business transaction and extends expiry to the retention (24 h). `Release` deletes an
in-flight key after a failure so the client can retry immediately. `Complete` (autocommit) is only for requests that wrote nothing.

**Invariants.** The response commits with the business write, so a crash after the commit replays and never executes twice.
Fencing: each claim has a new random token; `CompleteTx`, `Complete` and `Release` must present it. If A's lease expires and B
reclaims the key, A gets `idempotency.not_owner` and must roll back. In-flight rows hold a 2-minute lease; a slower handler is safe
but its work is lost, so keep the lease above the slowest handler. Only 200 to 499 can be stored; on a 5xx release the key. The raw
key and request never reach the database. `Begin` retries a deadlock (1213) at most 3 times in total. `Purge` deletes expired rows in bounded batches (called by the scheduler).

**Replay is not authorisation.** A replay proves only that this actor once made this request. The route must run its normal permission and
record checks again before it answers. After a failed transaction call `Release` on a detached context with its own timeout, because the
request context may already be cancelled (example in the package comment).

**Use.** `Request{Route: "POST /v1/visits", ActorID: <session user>, Key, RequestHash}`. Route is the method and route template (at most
95 bytes, no query); both fields are required. `RequestHash` = `svc.HashRequest(method, pathAndCanonicalQuery, body)`: an HMAC, so that a reader
of the table cannot find a weak value of a request by trying. Its key is derived from `HTM_IDENTITY_PEPPER`; identity builds the one store and hands it to the other modules. The comment on `request_hash` in migration 0002 says SHA-256 and cannot be edited. The
middleware that reads the `Idempotency-Key` header is a later task.

## 3. Keyset listing (`listing`)

**Decision.** Pagination on `(sort_col, id)`; no OFFSET. `Spec` is the module's whitelist of sortable and filterable columns (identifiers
validated once at startup, never taken from requests). `Spec.Build(codec, Request)` returns a typed `Plan`: sort, direction, page size
(default 25, max 100), typed filter values, and the decoded cursor. `Finish` trims the look-ahead row (fetch `Limit+1`) and mints the
next cursor.

**Cursor.** `base64url(json{v, shape, sort value, id}) "." base64url(HMAC-SHA256)`. The shape (list, sort, direction) is signed in, so
a cursor cannot be moved to another list or order. Tampering, wrong shape, wrong key, oversize or malformed input all return
`listing.invalid_cursor`. Several keys: the first signs, all verify (rotation). The payload is readable, so sort columns must never be
personal data. A cursor is at most 4096 bytes, enough for any `VARCHAR(255)` sort value; `Encode` decodes what it signed and returns
`ErrUnencodable` instead of minting a cursor that `Decode` would refuse. Keys come from configuration (at least 32 bytes), never from code.

**Invariants.** Every list query has a LIMIT and a total order (sort column then id, same direction). Sort columns are NOT NULL.
User text never becomes SQL: sort and filter names map to Spec constants, values are typed arguments.

**Using it with sqlc.** sqlc cannot take a dynamic ORDER BY, so write one static query per (sort, direction) plus a first-page
variant and pick it in the store from `plan.Sort`/`plan.Desc` (example in the package comment). Use the expanded predicate
`(c < ? OR (c = ? AND id < ?))`, not the row constructor `(c, id) < (?, ?)`: EXPLAIN on MySQL 8.4 shows the row constructor after an equality prefix
is a post-filter that re-reads the range from its start, while the expanded form is an index range scan.
Index: `(equality filters..., sort column, id)`. `Plan.Fragment()` renders the same predicate text for tests and the rare dynamic case.

**EXPLAIN evidence** (`TestKeysetPaginationIntegration`, 600 rows, index `(status, created_at, id)`, MySQL 8.4):
```
first page : Limit 38 -> Covering index lookup on list_probe using idx_probe_status_created (status='open')   [no sort step]
next page  : Limit 38 -> Filter ... -> Covering index range scan on list_probe using idx_probe_status_created
             over (status='open' AND created_at='...' AND <id> < id) OR (status='open' AND created_at > '...')   [index seek]
descending : same with "(reverse)" and the range reversed
```
The test fails if a sort step appears or the index is not used. Each module adds the same EXPLAIN to its PR for its real list queries.

## Verification (run on this change)
`go test -race` unit tests; `-tags integration` against real MySQL 8.4: 1,000 parallel `NextFast` -> 1,000 unique contiguous numbers;
1,000 parallel gapless allocations with every 7th rolled back -> committed numbers contiguous 1..N and `next_value = N+1`; forced
rollback reuses the number; idempotency replay, mismatch, 40 concurrent callers on one key (one owner), crash lease takeover, stale owner fenced, response committed with the business write; cursor tamper
rejected; keyset walk of all rows exactly once in both directions with ties on the sort column.
