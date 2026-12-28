# Handover to the development team (24/12/2026)

For developers who take over now. Read this page first, then follow `docs/DEVELOPER-GUIDE.md`. Status of every task: `docs/plan/PROGRESS.md`.

## Where the project stands
| Area | State |
| --- | --- |
| Sign-in, users, roles, sessions, two-step sign-in | Built, with screens |
| Customers, sites, contacts, import, export | Built, with screens |
| Audit log, event delivery, approvals engine, notifications, file uploads with virus scan, retention (report-only) | Backend built; the approvals, inbox and settings screens are not |
| API contracts for AED register, inventory, service visits, helpdesk, approvals and inbox | Written and reviewed; **no backend and no screens yet** |
| AED register, inventory, service, helpdesk | Specs approved. This is your main work |
| Procurement, contracts and billing, reports, partner platform, telemetry, SAP | Only planned; each needs an approved spec first |
| AWS, Cloudflare, build pipeline | Code written, **never run**; waits for access (owner actions 2 and 3) |

Nothing is deployed, and no real customer data exists yet.

## What is not yours
**Everything with AI in the product is built by the project owner only** (owner decision, 24/12/2026). That is all of phase P8.5 and sections 10.2 to 10.5 of `MASTER-PLAN.md`:
voice AI, the WhatsApp agent, AI web chat, the agent gateway (`apps/api/internal/agent`), prompts and conversation flows, guardrails, the AI knowledge base (Qdrant, embeddings), and the contracts with AI and speech vendors.

- Do not plan, build or change any of it, and do not add AI vendors, keys or libraries.
- If your task seems to need it, stop and write it under "Owner actions" in `PROGRESS.md`.
- Still yours: tickets from the support mailbox (P6-05, P6-06). They contain no AI.
- Keep the values that are already in the contracts for it (ticket sources `web_chat`, `whatsapp`, `voice`). Do not build anything behind them.
- Claude Code as your tool, and the AI review before each commit, are part of the normal process.

## Branches
- **`integration`** is the shared branch: start your task branch from it, bring it into your branch every day, and merge your finished task into it.
- **What changed:** until 24/12/2026 a person approved every task. Now a normal task needs only the tests and the AI review. A task that changes sign-in (`internal/identity`), `contracts/**`, migrations or `infra/**` also needs the OK of one other developer before `integration` (owner decision 25/12/2026).
- `main`, `dev`, `uat` and `prod` change only from `integration`, after an AI agent has reviewed everything new, with the approval of the owner (skill `promote`). Never push to them.
- Until the build pipeline runs on AWS, nothing on the server enforces this. The hooks in Claude Code do; in your own terminal it is up to you.
- Do not start from an older branch (`dev`, `uat`, `draft/*`, `feat/*` from before 24/12/2026).

## Where each lane starts
| Lane | First tasks, in this order |
| --- | --- |
| A Contracts, identity, helpdesk | CONTRACT-OPEN (open contract points), then P6-03a, then P6-03b (after owner action 54) |
| B AED register, then service | P4b-02c, then P4b-02d and P4b-02e |
| C Shared mechanics, inventory | P3-04b, then P3-03b, then P5-02b (after CONTRACT-OPEN and owner action 94); small ones in between: FILES-HASH, P1-07e |
| D Web app | the open web follow-ups in `PROGRESS.md`; then P3-06 (after P3-04b, P3-03b and P3-05d) and P4b-03a (after P4b-02e) |
| E Ops and quality | HA-DRILLS, P1-07d, REDPANDA-26.3; with AWS access P0-08b, P0-10b, P0-11 |

## Known gaps
- **Contracts without a second approver:** they were reviewed by AI only. Lane A settles their open points first (task CONTRACT-OPEN); the task rows name what must wait.
- **New event topics:** outside dev, every topic must exist before the worker is deployed; the contracts add 38 (`docs/runbooks/redpanda.md`, section 5a).
- **Drills not run:** a planned switch between the two databases (never run), and the changed drill where no second database takes over. Task HA-DRILLS. Both must pass before go-live.
- **PDF service:** built on `feat/P3-05b-pdf-worker`, not in `integration`. It waits for owner action 29 and the OK of one other developer. Do not build it again.
- **Never tested:** anything on AWS, KMS with a real account, the build pipeline, Windows and Linux computers.
- **Open business questions** are listed under "Owner actions" in `PROGRESS.md`. Each has a recommendation, but only the owner decides.

## Before you start
- You need: an AWS user from the owner, your lane, and the link to the team channel.
- Keep at least 20 GB of disk space free. The database tests fail when the disk is full.
- Paste the prompt from `docs/DEVELOPER-GUIDE.md`, section 4, into Claude Code.
