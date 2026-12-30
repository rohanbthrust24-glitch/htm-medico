# Unresolved blockers

| Blocker | Blocks | Who |
| --- | --- | --- |
| Owner action 94 / action 98: may the stock-code catalogue go before 94? | merge of P5-02c | owner, lead |
| Migrations 0600, 0601, 0602 and `internal/app/files.go` wiring: pull request to `integration` with the OK of one other developer (CLAUDE.md; migration rule) | merge | second developer |
| Picture metadata: `p3-files.md` l.126 bans photo purposes until GPS/metadata is stripped; does it apply to product pictures? | picture upload UI | owner, lane C (files) |
| Staff display names: no identity lookup | `createdBy` names (not shown today) | identity owner + second developer |
| Cabinet type: own list, AED-module list or text (now checked text 60) | cabinet codes | owner (CONTRACT-OPEN) |
| Free-text search (reference) not in the contract | search box | lane A, owner |
| Status column / deactivate on the Settings page until the Items tab exists | UI deviation approval | owner |
| CONTRACT-OPEN AED part, action 96 | AED backend P4b-02e | lane A, owner |
| Site lock method in customers | AED allocate and transfer | customers owner |
| Owner actions 93, 95; P3-04b | ledger, adjustments | owner, lane C |
| Redpanda not running in the local stack (worker cannot publish events; they wait in the outbox) | local events only | you: `make up` (check the old-stack port conflict first) |
| gitleaks flags `client-docs/phase-1/aed-database-145 1.html` (false positives, storage key names) on integration | `make scan` | owner / technicians developer (allowlist = .gitleaks change, 2 approvals) |
| Guard hook blocks moving committed migrations although the rule allows a same-name, same-content move | agents cannot do such moves | owner (hook rule) |
| PR dev-rohan -> integration cannot be opened from here (no AWS CLI) | merge into integration | Rohan in the CodeCommit console |
