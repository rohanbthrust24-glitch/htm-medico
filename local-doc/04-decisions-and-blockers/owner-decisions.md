# Decisions that need the owner or lead

Recorded in `docs/plan/PROGRESS.md` as owner action 98 (branch `feat/P5-02c-stock-codes`).
1. May the stock-code catalogue migration go before owner action 94 (which concerns receipt notes in the ledger)?
2. Cabinet type of a cabinet stock code: own list in inventory, validation by the AED module, or free text (now: text 60).
3. AED and cabinet forms: pick the stock code from the catalogue from the start, or typed text until P5-02f (Q-L12).
4. Allocation vs lanes: `WORK-LANES.md` puts inventory in lane C, customers/assets/service in lane B.
5. UI source of truth: CLAUDE.md says `reference/aed-database-144.html`; the 28/12 instructions name the `dev` UI as the
   workflow reference. The stock-code screen follows the spec and the reference (Settings), not the `dev` "Products" page.
6. Existing: owner actions 93, 94, 95, 96 (PROGRESS.md).
7. NRIC shape in the **stock-code** cell of an import (and the form): the contract says NRIC-shaped values are rejected;
   today only Description and Brand are checked, and `S1234567D` is a valid code pattern. Should codes count?
8. Step-up for imports: spec 7 names none for stock codes, the contract marks the import routes `x-step-up`. The code
   follows the contract (`stock_item.import` is sensitive). Confirm.
9. UI deviations on Settings > Stock codes (see `../03-modules/stock-code/implementation-notes.md`): own page, Status
   column and deactivate there until the Items tab exists, exact search only, no Picture column yet.
10. `docs/plan/PROGRESS.md`: my edits were reverted on 28/12/2026 (CLAUDE.md: never change `docs/`); the task rows and
   owner action 98 are kept in `progress-md-entries.md` for the lead or owner to enter.
