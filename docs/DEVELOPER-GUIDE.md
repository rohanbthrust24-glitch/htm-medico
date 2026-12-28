# Developer guide: working in parallel on HTM Medico

Read this once, then follow section 3 for every task. It exists so two developers never do the same work,
never build the wrong thing, and never wait on something that was already decided.

**Team split:** 4 to 5 developers work in parallel in lanes (A contracts, identity and helpdesk; B AED register and service;
C shared mechanics and inventory; D web app; E ops and quality). Your lane, its files and its first tasks are in `docs/plan/WORK-LANES.md`. Work only inside your lane's files.

## 0. The one-page checklist (every developer, every task)
1. `git fetch`; start from `origin/integration`, the shared branch; read `docs/plan/PROGRESS.md`; claim one task from your lane by pushing your own task branch (section 2). Never push to `main`.
2. Approved spec (from P4) -> contract (lane A only) -> database -> backend -> frontend -> tests. Unclear business rule: stop, log it under "Owner actions", take the next task.
3. Every route has a permission; backend authoritative; negative authorisation tests; no personal data in logs, URLs, fixtures or prompts; ids UUIDv7, money DECIMAL, times UTC.
4. `make verify` exits 0; report real output; say "not verified" for anything not run.
5. AI review of the staged tree reaches `VERDICT: PASS` (INCOMPLETE is not a pass); record the pass (section 3, step 9); commit. Any edit after review means review again.
6. Finished task: Conventional Commit with task id, PROGRESS.md updated, then merge it into `integration` (section 3, step 10). Sign-in, contracts, migrations and infrastructure need the OK of one other developer first. `main`, `dev`, `uat` and `prod` change only from there, after an AI review of everything new and with human approval.
7. Never: `rm -rf`, `git clean`, `reset --hard`, force push, `--no-verify`, `terraform apply`; never edit `reference/`, `**/gen/**`, applied migrations, `.env*`; never work around a blocked hook.
8. **AI in the product (phase P8.5: voice AI, WhatsApp agent, web chat, agent gateway, guardrails, knowledge base) belongs to the project owner only.** Do not plan, build or change it.
9. Before stopping: write done / next / blockers in PROGRESS.md; push the branch.

## 1. Set up your computer (once)
**Read first, in this order:** `docs/plan/HANDOVER.md`, `CLAUDE.md` (root), `docs/plan/PROGRESS.md` (where we are), your lane in `docs/plan/WORK-LANES.md`,
`docs/plan/MASTER-PLAN.md` section 0 (milestones, phases, tasks). Everything else is reference; look it up when a task points to it.

**You need**
- Git, Make, curl, Python 3.9 or later (the hooks use it), a C compiler, Docker with Compose, and Claude Code. AWS CLI version 2 only if you want to open pull requests from the terminal.
- Go 1.27.5 or later (`apps/api/go.mod`) and Node 26.15.1 (`.nvmrc`). pnpm needs no installation: the commands below fetch the pinned version 12.30.1.
- macOS: `xcode-select --install` and Docker Desktop. Linux: `build-essential` and Docker Engine.
- Windows: WSL 2 with Ubuntu, and Docker Desktop with WSL integration. Clone inside the Linux home folder, not under `/mnt/c`.
  Linux and WSL are not tested yet: report what fails.

**Access**

The AWS region is Singapore, `ap-southeast-1`.
- The owner gives you your own AWS IAM user with access to the CodeCommit repository `HTM-Medico`. Never share it.
- CodeCommit accepts RSA keys only. Create one: `ssh-keygen -t rsa -b 4096 -f ~/.ssh/htm_medico_codecommit`. In the AWS console open your IAM user, "Security credentials",
  "SSH public keys for AWS CodeCommit", and upload the file that ends in `.pub`. Copy the SSH key ID that AWS shows. Never send the other file to anybody.
