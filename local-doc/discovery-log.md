# Discovery log, 28/12/2026

Branch `main` at `03b106d`, identical to `integration` and `origin/integration` (`git rev-list --left-right --count main...origin/integration` = `0 0`).
Working tree was clean before the work.

## Read
- Root: `CLAUDE.md`, `Makefile`, `.gitignore`, `.golangci.yml`, `.claude/settings.json`, `.claude/rules/*`, the top of `.claude/hooks/lib/htm_guard.py`.
- Plan: `docs/plan/PROGRESS.md` (whole), `HANDOVER.md`, `WORK-LANES.md`, `MASTER-PLAN.md` §0 to §6 and the headings of the rest, `docs/DEVELOPER-GUIDE.md`.
- Specs: scope, rules and state sections of identity, customers-sites-contacts, aed-register, inventory, service-helpdesk; headings and status lines of all p3 notes and the PDPA inventory.
- ADR titles and status of 0001 to 0018 (0015 missing on this branch); full text of 0003, 0005, 0006.
- Standards: api-design, database-design, definition-of-done, glossary, start of ui-design.
- Requirements digest: module inventory and Appendix A; company profile §1 to §7.
- Go: `cmd/api/{main,modules}.go`, `cmd/worker/{main,consumers,eventtypes,modules,customers,files,checkpoints,partitions,purge,commands}.go` (parts),
  `internal/routes/*`, `internal/app/{handler,connect}.go`, `internal/platform/httpx/{router,problem,middleware}.go`, `internal/customers/{module.go,http/handler.go}`,
  `internal/identity/http/routes*.go`, `internal/identity/session/config.go`, `internal/platform/queue/queue.go`, `internal/platform/naming`, `apps/api/oapi-codegen.yaml`, `sqlc.yaml`.
- Migrations: all 46 (Up sections), seeds of roles and permissions.
- Contract: parsed `contracts/openapi/api.yaml` with PyYAML (335 operations, 279 paths, 545 schemas, 38 tags, security schemes, `PageInfo`, parameters); `partner.yaml` head; `contracts/events/_envelope.v1.json`.
- Web: `apps/web/{CLAUDE.md,package.json,vite.config.ts,eslint.config.js (boundaries part)}`, `src/app/{router,providers}.tsx`, `src/app/layout/nav-config.ts`, `use-sidebar-pref.ts`, `src/api/client.ts`, route files of customers and identity, `features/customers/queries.ts` (start).
- Infra: compose file, api Dockerfile, Terraform layout, `infra/buildspec/README.md`.
- Git: branch list, `origin/dev` history (old prototype plus `788fbfb` "manage ui" of 28/12/2026).

## Commands run (all read-only for the repository)
| Command | Result |
| --- | --- |
| `GOPROXY=off GOFLAGS=-mod=readonly go vet ./...` in `apps/api` | exit 0 |
| `GOPROXY=off GOFLAGS=-mod=readonly go test -count=1 ./...` in `apps/api` | exit 0; 56 packages ok, 24 without tests, 0 failures; includes `internal/contracttest` |
| `git check-ignore -v local-doc/...` | see the final report |

Raw outputs were in the session scratchpad (`govet.txt`, `gotest.txt`); they are not kept here.

## Not run, and why
- `make up`, `make down`, `make migrate`: other Docker projects run on this computer (one container is named `htm-medico-web-1`, from an older stack); starting or removing the stack could collide with them.
- `make lint`: golangci-lint is not installed. `make verify`, `make web-verify`, `make e2e`: Node v24 is installed, the project needs 26.15.1, and `apps/web/node_modules` is absent; installing was out of scope.
- `make test` with `-race`, `make test-integration` (Docker containers), `make gen-check` (would install oapi-codegen and sqlc into `.bin`).
- Nothing on AWS, CodeBuild or Cloudflare.

## Regenerate the inventories
- Routes: grep `rt.Handle(` / `rt.HandleOptionalAuth(` in non-test files under `apps/api/internal`, plus the `on("...")` and `on(service.Route...)` calls in `internal/customers/http/handler.go` and `internal/files/http/handler.go`; pending list from `internal/contracttest/pending_operations.txt`. The count must equal 335 minus the pending lines.
- Schema: for each `apps/api/migrations/*.sql`, the text before `-- +goose Down`, from `CREATE TABLE` to `ENGINE`.

## Points to raise (also in PROJECT_CONTEXT.md §22 and §26)
- `origin/dev` has a new commit on top of the old prototype, not from `integration`.
- MASTER-PLAN §3/§4 differ from the code (chi, page/total lists, Ant Design, Zustand, MSW); the standards match the code.
- `customers` imports `identity/crypto` and `identity/session` directly.
- Bootstrap command name differs between identity spec and code.
- Glossary "Customer ... or individual" contradicts the owner decision (organisations only).
- No migration `0008`; ADR 0015 only on the PDF branch; `partner.yaml` local port equals the worker health port.
