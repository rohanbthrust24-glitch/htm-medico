# Work lanes for 4 to 5 developers (from 22/12/2026)

Purpose: each developer owns one lane, so nobody edits the same files and nobody waits on a decision that is already made.
Process for every task is in `docs/DEVELOPER-GUIDE.md`. Status of each task lives only in `docs/plan/PROGRESS.md`.
Lane owners are named by the project owner; replace `<dev>` below.

## Lanes
| Lane | Owner | Owns (files) | Starts with | Then |
| --- | --- | --- | --- | --- |
| **A Contracts, identity, helpdesk** | `<dev A>` | `contracts/**` and the code generated from it (A is the ONLY person who edits `contracts/**`), `apps/api/internal/{identity,helpdesk}` | CONTRACT-OPEN, then P6-03a | P6-03b (after owner action 54), KEY-CHECK-2, P6-04, P6-05, P6-06, helpdesk part of P6-07a; P2-04c after its spec; every later contract change |
| **B AED register, then service** | `<dev B>` | `apps/api/internal/{assets,service,customers}` | P4b-02c, then P4b-02d and P4b-02e | P4b-02f, P4b-02g (its PDF part waits for P3-05b); tests P4b-04; P5-02f; service P6-02a, P6-02b, P6-02c, P6-02d, P6-07; service part of P6-07a; leads tests P6-08 |
| **C Shared mechanics, then inventory** | `<dev C>` | `apps/api/internal/{platform,approval,notification,files,inventory}` | approval routes P3-04b, then P3-03b | FILES-HASH, P1-07e, CHECKPOINT-SIGNER (needs AWS access); inbox P3-05d (after owner actions 74 and 75); inventory P5-02b (after CONTRACT-OPEN and owner action 94), P5-02c, P5-02d, P5-02e; tests P5-04; live notices and search P3-05c |
| **D Web app** | `<dev D>` | `apps/web/**` except `e2e/**` | web follow-ups in PROGRESS.md (history tab of a user) | P3-06 (after P3-04b, P3-03b, P3-05d), P4b-03a (after P4b-02e), P4b-03b, P5-03a, P5-03b, P6-09a, P6-09b, P6-09c. If D falls behind, C builds the inventory screens in `features/inventory` |
| **E Ops and quality** | `<dev E>` (needs AWS access) | `infra/**`, `docs/runbooks/**`, `apps/api/internal/testutil/**`, `apps/web/e2e/**` (each module owner adds that module's journey file; lane B writes P2-06b and P4a-04), CI | HA-DRILLS, P1-07d, REDPANDA-26.3 | P0-08b, P0-10b, P0-09, P0-11, P1-07c (all need AWS access); P0-05b; load and race tests for P4b-04, P5-04 and P6-08 with the module owner; P5-05 and P6-10 with the owner; R1 drills (failover, restore), P10 load and DR |
| **Owner and architect** | project owner | `docs/specs/**`, `docs/adr/**` | answer the open questions under "Owner actions"; AWS and Cloudflare access | approve each later module spec before its lane starts |
| **AI in the product: project owner only** | project owner | `apps/api/internal/agent/**`, everything of phase P8.5 (voice AI, WhatsApp agent, AI web chat, agent gateway, prompts, guardrails, knowledge base) | not for lanes A to E, see `docs/plan/HANDOVER.md` | |

If only 4 developers: the person with AWS access takes lane E next to their own lane.

## Sequence and dependencies (what can run in parallel)
1. **The contracts of P4b, P5, P6 and CONTRACT-P3 are in `integration`,** so lanes A, B and C build their backends in parallel. Lane A settles CONTRACT-OPEN first: the AED part before P4b-02e, the inventory part before P5-02b. Lane B must finish P4b-02e before the service visits (P6-02b), lane C P5-02d before the parts used on a visit (P6-02d), lane C P3-04b before the stock adjustments (P5-02e).
2. **Screens follow their backend:** lane D starts each screen when its routes are in `integration`. Every new path starts with `/v1`.
3. **Hard gates:** every module needs a spec approved by the owner (customers, AEDs, inventory, service and helpdesk are approved); P0-09 and P0-11 need AWS and Cloudflare access; P8 needs partner documents; P8.5 (AI) is built by the project owner only.

## Shared files: how not to collide
| Shared file | Rule |
| --- | --- |
| `contracts/openapi/api.yaml`, `contracts/events/**` | Lane A edits; others request changes in a PR comment or a one-line task in PROGRESS.md. |
| `apps/api/internal/routes/routes.go` and `internal/app` | Each lane adds its own `Register<Module>` function in its own file; routes.go only calls them. Remove your lines from `contracttest/pending_operations.txt` when your routes land. |
| Migrations | Use only your module's range: platform `0001-0099`, identity `0100-0199`, shared mechanics `0300-0399`, customers `0400-0499`, AEDs and cabinets `0500-0549`, trackers and SIM cards `0550-0599`, inventory `0600-0699`, service `0700-0799`, helpdesk and SLA `0800-0899`, procurement `0900-0999`, contracts and billing `1000-1099`. `0200-0299` stays unused. A migration may depend only on its own range or on migrations already on `integration`. Never edit a merged migration. |
| `apps/api/go.mod`, `go.sum`, `Makefile`, `.golangci.yml` | Lane E (or the PR author with a one-line justification); merge `integration` into your branch before merging. |
| `docs/plan/PROGRESS.md` | Edit only your own task rows and log line; merge `integration` often. Conflicts are resolved by the task owner. |
| `apps/web/src/features/<module>` | One module per developer; shared UI under `src/shared` is lane D only. |

## Daily rhythm
- Start: `git fetch` and `git merge origin/integration`, read PROGRESS.md, claim or continue your task.
- During: small commits, AI review on the staged tree before each commit, `make verify`.
- End: update your PROGRESS.md row and push the branch; write blockers under "Owner actions".
- Weekly: owner reviews pending specs and ADRs; lane E reports drill and security-scan results.