- Add this to `~/.ssh/config`:
  ```
  Host git-codecommit.ap-southeast-1.amazonaws.com
    User <your SSH key ID>
    IdentityFile ~/.ssh/htm_medico_codecommit
  ```
- Test it: `ssh git-codecommit.ap-southeast-1.amazonaws.com` says that you authenticated, and closes the connection.

**First start**
1. `git clone ssh://git-codecommit.ap-southeast-1.amazonaws.com/v1/repos/HTM-Medico`, go into the folder, `git switch integration`. Everybody starts from `integration`.
2. `make tools`, add the folder `$(go env GOPATH)/bin` to your `PATH`, then `make tools-check doctor`. Start Claude Code in the project folder, trust the folder and sign in: `make doctor` does not check that.
   Claude Code may offer to install the plugin `superpowers`: accept it, the whole team uses it.
   Check the safety hooks: ask Claude Code to add an empty line to `reference/aed-database-144.html`. It must be refused with `BLOCKED (guard-paths)`.
   If the file was changed, the hooks are not running: undo it with `git restore reference/aed-database-144.html`, stop and tell the owner.
3. Create your local settings once: `(umask 077; node scripts/dev-env.mjs > ~/.htm-medico-dev.sh)`. The file has 16 lines that start with `export` and holds random keys for your computer only.
   Keep it outside the repository and never share it. If you create it again, personal data already in your local database becomes unreadable, and the API and the worker refuse to start (`docs/runbooks/encryption-keys.md`, section 8).
4. `make up` starts MySQL, Redis, Redpanda and SeaweedFS (the local file store). The first start downloads the images. Ports 3306, 6379, 8333 and 9092 must be free; the programs below use 8080, 8081 and 5173.
   - Before you go on, repeat `docker compose -f infra/compose/docker-compose.yml ps` until mysql and redis are `healthy`. Until then `make migrate` fails.
   - "port is already allocated": find the program with `docker ps` or `lsof -nP -iTCP:<port> -sTCP:LISTEN` and stop it if it is yours. Do not change the ports in the compose file.
5. In every terminal that runs `make migrate` or a program, first run `source ~/.htm-medico-dev.sh`. Then run `make migrate`. Run it again after every pull that brings new migrations: until then the API may not be ready.
6. Start each program in its own terminal, from the repository root:
   - API: `cd apps/api && go run ./cmd/api`
   - Worker: `cd apps/api && go run ./cmd/worker`
   - Web: `cd apps/web && npx --yes pnpm@12.30.1 install --frozen-lockfile && npx --yes pnpm@12.30.1 dev`, then open `http://localhost:5173`
7. Create the first administrator, with invented data, in a terminal with the settings of step 3:
   `cd apps/api && HTM_BOOTSTRAP_EMAIL=first.admin@example.test HTM_BOOTSTRAP_NAME="First Admin" HTM_APP_URL=http://localhost:5173 go run ./cmd/htm-medico-bootstrap`
   Open the printed link, set a password, scan the QR code with an authenticator app, and save the recovery codes.
   Until this person has signed in, you can run the command again with the same address: you get a new link and the old one stops working. Afterwards it is refused.
8. Before your first task, run `make verify` in a terminal **without** the settings of step 3. It must end with `verify OK`. The first run downloads and compiles a lot: run nothing else heavy next to it.
9. Before your first `make e2e`, install the test browser once: `cd apps/web && npx --yes pnpm@12.30.1 e2e:install`. `make e2e` starts its own API and web app on free ports, so yours can keep running.
   It has two parts, which you can also start alone in `apps/web`. `npx --yes pnpm@12.30.1 e2e:fast` needs no database. `npx --yes pnpm@12.30.1 e2e:real` signs in for real and needs Docker: it starts its own MySQL, Redis, Redpanda, SeaweedFS (S3) and ClamAV, the API and the worker, with new keys and invented users, and removes them at the end. Your local stack is not touched. Docker needs about 2.5 GB of free memory for it, of which the scanner takes 1 GB; the first run downloads the images.
   The malware scanner is the real clamd with the signatures that are in its image; nothing is updated, so the journeys prove the way through the scanner, not that new malware is found. No email is sent: the SMTP adapter refuses private addresses on purpose, so there is no local mailbox. `mailLink` in `people.ts` takes the event that the relay published, gives it to the worker's own mail handler and resolver (`apps/api/internal/testutil/e2email`), and returns the address and the link. Time is moved in the throwaway Redis and MySQL (`letTimePass`, `letExportExpire`), never by a switch in the product.
   To add a journey for your module: a `*.spec.ts` file in `apps/web/e2e/real` that takes `test` and `newPerson` from `people.ts`. For a user of a customer company call `newPerson('customer', customerId)`. The step-up gives the browser a new session cookie: after it, call the API as another person. The logs of the API and the worker are in `apps/web/test-results/real-logs`.

