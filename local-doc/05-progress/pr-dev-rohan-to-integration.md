# Pull request: dev-rohan -> integration (to open in the CodeCommit console)

Repository HTM-Medico · Source `dev-rohan` (eb5a9ac) · Destination `integration` (f27f4e1)

**Title:** feat(inventory): P5-02c stock-code catalogue, SAP import, Settings screen; migrations in the module

**Description:**

Stock Code (P5-02c, catalogue part of P5-02b), on top of integration f27f4e1:
- Backend `internal/inventory`: list, summary, get, create, patch, deactivate, reactivate; SAP CSV import (dry run,
  report without cell values, same file = same job, step-up, all-or-none commit, worker recovery with creator re-check
  and attempt cap, expiry); picture file purpose and port; module interface `Items`.
- Migrations `internal/inventory/migrations/0600-0602` (moved unchanged from `apps/api/migrations`, as the new rule in
  `.claude/rules/sql-migrations.md` allows; migrate-lint ok). sqlc package `inventorydb`, listed in `.golangci.yml` and
  `infra/buildspec/generated-paths.txt`.
- Web: Settings > Stock codes (DataGrid with the exact stock-code search as its `search`, forms in the drawer), import
  page with step-up.
- Merge 0a5463d: conflicts in routes/identity.go, routes/routes.go, router.tsx resolved keeping technicians, zones and
  inventory.
- **For the technicians owner (Gaurav):** eb5a9ac fixes `TechniciansPage.test.tsx:151`, which fails on integration
  f27f4e1 (fixture has Central + blocked "Old harbour", assertion still said "North-East"). Please confirm.

Checks on eb5a9ac: `make verify` OK (golangci 0 issues, migrate-lint ok, 829 web tests); integration tests inventory,
technicians, zones, customers, contract ok; real-browser stock-codes journey 3/3; govulncheck clean; AI review PASS
(stamped). gitleaks: 5 false positives in `client-docs/phase-1/aed-database-145 1.html`, which came from integration
0657919, not from this PR.

Approvals needed: migrations and `infra/**` -> another developer's OK (human-approval.sh counts 2). Owner action 94/98
(may the stock-code catalogue go before action 94?) must be answered before the merge.

Open owner questions (not blocking the code): NRIC check of the stock-code cell; spec vs contract on step-up for
imports; picture metadata before the upload UI; cabinet type ownership; staff names (no identity lookup).
