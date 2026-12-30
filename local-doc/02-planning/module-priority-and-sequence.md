# Module priority and sequence (decision, 28/12/2026)

Scope: Rohan's modules: Stock Code, AED Database / AED Register, Cabinets, Spare Parts. Decision taken from repository
evidence on branch `integration` (`03b106d`), without waiting for a sequence approval (instruction of 28/12/2026).
Earlier analysis: `module-dependency-and-implementation-roadmap.md`, `developer-allocation-and-stock-code-readiness-audit.md`.

## Assessment (verified in code on 28/12/2026)
| Module | Spec | Contract | Tables | Backend | Screens | Blocking gate |
| --- | --- | --- | --- | --- | --- | --- |
| Stock Code | approved (`docs/specs/inventory.md` 2, 3.1, 7, 10.3, 10.4) | 7 catalogue operations + import + event | none | none | none | action 94 (ledger notes, does not touch the catalogue); cabinet type list source |
| AED Register | approved (`aed-register.md`) | 25 paths, 11 events | none | none | none | CONTRACT-OPEN AED part, owner action 96, site lock interface (customers) |
| Cabinets | approved (same spec) | 17 paths | none | none | none | AED core (link, replace); missing cabinet events |
| Spare Parts | approved (inventory spec 3.2 to 3.9) | stock, warehouse, adjustment paths | none | none | none | Stock Code (hard), owner actions 93, 94, 95, approval routes P3-04b |
`dev` branch: available locally (`origin/dev`, `788fbfb`), mock-only; used as workflow reference (see `01-discovery/dev-frontend-implementation-audit.md`).

## Decision
1. **First: Stock Code.** Business priority (owner asked for it), no dependency on AEDs, cabinets, warehouses or the ledger
   (assets read inventory, never the reverse: aed-register S2), the only gate (action 94) is about another table, and Spare
   Parts and the cabinet stock code need it. Small enough to finish completely.
2. **Second: AED Register core** (P4b-02c migrations, P4b-02e AED part): biggest business value, on the path to service visits.
   Needs the AED contract points closed (lane A) and action 96; asks customers for a transaction-aware site lock.
3. **Third: Cabinets** (register, lifecycle, link AED, Replace AED): needs the AED core; picks cabinet stock codes from step 1.
4. **Fourth: Spare Parts** (warehouses, lots, balances, ledger, receipts, issues, adjustments, the inventory page):
   largest; needs actions 93 to 95 and P3-04b.

## Dependencies
Stock Code <- Spare Parts (hard). Stock Code <- AED, Cabinets (soft: typed code until P5-02f, Q-L12). AED core <- Cabinets
(link-aed, Replace). customers.Sites (+ lock) <- AED allocate and transfer. identity permissions <- all.

## Phases
| Phase | Content | State |
| --- | --- | --- |
| S1 | Stock Code catalogue: table, permissions, module interface, 7 routes, Settings screen, tests | done on branch, see `../05-progress/implementation-progress.md` |
| S2 | Stock-code CSV import (`/v1/inventory-imports/stock-items*`), picture purpose | next |
| A1 | AED migrations and core backend, then screens | after S2, gate: CONTRACT-OPEN AED, action 96 |
| C1 | Cabinets | after A1 |
| P1 | Warehouses, ledger, Spare Parts screens | after owner actions 93 to 95 |

## Definition of Done per module
- **Stock Code:** contract operations served with their permissions; I1 to I7 enforced on the server (duplicate without case,
  fixed code, type lock once used, derived tracking, active/inactive, never deleted); cost hidden without `stock.read_cost`;
  audit row and `inventory.item.changed` event per change; import of SAP codes; Settings screen with list, filters, KPIs,
  add, edit, deactivate, reactivate; negative authorisation and concurrency tests; screenshot compared with the reference.
- **AED Register:** spec section 11 boundaries of P4b; create, list, profile, edit, allocate (site lock), transfer, return,
  retire, components, history; numbering `AED`; events; screens as the reference; e2e journey.
- **Cabinets:** register, lifecycle, link AED (L2, L6), Replace AED, cabinet stock code required; screens; tests.
- **Spare Parts:** warehouses, lots, balances, ledger (append-only, partitioned), receive, issue, transfer, reserve,
  adjustments with approval; Items, Consumables and Stock Overview tabs; reconciliation; 200-consumer test (P5-04).