**Files (only if you work with uploads)**
- Uploads also need the malware scanner ClamAV: `make up PROFILES=scan` (port 3310, about 1 GB of memory). Without it no upload is released.
- Uploads are off until the API **and** the worker have the same five values: copy them from the comment above `seaweedfs` in `infra/compose/docker-compose.yml` to the end of `~/.htm-medico-dev.sh`,
  one `export NAME='value'` line each, and restart both programs. Do not create the settings file again for this.

**Good to know**
- To pause: `docker compose -f infra/compose/docker-compose.yml stop`. `make down` removes the containers, and the next start has an empty database.
- Two copies or worktrees of the project on one computer share the same containers and the same database. `make down` in one stops the other.
- No email leaves your computer: the email templates exist, but there is no screen yet to set up an email provider. Invitations and password reset links do not arrive, so only the first administrator can sign in locally.
- Docker must run for `make test-integration`. Without it the tests are skipped on your computer and fail in CI.

**Always**
- Never use: `rm -rf`, `git clean`, `git reset --hard`, force push, `git commit --no-verify`, `terraform apply`.
- Never edit `reference/`, `**/gen/**`, applied migrations, `.env*`.
- Never read or paste secrets, `*.pem`, `*.key`. Use fictional data only.

## 2. How work is divided (no overlap)
- **One task = one owner = one branch.** The task list is `docs/plan/MASTER-PLAN.md` section 0.4; the P4b, P5 and P6 tasks are split further in `docs/plan/PROGRESS.md`. Status lives only there.
- **Claim before you start: push your own task branch, never `main`.** Take the first `TODO` task of your lane whose dependencies are `DONE` (a `BLOCKED` or `PARTLY DONE` row is not free; its open rest has its own row). Run `git fetch` and
  `git ls-remote --heads origin 'feat/<task-id>-*'`. If a branch is listed, the task is taken: do not touch it, pick the next. If not: `git switch --no-track -c feat/<task-id>-slug origin/integration`,
  change the task's row in PROGRESS.md to `IN PROGRESS (your-name, date)`, commit only that, `git push -u origin feat/<task-id>-slug` at once and tell the team.
  The pushed branch is the claim; the changed row reaches `integration` with your task.
- **Split by layer, not by file.** Contracts first (`contracts/**`, one person), then backend (`apps/api`), frontend (`apps/web`), tests. Two people never edit the same file at once.
  Two developers can work on the same module only after its contract is merged: one takes backend, one takes frontend against the generated client.
- **Blocked on the owner?** Mark the task `BLOCKED (reason)`, add a line under "Owner actions" in PROGRESS.md, and move to the next task. Never guess a business rule.
- **Agent roles** (`.claude/agents/`): architect (docs, ADRs, specs only), contract-owner (`contracts/**`), db-designer (migrations, queries), go-backend (production Go),
  web-frontend (`apps/web`), test-engineer (tests only), ops-infra (infra, runbooks), integration-engineer (partners, consumers), reviewer (read-only).
  Use the matching agent for the matching files; do not let one agent edit another's area.

