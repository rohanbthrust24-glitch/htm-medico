# Stock Code: implementation notes

Go code explained file by file, with the request lifecycle: `go-code-explanation.md`.

## Backend
- Customers module pattern: `http -> service -> domain`, `service -> store`, transactions only in service, audit appended
  last (global chain lock), outbox event in the same transaction, idempotency key on every create, keyset list
  `(code_key, id)` with the signed cursor codec.
- `GET /v1/stock-items/{id}` returns `levels: []` until reorder levels exist.
- `createdBy` / `deactivatedBy` carry the user id only (`displayName` is optional in the contract): identity exposes no
  name lookup; customers resolves names in the browser through `GET /v1/users` (`user.read`). Adding a lookup is an
  identity change (second developer's OK). The stock-code screen does not show these fields.
- **CSV import (spec 5.1, contract `x-step-up`)**: migration `0602_inventory_imports.sql`; `domain/csvimport.go` parses
  (exact header, SAP aliases `Item No.` / `Item Description`, UTF-8, 5 MB, 5000 rows, the same field rules as the form,
  NRIC refused); the service sorts rows into errors / existing (skipped, Q-L9) / duplicates in the file / new and stores a
  dry-run job; the same file of the same user within 24 h is the same job (`live_key`); commit is only by the creator,
  all-or-none in one transaction, run after the 202 in a goroutine that shutdown waits for; the worker recovers commits
  left by a crash (every minute) and expires jobs (every 15 minutes). The report holds row, column and code, never cell
  values; CSV downloads neutralise formula characters.
- `stock_item.import` is a sensitive permission (step-up), like `customer.import` (edit of my own, unapplied 0601).
- **Pictures**: purpose `stock_item_picture` (JPEG, PNG) registered in `internal/app/files.go` for API and worker alike;
  `Files.ForInventory()` adapts the file service to inventory's port (must be a clean file of that purpose uploaded by the
  same user). Frontend upload not built: `p3-files.md` line 126 forbids photo purposes until image metadata (GPS) is
  stripped; the owner must decide whether that applies to product pictures (see blockers).
- Bug found by the integration test and fixed: sqlc does not rewrite a repeated `sqlc.arg()` inside `IF()`; the status
  update uses `CASE WHEN sqlc.arg(keep_live) = 1`.

## Integration sync (28/12/2026)
- `origin/integration` 389e03d ("feat(technicians): add certificate types and shared list and form kit") merged by
  fast-forward after stashing the work; four conflicts resolved by keeping both sides (modules.go, routes/identity.go,
  routes/routes.go, app/router.tsx). New module on integration: **technicians** (`internal/service`, migrations
  0700-0702, permissions 000207...); no overlap with inventory (0600s, 000206...).
- Reused from integration: `@/shared/data-table` `DataGrid` (URL filters, row actions, density, paging, empty state),
  `ExactSearchField`; `@/shared/form` FormDialog, FormAlert, FormTextField, FormSelectField, ConfirmDialog,
  useSubmission, useIdempotencyKey, textRule (NRIC), FormTextsContext; `useRecordCrumb`; identity `RequirePermission`,
  `StepUpProvider`, `useStepUp`. My private copies of form/permission components were deleted.
- Not reused: bulk selection actions (no approved bulk rule for stock codes); the technicians list layout itself.

## UI against the reference (spec 10.3, 10.4; screenshots in `apps/web/test-results/screens/`)
- Columns as 10.4: Stock code, Description, Type, Tracked by, Brand, Selling price (`SGD 2,590.00`, string formatting,
  `shared/lib/money.ts`), Edit. Buttons "Upload stock codes", "Add stock code"; form button "Save stock code" /
  "Save changes" (10.3).
- KPI cards and the status tabs were removed: they belong to the Items tab (10.2), not the Settings card.
- Deviations to approve: (1) the card is its own page reached from Settings (the integration Settings page is a list of
  links owned by identity); (2) Status column, Status filter and Deactivate/Reactivate on this page, because the Items
  tab (10.2) that carries them is not built and I7 must be reachable; (3) search is exact stock code only (contract has no
  free-text search); (4) no Picture column until pictures are built; (5) the form also has Unit of measure and Expiry
  alert (days) from the data model (spec 4), not in the 10.3 table.