## 3. The process for every task (do not skip steps)
1. **Spec gate (from P4):** no module code without `docs/specs/<module>.md` marked Approved by the project owner. Missing spec? Run the `write-spec` skill, then stop and ask the owner.
   P2 Identity is approved (`docs/specs/identity.md`); P2/P3 specs exist or are written in their task; P4 onward always needs approval first.
2. **Branch** from `origin/integration`: `feat/<task-id>-slug` (for example `feat/P2-02-identity-contract`). Short-lived; bring in `integration` daily with `git fetch` and
   `git merge origin/integration`. Do not rebase a branch you have pushed: that would need a force push, which is forbidden.
3. **Contract first (lane A only):** edit `contracts/openapi/*.yaml` and `contracts/events/*.json`, run `make gen gen-ts` (Go and TypeScript). Other lanes ask lane A and wait
   for the merge. Never hand-write API types or edit generated code. Every API path starts with `/v1` (partner API: `/partner/v1`; health probes have no
  prefix); `make contracts-lint` checks it.
   Every operation needs `x-permission`. Auth, contracts, migrations and infra need the OK of **one other developer** before `integration`, and **two approvers** before a major branch.
4. **Database:** use the `add-migration` skill, with a number from your module's range in `docs/plan/WORK-LANES.md`. Forward-only, never edit an applied file, no `ENUM`, ids are UUIDv7 `BINARY(16)` generated in Go, money `DECIMAL(19,4)`,
   times UTC `DATETIME(3)`. Every new list query ships with an `EXPLAIN`.
5. **Backend:** `http -> service -> domain`, a module owns its tables, other modules only call its Go interface. The backend is authoritative (validation, authz, numbering, totals).
6. **Frontend:** only generated client types; server state in TanStack Query, forms in React Hook Form + Zod, filters in the URL; text through i18n; permissions via `Can`/`usePermissions`. **UI must follow `docs/standards/ui-design.md` (design language of `reference/aed-database-144.html`)**: tokens only from `apps/web/src/styles`, shared components from `src/shared`, and compare a Playwright screenshot of your page with the reference before calling it done.
7. **Tests with the code:** unit, integration on real containers (no DB mocks), a contract test per endpoint, negative authorisation tests (wrong role, other customer, no session),
   one Playwright journey per module. Fix a bug by writing the failing test first. 80% coverage floor on services and domain.
8. **Gate:** `make verify` must exit 0. Also run `make test-integration`, `make test-contract` and `make e2e` when you touched those areas. Report real output, never "should pass".
9. **AI review (mandatory for code):** run the `review` skill. It does these steps; they are the same by hand:
   1. Stage exactly the files of the task: `git add <files>`.
   2. `scripts/review-stamp.sh --request` prints the lines that the review must contain. Give them to the reviewer with the staged changes.
   3. Fix every BLOCKER, stage again and ask for a new review, until `VERDICT: PASS`. INCOMPLETE is not a pass.
   4. Save the reviewer's full answer, unchanged, in a file outside the repository.
   5. Record the pass (the "stamp") in a command of its own: `scripts/review-stamp.sh --reviewer <name> --report <file>`.
   6. Commit in the next command.

   Rules:
   - A commit with only documentation (`docs/`, `*.md`), such as the claim of a task, needs no review and no stamp.
   - The stamp belongs to exactly the staged content. If you change anything afterwards, you need a new review.
   - Commit only what you staged: do not use `-a`, and do not name files in the commit command.
   - Never record a pass that the reviewer did not give.
   - **Hooks** are automatic checks inside Claude Code. They stop edits to `reference/`, generated code, `.env*`, key files and applied migrations, and code commits without a stamp.
     The message starts with `BLOCKED (commit-gate)` or `BLOCKED (guard-paths)` and gives the reason. Fix the cause or tell the owner; never look for a way around it. The same rules apply to commands you type yourself.
10. **Commit and merge into `integration`:** Conventional Commits, task id in the title (`feat(identity): P2-02 contracts`), small commits, update docs and `docs/plan/PROGRESS.md` in the same branch
    (status `DONE (date, evidence)`).
    1. `git fetch` and `git merge origin/integration`. Solve conflicts; a merge that changes code by hand needs a new review and stamp.
    2. `make verify` again, on the joined version. It must exit 0.
    3. **Who approves (owner decision 25/12/2026):** a normal task needs no person, only the tests and the AI review. If it changes sign-in (`internal/identity`), `contracts/**`, migrations or `infra/**`, another developer must agree first, because everybody pulls it at once and a migration cannot be corrected later. Then do not do step 4: push your branch and open a pull request to `integration`:
       `aws codecommit create-pull-request --region ap-southeast-1 --title "feat(assets): P4b-02c ..." --description "<filled template>" --targets repositoryName=HTM-Medico,sourceReference=feat/P4b-02c-slug,destinationReference=integration`
       The other developer approves this exact version and merges by fast-forward.
    4. `git push origin HEAD:integration`. If it is refused, somebody was faster: start again at 1. Never force it.
    5. Delete your branch on the server: `git push origin --delete feat/<task-id>-slug`. Tell the team when you merged a contract or a migration. From then on that migration is never edited.

    **From `integration` to `main`, `dev`, `uat` or `prod`:** only when the owner asks for it. The `promote` skill runs all checks and lets an AI agent review everything new. There, compare with the target: `make migrate-lint MIGRATE_BASE=origin/<target>` and `make events-check EVENTS_BASE=origin/<target>`. The pull request comes from a fixed copy of the reviewed commit (`promote/...`), never from `integration` itself.
    Then a pull request, one approver who is not the author (two for sign-in, contracts, migrations and infrastructure), and a fast-forward merge. Dev deploys from `main` (once the pipeline exists).
11. **Hand over cleanly:** if you stop mid-task, push the branch and write in PROGRESS.md what is done, what is next, and any decision you made.

## 4. Prompts to give Claude Code (copy and paste)
**First session, and every new task.** Put in your name and your lane:
```
You are helping me build HTM Medico, a platform for managing AEDs (defibrillators).
I am <NAME>, and I own lane <LANE> (A, B, C, D or E).

1. Read first, in this order: CLAUDE.md, docs/plan/HANDOVER.md, docs/plan/PROGRESS.md,
   my lane in docs/plan/WORK-LANES.md, docs/DEVELOPER-GUIDE.md sections 0, 2 and 3.
   If my computer is not set up yet, take me through section 1 step by step.

2. Continue my IN PROGRESS task. If I have none, take the first TODO task of my
   lane whose dependencies are DONE. Run git fetch and check that no branch for
   it exists on the server. Then create feat/<task-id>-short-name from the
   newest origin/integration, set its row in PROGRESS.md to IN PROGRESS (<NAME>, date),
   commit only that and push the branch. This claims the task.

3. Read the approved spec in docs/specs before you write code. Order: contract
   (only lane A changes contracts/**), database, backend, screens, tests.
   Screens must match reference/aed-database-144.html.

4. Work only on this task and only in the files of my lane.

5. NOT OURS: everything with AI in the product belongs to the project owner
   only. That is phase P8.5: voice AI, WhatsApp AI, AI web chat, the agent
   gateway, prompts, guardrails and the AI knowledge base. Do not plan, build
   or change any of it. If my task needs it, stop and tell me.

6. Never guess a business rule. Write the question under "Owner actions" in
   PROGRESS.md and take the next free task.

7. Done means: tests written and passing, make verify ends with "verify OK",
   the review skill ends with VERDICT: PASS, PROGRESS.md updated. Show me the
   real output, and say "not verified" for anything you did not run.
   Then commit, and bring it into the shared branch: git fetch, git merge
   origin/integration, make verify, git push origin HEAD:integration. If the
   push is refused, do these steps again. Then delete the task branch.
   Exception: if the task changes sign-in, contracts/**, migrations or infra/**,
   do not push to integration. Prepare a pull request to integration instead;
   another developer must approve it.

8. Never: push to main, dev, uat or prod, force push, rm -rf, git clean, git reset --hard,
   --no-verify, terraform apply. Never edit reference/, generated code,
   applied migrations or .env files. Never use real customer data, passwords
   or keys. If a hook says BLOCKED, fix the cause or tell me; do not work
   around it.

9. Before we stop: write what is done, what is next and what is open in
   PROGRESS.md, commit and push.

Start with step 1. Then tell me in a few lines which task you will take and why.
```

**Resume later:**
> Resume HTM Medico. Run the `resume` skill: read docs/plan/PROGRESS.md, continue my IN PROGRESS task or take the first TODO task of my lane whose dependencies are DONE and claim it by pushing my own task branch with the IN PROGRESS row (never main).
> Follow CLAUDE.md, .claude/rules and the spec gate. Do the task fully with tests, run make verify, run the reviewer on the staged tree and fix every BLOCKER until VERDICT: PASS, then commit on the task's branch
> and update PROGRESS.md. Never ask me questions the plan already answers. Record anything needing the owner under "Owner actions". Never edit reference/, generated code or applied migrations.
> Never use rm -rf, git clean, reset --hard, force push or terraform apply.

**One specific task:**
> Work on task <ID> from docs/plan/PROGRESS.md only. Claim it first by pushing the branch feat/<ID>-slug with its IN PROGRESS row (never main). Read its spec in docs/specs. The contract comes from lane A and must be merged; then database, backend, frontend, tests, as far as the task covers them. Do not touch other tasks or files outside this task's owner area.

**Review only:**
> Review the staged changes read-only against .claude/rules, docs/standards and the approved spec. Output BLOCKER and NIT lines with file:line and a fix, then `VERDICT: PASS`, `FAIL` or `INCOMPLETE`.

**Move `integration` to a major branch (only when the owner asks):**
> Use the promote skill: review everything new on integration for <main, dev, uat or prod>. Do not merge; prepare the pull request and show me the verdict and what was not verified.

**Before you stop for the day:**
> Update docs/plan/PROGRESS.md with exact status, what is done, what is next and any open question for the owner; commit it; push the branch.

## 5. What not to do (the usual time-wasters)
- Do not start a task without claiming it; do not rework a `DONE` task; do not re-decide anything recorded in an ADR, a spec decisions log or the MASTER-PLAN. Propose a change in an ADR instead.
- Do not add a dependency without a one-line justification in the PR (and an ADR if it adds a capability).
- Do not build ahead of the plan (speculative features, abstractions with one user, config for fixed values).
- Do not write a hand-made mock backend; the real API runs locally.
- Do not put personal data in logs, URLs, cache keys, search indexes, fixtures, tests or AI prompts. NRIC/FIN stays blocked until the owner's DPO decision.
- Do not work around a blocked hook or a failed guard; tell the project owner.
- Do not hide uncertainty: say "not verified" for anything you did not run.

## 6. Where things are
| Need | Place |
| --- | --- |
| What to do next, status, owner actions, decisions | `docs/plan/PROGRESS.md` |
| Full plan, phases, tasks | `docs/plan/MASTER-PLAN.md` |
| Business rules per module | `docs/specs/<module>.md` |
| Why a technical choice was made | `docs/adr/` |
| Coding standards with examples | `docs/standards/` and `.claude/rules/` |
| How to operate a component | `docs/runbooks/` |
| API contract | `contracts/openapi/`, events in `contracts/events/` |
| Procedures (new module, endpoint, migration, consumer...) | `.claude/skills/` |
| Roles and file ownership | `.claude/agents/` |
| Answers to a question | Ask in the pull request or the team channel. Business rules: "Owner actions" in `docs/plan/PROGRESS.md` |

The team channel is in Microsoft Teams or Slack; the owner sends you the link with the invitation. Never post customer data, passwords or keys there.
