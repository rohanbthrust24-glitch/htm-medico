# Spec: inventory
Status: Approved by the project owner, 23/12/2026 (answer given to the lead and recorded here on the lead's instruction; section 14)

Module `inventory` (P5, task P5-01). Sources: `docs/plan/MASTER-PLAN.md` ("PLAN"), `docs/requirements/EXISTING-SYSTEM-ANALYSIS.md` ("DIGEST"), `reference/aed-database-144.html` ("REF Lnnnn" = line; rules only, no sample data copied), `docs/client/htm-medico-company-profile.md` ("PROFILE"), `docs/specs/p3-approval.md` ("P3-04") and its code, `docs/specs/p3-shared-mechanics.md` ("P3-01"), `docs/specs/identity.md`, `docs/specs/customers-sites-contacts.md` ("P4a"), `docs/standards/*` ("STD").

Legend: **[DIGEST]**, **[REF]**, **[PLAN]**, **[PROFILE]**, **[P3-01]**, **[P3-04]**, **[P4a]**, **[STD]** = evidenced there. **[DEC-n]** = owner decision n (section 13.1). **[PROPOSED]** = architect design that was not put to the owner as a question; the owner may still change it. **[Q-Ln]** = point n for the lead (section 13.2); the text shows the default, not decided by the owner. A tag on a heading or table caption covers everything under it unless a line has its own tag.

The prototype is evidence of intent, not an approved requirement [DIGEST header]. Some prototype function bodies were read only in part; where that matters the text says "partly read".

## 1. Purpose and scope (in / out)
Purpose: know which stock codes exist, how many of each are held, where, in which lot and with what expiry; and prove every change with an append-only ledger [PLAN P5, §5].

In:
- Product catalogue (stock codes): one master for every module, create, edit, deactivate, reactivate, CSV import. [DIGEST §3.22; PLAN P5-02]
- Warehouses. [PLAN P5-02]
- Append-only stock ledger and guarded atomic balances. [PLAN P5-02, §8.3, §9]
- Lots and expiry for lot-tracked codes. [DIGEST §3.19; REF L4573]
- Receipt, issue, transfer and reservation operations. [DIGEST §3.19; REF L1442], limited by [DEC-2, DEC-3, DEC-5, Q-L1]
- Stock adjustments with second-person approval. [PLAN §8.7]
- Reorder levels, low-stock and expiry views. [REF L1442, L4731, L4771]
- Reconciliation job. [PLAN §8.3 "reconciliation job", §0 P5 "ledger always reconciles"]

Out (owner of the topic):
- Individual AED and cabinet units, their serials, location and history: AED register, P4b [PLAN P4b; REF L4637 "individual assets"]. Tracker and SIM units too: trackers belong to `assets` [PLAN §5], and SIMs are individual records, not stock lines [REF L8139]. The AED module owns SIM records too [DEC-6]. The agreed rule for all four is section 2.6a of `aed-register.md`.
- Composition (parts list of a stock code) and item-to-model compatibility: evidenced [DIGEST §3.22; REF L4649] but not designed here. `aed-register.md` expects the composition check from P5, so it needs its own slice after the ledger [Q-L3].
- Supplier master, purchase orders, goods receipt against an order, supplier invoice references: P5.5 [PLAN P5.5].
- Job parts, technician custody, usage on a visit, unused returns: P6 [DIGEST §3.13]. This spec supplies the ledger operations only.
- Quotations, invoices, tax, spares given under contracts or leases: P7 [PLAN P7; DIGEST §3.6, §3.10].
- Accounting valuation and SAP sync [PLAN P11; DEC-4]. Stock reports: P7.5 [PLAN].
- Stock-item documents, warranty control and minimum price: seen in the prototype [REF L4649 to L4684], not in the plan's P5 scope; not built [Q-L4].

## 2. Business rules
### Catalogue
- I1 A stock code is unique, compared without case. [REF L4685]
- I2 The code is entered exactly as the SAP item number. [REF L12107 onward, import note] SAP integration itself is deferred [PLAN P11].
- I3 Only an administrator maintains stock codes. [REF L12092; DIGEST §3.22]
- I4 Tracking method follows the type; the user does not choose it: AED, cabinet, tracker, SIM card = `serial`; standard consumable = `lot`; all other physical types = `quantity`. [REF L12087, L12091] Service items = `none` [REF L4573].
- I5 The type cannot change once the code is used. [REF L12092 `lock`, L12089 `scUsed`] "Used" includes AEDs, cabinets, trackers and SIMs; the asset module reports first use through `MarkItemUsed`, because this module never calls it. [PROPOSED] The code itself is fixed once created [REF L12094].
- I6 Selling price is in SGD and optional; blank means "not set". [DIGEST §7 "Add stock code"; REF L12471 section]
- I7 A code is `Active` or `Inactive`; never deleted. [REF L4626, L4704; no delete function seen] Only active codes can be picked for an adjustment [REF L4879]; extended to receipts [PROPOSED]. Issue, transfer and decreasing adjustment of remaining stock stay possible after deactivation, otherwise it would be stranded [Q-L5].

### Warehouses
- W1 Many warehouses are supported by the model [PLAN "warehouses"; REF L1449]. The later prototype version works with one main stockroom and hides transfers [REF L8482, L8511; DIGEST §3.19]. HTM starts with one main stockroom plus quarantine and returns locations; more can be added later without a code change. [DEC-5]
- W2 Stock outside the main or secondary stockrooms is not offered for reservation or issue. [REF L8504 states this for all stock outside the Main Stockroom; the extension to "secondary" is PROPOSED]
- W3 A warehouse holding stock, reservations or a pending adjustment cannot be deactivated. [PROPOSED] The check covers quantity stock only. The screen also asks the asset API how many units are stored there and warns.
- W4 The asset module uses this warehouse list for the storage location of units; SIMs only in main or secondary. [REF L8048] A returned AED goes to the Main Stockroom marked Inspection Required [REF L12859]; the quarantine and returns locations here are for quantity parts.

### Ledger and balances
- L1 Every quantity change writes ledger rows and the balance in one transaction; there is no other way to change a balance. [PLAN §3 append-only, §8.3; STD database-design]
- L2 Ledger rows are never updated or deleted; a mistake is corrected by a new entry. [PLAN §3; DIGEST §3.13 "corrections by reversal"]
- L3 Posting is all-or-nothing across all lines of a document. [DIGEST §3.19; REF L8530]
- L4 On hand and reserved are never negative, and reserved never exceeds on hand. [PLAN P5 "never oversell"; database CHECK is PROPOSED]
- L5 Available = on hand minus reserved, over usable stock only. [REF L1442, L4727] Usable excludes expired lots and quarantine [REF L4724, L4725, partly read].
- L6 A request above available is refused with the available and requested figures; no partial posting. [REF L4749, L4755]
- L7 Quantities are whole numbers of the item's unit of measure, at least 1 per line. [REF L8557; fractional units are not evidenced]
- L8 Reservations change reserved, not on hand. [REF L1442, L4755]

### Lots, expiry, serials
- T1 A lot-tracked line needs a lot number. [REF L4735]
- T2 An expiry-controlled item needs an expiry date. [REF L4735] Every standard consumable is lot and expiry tracked [REF L11958; L12087].
- T3 One lot number per stock code has one expiry date; a receipt with a different date is refused. [REF L12046, for lots still in stock; extended to used-up lots, PROPOSED]
- T4 First expiry, first out is recommended; taking a later lot needs a recorded reason. The reason is asked when the stock is taken. [REF L4863, L4982; DIGEST §3.19; DEC-16] Expired stock cannot be received, issued or reserved, and nobody can override this. [L5; DEC-8, DEC-13] It can only be moved to quarantine, and leaves only through an approved write-off. [DEC-12]
- T5 Expiry is a calendar date judged in Singapore time; a lot is usable through its expiry date. [REF `expDays<0` = expired, L4724; the time zone is PROPOSED]
- T6 `serial` codes have no quantity balance in this module. By I4 they are only AEDs, cabinets, trackers and SIMs, each an individual record elsewhere. There is no serial table and no ledger row for them here. [DEC-6] Adding or writing off a unit therefore does not go through the stock-adjustment approval. The prototype did keep serial stock lines [REF L4573, L4735], so this is a deliberate simplification.
- T7 A serial unit leaves available stock when the asset module links or allocates it, and returns the same way. Nothing is posted here. [REF L8174, L1905; `aed-register.md` S3] A quantity part leaves stock only when it is issued: in P6 on a service visit. Recording a part change on an AED does not deduct stock. [REF L11420, L11563, L8383]
- T8 Receive, Issue, Transfer, Reserve and Adjust refuse serial codes (`ITEM_NOT_STOCKED`). The prototype receives trackers through Receive stock [REF L8143]; here a tracker is registered in the asset module instead. [follows T6]

### Adjustments
- A1 Every stock adjustment, whatever its value, needs approval by one second person, a manager or an administrator, who is not the requester. [DEC-1; PLAN §8.7; P3-04] The prototype's typed "Approved by" name [REF L4879] is replaced by this.
- A2 Amount sent for approval = sum over lines of `ABS(quantity change) x unit cost`; absolute, so a gain cannot hide a loss. [PROPOSED; value threshold from PLAN §8.7]
- A3 **Fail closed.** The approval service returns `ErrNotRequired` both when no policy exists and when no rule matches [P3-04 code, `service.go` L309, L316]. For this module neither may post unapproved: a missing policy returns 409 `APPROVAL_POLICY_MISSING`, no matching rule returns 409 `APPROVAL_RULE_MISSING`. Policy: one rule, value >= 0, one approver. [DEC-1]
- A4 Stock value and approval value use one standard cost per stock code, kept by the administrator and copied to each movement. A line without a cost is refused with `ITEM_COST_MISSING`. [DEC-4]
- A5 Reasons: physical count, correction, damage, loss, expired, found stock, opening balance. [DIGEST §7 "Adjust stock"; expired: DEC-20] The code also offers "Other" [REF L4879]; left out because it weakens the control [Q-L7]. Damage, loss and expired only decrease; found stock and opening balance only increase [PROPOSED].
- A6 The user enters the new quantity; the screen shows before and after. [REF L4754, L4880] The server stores the **change** and posts the change, not the new total, because stock may move while approval is pending. [PROPOSED]
- A7 Nothing moves until approval. [PLAN §8.7] A decrease cannot take reserved stock; release it first [L4; PROPOSED].
- A8 Write-off, lost and damaged are offered as plain "issue" reasons in the prototype, with no approval [REF L4872]. That would bypass A1, so they exist only as adjustments. Plain issue is only for internal use and sample. [DEC-2]
- A9 Opening stock: a physical count at go-live, in the last days before the system goes live, then one approved opening-balance import per warehouse. [DEC-7] After one import is approved, another for that warehouse is refused; a rejected file may be corrected and loaded again. [DEC-14] Expired items are left out of the count, and the import refuses expired rows. [DEC-18] From the count until the import is posted, no other stock movement is entered for that warehouse. [PROPOSED]

### Receipts
- C1 In P5 staff may receive stock without a purchase order, with supplier and reference. From P5.5 a purchase order is required. [DEC-3] Supplier and reference (for example the delivery note number) are required on every receipt. [DEC-25]
- C2 "Received by" is always the signed-in user: the server sets it and nobody can change it. Another person who took the delivery can be named in the notes, which keep the NRIC/FIN check. [DEC-26]

## 3. Entities, fields, statuses and transitions
Common columns on mutable rows: `id` UUIDv7, `createdAt`, `updatedAt`, `createdBy`, `version` [STD]. Lengths are [PROPOSED] unless noted.

### 3.1 Stock item (stock code)
| Field | Type, limit | Required | Evidence |
|---|---|---|---|
| stockCode | text 2 to 40: letters, digits, single spaces, `-`, `.`, `_`, `/`; starts and ends with a letter or digit; unique without case | yes | REF L12094, L12101 |
| description | text 120 | yes | REF L12096 |
| itemType | code, list below | yes | DIGEST §7; DEC-9 |
| tracking | `serial`, `lot`, `quantity`, `none`; derived (I4), read-only | system | REF L12087, L4573 |
| brand | text 60 | no | REF L12097 |
| cabinetType | value from the cabinet type list | no, cabinet codes only | DIGEST §7; REF L13443 |
| unitOfMeasure | text 20, default `Unit` | yes | REF L4685, `pwBlank` |
| sellingPrice | DECIMAL(19,4) SGD, >= 0 | no | DIGEST §7; STD money |
| unitCost | DECIMAL(19,4) SGD, >= 0 | no; needed for A2 and A4 | standard cost, administrator only [DEC-4]; REF L1445 "on hand x unit cost" |
| expiryAlertDays | integer 1 to 365, default 60 | lot items | REF L4660, `pwBlank`; for stock on the shelf. The 90 days in `aed-register.md` P5 is a different figure, for parts fitted in an AED |
| pictureFileId | file id (P3-02) | no | DIGEST §3.22 |
| status | `active`, `inactive` | system | REF L4626 |
| deactivatedAt, By, reason | time, user id, text 200 | on deactivation | REF L4659 |

Item types [DEC-9; merged from REF L4568 and L12083 `SC_TYPES`]: `aed`, `cabinet`, `tracker`, `sim_card`, `consumable`, `spare_part`, `signage`, `accessory`, `service_item`, `other`. Trainers, manikins, first-aid boxes, stretchers and PPE use `other`, tracked by quantity. [DEC-9]

Transitions: active to inactive (reason) and back [REF L4704, L4705].

### 3.2 Warehouse
| Field | Type, limit | Required | Evidence |
|---|---|---|---|
| code | text 20, unique | yes | REF L1449 |
| name | text 100 | yes | REF L1449 |
| type | `main`, `secondary`, `quarantine`, `returns` | yes | REF `LTYPES`; `technician` deferred to P6, `other` left out [Q-L8] |
| address | text 200 | no | REF L1449 |
| responsibleUserId | staff user id | no | REF "PIC"; an id, not a typed name or phone, to avoid new personal data [PROPOSED] |
| status | `active`, `inactive` | system | REF `LOCS.status`; W3; an administrator may reopen it with a reason [DEC-15] |

Exactly one active `main` warehouse [REF L8443 onward; DEC-5].

### 3.3 Lot
| Field | Type, limit | Required | Evidence |
|---|---|---|---|
| itemId | stock item, tracking `lot` | yes | REF L4573 |
| lotNo | text 40, unique per item without case | yes | REF L12035, L12046; T3 |
| expiryDate | DATE | yes | DIGEST §7 "Add stock" |
| manufactureDate | DATE, before expiry | no | REF L4573, L4739 |

Correcting a wrong expiry date: administrator, mandatory reason, audited [Q-L6]; only until the recorded date has passed, after that nobody can change it [DEC-19].

### 3.4 Balance (one row per item, warehouse and lot)
Identity: quantity item = item + location; lot item = item + location + lot [REF, "Stock identity" comment above `LTYPES`]. Fields: onHand, reserved, version (increases by one per ledger row). Derived on read: available (L5), value = on hand x unit cost [REF L1445].

Stock status is derived, never stored [REF L4731]: available <= 0 `out_of_stock`; else available <= reorder level `low_stock`; else available > maximum `overstock`; else `in_stock`. It is judged per stockroom where that stockroom has its own minimum level, otherwise on the item's total. [DEC-22]

### 3.5 Stock transaction (header) and ledger row (line)
| Header field | Type | Required | Evidence |
|---|---|---|---|
| transactionNo | `RCV-26-0001` style, prefix per type, yearly | system | REF `nextTx` |
| type | table 3.6 | yes | REF `TXC` |
| reasonCode | code per type | issue, adjustment | DIGEST §7; REF L4872 |
| reference | text 100 | receipt | DIGEST §7 "Receipt reference"; DEC-25 |
| supplierName, purchaseOrderRef, deliveryOrderNo | text 100 each | supplier required on every receipt | DIGEST §7 "Receive stock"; DEC-25; P5.5 replaces the text supplier with a supplier id |
| effectiveDate | DATE, not in the future | receipt | DIGEST §7 "Receipt date" |
| notes | text 200, no personal data; on a receipt the person who took the delivery may be named [DEC-26] | no | DIGEST §7 |
| sourceType, sourceId, sourceKey | what caused it, unique key | yes | PROPOSED (idempotency) |
| reversesTransactionId | id | reversals | DIGEST §3.13 |
| performedBy, createdAt | user id or system, UTC; on a receipt this is "received by" [DEC-26] | system | REF L8509 |

| Line field | Type | Evidence |
|---|---|---|
| itemId, warehouseId, lotId, balanceId | ids | REF L8509 |
| onHandDelta, reservedDelta | signed integer, not both zero | PROPOSED form of L1, L8 |
| onHandAfter, reservedAfter, balanceVersion | integer | PROPOSED, for reconciliation |
| unitCostSnapshot | DECIMAL(19,4); empty when the code has no cost yet | DEC-4 |
| fefoOverrideReason | text 200 | REF L4982 |

### 3.6 Ledger movement types
| Type | On hand | Reserved | Posted by | Evidence |
|---|---|---|---|---|
| `receipt` | + | 0 | P5 manual receipt; from P5.5 only the goods receipt [DEC-3] | REF `nextTx`; PLAN P5.5 |
| `issue` | - | 0 | P5, reasons `internal_use`, `sample` [DEC-2] | REF L4872 |
| `transfer` | - at source, + at destination | 0 | P5 | REF L4743 |
| `adjustment` | + or - | 0 | P5, after approval only | REF L4752; PLAN §8.7 |
| `reservation` | 0 | + | P5 Reserve stock dialog; Go interface for P6 | REF L4755, L4886 |
| `reservation_release` | 0 | - | P5 Release action; Go interface for P6 | REF L4757, L4849 |
| `job_issue`, `consumption`, `job_return` | defined by P6 | defined by P6 | P6; names reserved, not built | REF L8508 |

Transfers complete at once [DEC-5]; the prototype's in-transit state is not built [REF L4747].

### 3.7 Stock adjustment
Header: adjustmentNo (`ADJ-26-0001` [REF `nextTx`]), warehouseId, reasonCode (A5), notes (text 200), requestedBy, approvalRequestId, totalValue, status, postErrorCode, transactionId. Lines (1 to 200 [PROPOSED]; an opening count up to 5,000 [PROPOSED], DEC-23): itemId, lotId, onHandAtRequest, newQuantity, quantityDelta (not zero), unitCostSnapshot. A new lot may be created by an opening-balance or found-stock line (lot number and expiry required).

| Status | Meaning | Next |
|---|---|---|
| `pending_approval` | saved, waiting for the second person | approved, rejected, cancelled, expired |
| `approved` | approved, not yet posted | posted, cancelled |
| `posted` | ledger written; final | none |
| `rejected`, `cancelled`, `expired` | final, no stock effect | none |

The states mirror the approval service (pending, approved, rejected, cancelled, expired) [P3-04]; `posted` is added because posting follows approval asynchronously [PROPOSED]. If posting fails (for example the stock was issued meanwhile), the adjustment stays `approved` with `postErrorCode`; staff retry or cancel it. No draft state and no edit after submit [PROPOSED].

### 3.8 Reorder level
itemId, warehouseId (optional: empty = all), minimum, reorder, maximum (optional): integers, minimum <= reorder <= maximum. The warehouse-specific row wins over the general one. [REF L4771, `levelOf`; the ordering check is PROPOSED]

### 3.9 Reservation
Fields [REF L4849, L4885, L4886]: reservationNo, itemId, warehouseId, lotId (lot items), quantity, reservedFor (`job`, `project`, `customer`, `internal`, `other`), reference (text 100, a record number, never a person's name), requiredDate, expiresOn, notes (text 200). Statuses seen: `active`, `released` [REF L4755, L4757]. Release records who, when and a reason [REF L4757]. A partial release is not evidenced and not built. How a reservation ends when P6 uses the stock is defined by P6. What happens when `expiresOn` passes was not found: [Q-L1].

## 4. Data model and queries
[PROPOSED design following STD database-design and PLAN §8.3]

### 4.1 Tables
No foreign keys to other modules' tables; none on the ledger [PLAN §8.3]. Migration number range: to be reserved by the lead in `WORK-LANES.md` (0400 to 0411 are used by customers).

- `stock_items`: `code_key` (lowercase code). `uq_items_code(code_key)`, `ix_items_list(status, code_key, id)`, `ix_items_type(status, item_type, code_key, id)`.
- `warehouses`: `uq_wh_code(code)`; generated `main_marker` with `uq_wh_main(main_marker)`, so one active main.
- `stock_lots`: `uq_lots(item_id, lot_no)`, `ix_lots_expiry(expiry_date, id)`.
- `stock_balances`: `lot_id NULL`, generated `lot_key` (zero bytes when no lot); `uq_bal(item_id, warehouse_id, lot_key)`, `ix_bal_wh(warehouse_id, item_id, id)`, `ix_bal_lot(lot_id)`. `CHECK (on_hand >= 0)`, `CHECK (reserved >= 0)`, `CHECK (reserved <= on_hand)`. Quantities signed INT.
- `stock_transactions`: insert-only, not partitioned (low volume, and it needs global unique keys). `uq_txn_no(transaction_no)`, `uq_txn_source(source_key)`, `ix_txn_created(created_at, id)`, `ix_txn_type(type, created_at, id)`.
- `stock_ledger`: insert-only, **monthly `RANGE COLUMNS(created_at)` partitions**, PK `(id, created_at)`, three future months kept by the partition job, same pattern as `audit_log` [STD]. `created_at` equals the header's, so header-to-line reads prune partitions. Indexes: `ix_led_txn(transaction_id)`, `ix_led_balance(balance_id, balance_version)`, `ix_led_item(item_id, created_at, id)`, `ix_led_wh(warehouse_id, created_at, id)`. Application grants: SELECT and INSERT only [PLAN §3]. Kept forever in MySQL [PLAN §9].
- `stock_adjustments`: `uq_adj_no`, `ix_adj_status(status, created_at, id)`, `ix_adj_created(created_at, id)`. `stock_adjustment_lines`: `ix_adjl_adj(adjustment_id)`, `ix_adjl_item(item_id)`.
- `stock_reservations`: `uq_rsv_no(reservation_no)`, `ix_rsv_status(status, created_at, id)`, `ix_rsv_balance(balance_id, status)`. Release is `UPDATE ... WHERE id = ? AND status = 'active'`, in the same transaction as the ledger row.
- `stock_levels`: generated `warehouse_key`; `uq_lvl(item_id, warehouse_key)`.
- `stock_reconciliation_checkpoints`: insert-only; `uq_ckpt(balance_id, balance_version)`.
- `inventory_imports`, `inventory_import_errors`: as the P4a import tables.

### 4.2 Queries and expected plans
Assumed volume, to be confirmed: 10^3 items, 10^4 balances, up to 10^6 ledger rows a year. All lists use keyset pagination in the expanded OR form [P3-01] and `LIMIT`. EXPLAIN output goes in the P5-02 PR; none has been run yet.

| # | Query | Index | Expected |
|---|---|---|---|
| N1 | Items list by code, status, optional type | `ix_items_list` / `ix_items_type` | range, no sort |
| N2 | Item by id or code | PK / `uq_items_code` | const |
| N3 | Balances of a page of items (<= 100 ids) | `uq_bal` prefix | range per id |
| N4 | Balances of a warehouse, keyset | `ix_bal_wh` | range, no sort |
| N5 | Lots of an item with stock, earliest expiry first | `uq_lots` prefix, join `uq_bal` | small sort allowed (few lots per item) |
| N6 | Lots expiring before a date, keyset | `ix_lots_expiry`, join `ix_bal_lot` | range, no sort |
| N7 | Guarded balance update | PK | one row |
| N8 | Transactions by date, optional type | `ix_txn_created` / `ix_txn_type` | reverse range, no sort |
| N9 | Lines of a page of transactions, with their `created_at` range | `ix_led_txn` | ref, pruned |
| N10 | Ledger of an item or warehouse, date range required (default 90 days) | `ix_led_item` / `ix_led_wh` | range, pruned |
| N11 | Adjustments by status or date | `ix_adj_status` / `ix_adj_created` | range, no sort |
| N12 | Reconciliation: ledger sums after a checkpoint | `ix_led_balance` | range per balance |
| N14 | Reservations by status, newest first | `ix_rsv_status` | reverse range, no sort |
| N13 | Low-stock list and KPI counts | `stock_levels` joined to balances aggregated per item | bounded by items; replica; measure before adding a summary table |

Free-text item search uses Meilisearch (code, description, brand, type only) [PLAN §10.7 pattern, as P4a]. Lists read the replica; reads after a write and all guards use the primary [STD].

## 5. API endpoints
[PROPOSED contract] camelCase, UUID ids, RFC 9457 errors with stable `code`, `ETag`/`If-Match` on PATCH (409 `VERSION_CONFLICT`), lists `{items,nextCursor}`, max 100 [STD; as P4a]. All staff audience. Every POST that changes stock requires `Idempotency-Key` [PLAN §9]. Codes in capitals are short names for this document; the contract writes them in the approved lowercase dotted style, for example `stock.insufficient` [P4a]. A missing step-up is 401 `auth.step_up_required`.

| Endpoint | Permission | Notes |
|---|---|---|
| `GET /v1/stock-items`, `GET /v1/stock-items/{id}` | `stock_item.read` | `unitCost` only with `stock.read_cost` |
| `POST /v1/stock-items`, `PATCH /v1/stock-items/{id}` | `stock_item.create`, `stock_item.update` | 409 `DUPLICATE_STOCK_CODE`, `ITEM_IN_USE` (I5) |
| `POST /v1/stock-items/{id}/deactivate`, `/reactivate` | `stock_item.deactivate` | reason on deactivate |
| `GET /v1/stock-items/{id}/lots` | `stock.read` | earliest expiry first, marks the recommended lot |
| `PATCH /v1/stock-lots/{id}` | `stock_lot.update` | expiry correction, reason; refused once the recorded date has passed [DEC-19] |
| `GET /v1/warehouses`, `GET /v1/warehouses/{id}` | `warehouse.read` | |
| `POST /v1/warehouses`, `PATCH /v1/warehouses/{id}`, `POST .../deactivate`, `/reactivate` | `warehouse.manage` | 409 `WAREHOUSE_NOT_EMPTY`; reason on reactivate [DEC-15] |
| `GET /v1/stock-balances`, `GET /v1/stock-balances/summary` | `stock.read` | filters: item, type, warehouse, stock status, expiry |
| `PUT /v1/stock-items/{id}/levels` | `stock_level.update` | |
| `GET /v1/stock-transactions`, `GET /v1/stock-transactions/{id}` | `stock.read` | date range, type, item, warehouse |
| `POST /v1/stock-receipts` | `stock.receive` | 409 `LOT_EXPIRY_MISMATCH`; 422 `ITEM_NOT_STOCKED` for `serial` and `none` items; expired items are refused [DEC-13] |
| `POST /v1/stock-issues` | `stock.issue` | 409 `INSUFFICIENT_STOCK` with available and requested; 409 `LOT_EXPIRED`; 422 `FEFO_REASON_REQUIRED` |
| `POST /v1/stock-transfers` | `stock.transfer`; out of quarantine `stock.release_quarantine` | errors as issue, but expired stock may go to quarantine [DEC-12]; release from quarantine needs a reason and stock that has not expired [DEC-17]; it may also go straight to the returns location [DEC-24] |
| `GET /v1/stock-reservations` | `stock.read` | filter by status |
| `POST /v1/stock-reservations`, `POST /v1/stock-reservations/{id}/release` | `stock.reserve` | 409 `INSUFFICIENT_STOCK`; 409 `RESERVATION_NOT_ACTIVE`; reason on release |
| `GET /v1/stock-adjustments`, `GET /v1/stock-adjustments/{id}` | `stock_adjustment.read` | |
| `POST /v1/stock-adjustments` | `stock_adjustment.create` | A3, A4 errors |
| `POST /v1/stock-adjustments/{id}/cancel` | `stock_adjustment.create` | requester only while pending [P3-04]; any holder while approved but unposted |
| `POST /v1/stock-adjustments/{id}/retry-posting` | `stock_adjustment.create` | only `approved` with an error |
| `POST /v1/inventory-imports`, `GET .../{id}`, `POST .../{id}/commit` | `stock_item.import` or `stock_adjustment.create`, by kind | section 5.1 |
| `GET /v1/stock-balances/export`, `GET /v1/stock-transactions/export` | `stock.export` (step-up) | worker job |

Approve and reject go through the shared approvals API. **Dependency:** P3-04 has no HTTP routes yet; P5-03 cannot finish the approval journey without them.

Go interface for other modules (`module.go`), run in the caller's database transaction, so that stock, visit and AED record change together or not at all [REF L8230 to L8239 "one transaction"; PLAN principle 3; PROPOSED]: `ItemsByID`, `MarkItemUsed`, `Reserve`, `Release`, `Issue`, `PostReceipt`, `Reverse`. The last five work on quantity items only. Each call takes a `sourceKey`; repeating it returns the first result.

### 5.1 Import and export
- Stock codes CSV: Stock Code*, Description*, Type*, Brand, Selling price, and Unit cost (optional; [PROPOSED], needed because A4 refuses opening stock without a cost); the SAP header aliases "Item No." and "Item Description" are accepted. [REF L12107 section, L12471 section] Existing codes are skipped, not changed [DIGEST §4]; the later prototype also fills a price on an existing code [REF v115 comment], not adopted by default [Q-L9].
- Opening stock CSV: Stock Code*, Lot, Expiry, Quantity*, for one warehouse; lot and expiry required for lot items. [REF L12049] It creates **one adjustment** with reason opening balance, so it needs approval and a repeated file cannot double stock. [DEC-7, DEC-11 U-6] The limit of 200 lines does not apply to it: the whole count is one adjustment and one approval. [DEC-23] A file may have up to 5,000 lines [PROPOSED].
- Dry run first, then commit; row errors with codes; 5 MB, 5000 rows, UTF-8, formula characters neutralised on export, NRIC-shaped values rejected. [P4a section 5 pattern]
- Export: balances and transactions as CSV with the current filters [DIGEST §3.19, "real exports" §4; REF L1460]; cost columns only with `stock.read_cost`; private S3 object, 15-minute link, audited [P4a pattern].

## 6. Events produced and consumed
Outbox, same transaction as the change [PLAN §3]. Payloads carry ids, codes, quantities and no personal data. Names are [PROPOSED]; lane A owns the schemas.

| Produced | When | Expected consumer |
|---|---|---|
| `inventory.item.changed.v1` | create, edit, status | search indexer |
| `inventory.movement.posted.v1` | each transaction (id, type, source, lines) | P6, P5.5, reports |
| `inventory.adjustment.status_changed.v1` | each status change | notification inbox |
| `inventory.reconciliation.drift_found.v1` | drift | operations alert |

Low-stock and expiry notifications are not emitted: no source says who receives them [DIGEST §8 item 8; Q-L10].

Consumed: `approval.approved.v1` and `approval.rejected.v1` with `document_type = stock_adjustment` [P3-04]. P3-04 proposes no event for cancelled or expired requests, so a 5-minute sweep job compares pending adjustments with `approval.Get` [PROPOSED]; an `approval.expired.v1` event would be cleaner (lane B). No asset event is consumed: serial units are not stock here, and P6 posts part usage through the Go interface.

## 7. Permissions and row scoping
Names follow the identity catalogue (`resource.action`). They replace the four placeholders there (`inventory.read`, `inventory.adjust`, `inventory.transfer`, `inventory.approve_adjustment`); lane A updates the catalogue. The role table is decided. [DEC-10] It agrees with I3 (stock codes are administrator only) and identity DEC-30 (manager reads and approves, no create or update).

| Permission | administrator | office_staff | technician | auditor | manager | customer |
|---|---|---|---|---|---|---|
| stock_item.read, warehouse.read, stock.read, stock_adjustment.read | yes | yes | no | yes | yes | no |
| stock.read_cost | yes | no | no | yes | yes | no |
| stock_item.create / update / deactivate / import | yes | no | no | no | no | no |
| warehouse.manage, stock_lot.update, stock.release_quarantine [DEC-17] | yes | no | no | no | no | no |
| stock_level.update | yes | yes | no | no | no | no |
| stock.receive, stock.issue, stock.transfer, stock.reserve | yes | yes | no | no | no | no |
| stock_adjustment.create | yes | yes | no | no | no | no |
| approval.stock_adjustment.approve | yes | no | no | no | yes | no |
| stock.export (step-up) | yes | no | no | no | no | no |

- The requester can never approve, even with the permission [PLAN §8.7; P3-04]. With one administrator and no manager, that administrator's adjustments cannot be approved: at least two approvers are needed at go-live.
- Scope is `all` for staff. Technicians get no access until P6 defines scope `assigned` [as P4a DEC-23]. Customers have no access. [DEC-10]
- Cost is hidden from office staff [DEC-10]: `unitCost`, `unitCostSnapshot`, adjustment `totalValue` and inventory value are left out of every response, screen and export without `stock.read_cost`.

## 8. PDPA
- No customer or contact data in this module. Personal data is limited to staff user ids (performed by, requested by, responsible user) and names resolved through identity at read time [PROPOSED].
- Free text (notes, reasons, references) carries a "no personal data" hint (exception: the notes of a receipt may name the person who took the delivery [DEC-26]), rejects NRIC/FIN-shaped values, and is excluded from logs, events and search [P4a X2 pattern].
- Erasure: identity anonymises the user; the ledger keeps the id [PLAN §8.5 "ledgers keep amounts and references"].
- Retention: ledger and transactions forever [PLAN §9]; import files deleted at commit or after 24 hours [P4a pattern]. `pdpa-data-inventory.md` has no inventory row; its owner should add one.
- Audit entries: every catalogue, warehouse, level and lot change (before and after), every posting, every adjustment step, imports, exports, and denied approval attempts [PLAN §3 audit].

## 9. Concurrency and performance
[PLAN §8.3, §9 for guards, ordering, isolation; detail PROPOSED]
1. Decrease or reserve: `UPDATE stock_balances SET on_hand = on_hand - ?, version = version + 1 WHERE id = ? AND on_hand - reserved >= ?`. Zero rows affected = `INSUFFICIENT_STOCK`, whole transaction rolled back. No check-then-act.
2. The row stays locked; the new values are read in the same transaction and written to the ledger row as `*After` and `balanceVersion`.
3. Multi-line documents lock balances in ascending `balance_id`; transactions are READ COMMITTED, short, with bounded deadlock retry and no network calls.
4. The first balance row for a new item, warehouse and lot is created with an insert that ignores the duplicate key, then updated as in 1.
5. Numbers come from `NextFast` before the transaction: gaps are acceptable, and one number row must not serialise all consumers [P3-01]. New sequence types: `RCV`, `ISS`, `TRF`, `ADJ`, `RSV` (the `RSV` prefix is PROPOSED).
6. Double posting is stopped twice: `Idempotency-Key` at HTTP and `uq_txn_source` in the database. For an adjustment, `sourceKey` is its id, so a redelivered approval event posts once.
7. Submitting an adjustment uses two transactions (save, then approval `Submit`, which opens its own). The sweep job resubmits any adjustment without an approval request; the approval service allows one open request per document [P3-04].
8. Expiry (T5) is checked in the posting transaction, not only on screen.

Budgets, p95 server time [PROPOSED; plan target for lists is under 300 ms, R1-01]: lists 200 ms, detail 100 ms, single-line posting 150 ms uncontended, 200 simultaneous consumers of one balance all answered within 5 s.

### 9.1 Reconciliation job
[PLAN requires it; method PROPOSED] Nightly on the replica, in one consistent snapshot per batch of 500 balances:
- `on_hand` and `reserved` equal the last checkpoint plus the ledger sums since then;
- the last ledger row's `*After` values and `balanceVersion` equal the balance, and versions have no gaps;
- every adjustment in `posted` has exactly one transaction.

A clean balance gets a new checkpoint. Once a month the job ignores checkpoints and sums the full history. On drift: event, alert, no checkpoint, and **no automatic repair**. An adjustment cannot repair drift, because it changes ledger and balance equally; the repair is an owner-approved runbook step that rebuilds the balance from the ledger.

## 10. UI screens and states
`reference/aed-database-144.html` is the source of truth for screens and flows [owner rule 22/12/2026, CLAUDE.md]. The reference patches itself: a later version of a function replaces an earlier one, and the **last** version is followed here. The approved differences are listed in 10.9; any further one needs the owner's approval first; accessibility and security fixes need no approval [CLAUDE.md]. Labels below are the reference's own. Some render functions were read only in part, so the screenshot comparison at build time decides any remaining detail.

Tokens and shared components only [STD ui-design]. Every screen has loading, empty, error and forbidden states. Actions the user lacks permission for are hidden, and the API still enforces them.

### 10.1 Navigation
Sidebar group **Inventory** has one entry, **Spare Parts & Consumables**, with a count. The page has a segmented button bar: **Items · SIM Cards · Trackers · Consumables & accessories · Stock Overview**. [DIGEST §2.1; REF L8467, L12009] Warehouses and Stock Transactions are not in the menu; in the reference their addresses lead to Stock Overview and Items [DIGEST §2; REF L13362]. Here Stock Transactions opens from Stock Overview > More [U-4]. Stock codes are maintained in **Administration > Settings**, visible to administrators only [DIGEST §3.22].

SIM Cards and Trackers list individual units; their content, data and permissions are in `aed-register.md` 12.7a. The primary button follows the tab: Add stock code (Items, administrator only), Add SIM card, Add tracker, Add stock (Consumables & accessories). [REF L12011]

### 10.2 Items tab
- Header "Spare Parts & Consumables"; actions Import, Export, Add stock code. [REF L4637, L12011]
- KPI cards, clickable as filters: Total items, AED models, Cabinet models, Spare parts, Consumables, Expiry controlled, Inactive. [REF L4638]
- Filters: Item type, Brand, Tracking method, Status, Expiry controlled. Category, Compatible AED and Supplier come later [DEC-21]. Quick filters: Expiry controlled, Serial tracked, Lot / batch tracked, Model-specific. [REF L4626, L4627]
- Columns: Stock code / SKU, Description, Item type, Unit of measure, Tracking method, Available quantity, Expiry alerts, Compatible with, Status, row menu. [REF L4643]
- Row click opens the item page on its Stock tab. [REF L4645] Row menu: Open profile, Edit item, Duplicate, Deactivate or Reactivate. [REF L4647]

### 10.3 Add / Edit stock code (the final item form)
For an administrator, "Add stock code" and "Edit item" open the one stock-code form [REF L12133]. The earlier multi-step item wizard and category form are superseded and not built. One modal, in this order [REF L12093 to L12101, L12491 to L12497]:

| Field | Behaviour |
|---|---|
| Stock code * | max 40; "Exactly as in SAP"; "Fixed once created" |
| Type * | sets the tracking, shown as a hint; disabled once the code is in use |
| Description * | max 120 |
| Brand | max 60, optional |
| Selling price (SGD) | before GST; blank = not set; the price a quotation line starts with |
| Unit cost (SGD) | standard cost; blank = not set [U-5, DEC-4] |
| Picture | Choose picture, Remove; JPG or PNG |
| Cabinet type | cabinet codes only [REF L13443; DIGEST §7] |

Buttons: Save stock code (add), Save changes (edit). Errors appear inside the form, beside the field.

### 10.4 Settings, Stock codes card
Title "Stock codes" with its one-line description; buttons Upload stock codes and Add stock code; type filter, search box (stock code, description, type or brand) and count; columns Picture, Stock code, Description, Type, Tracked by, Brand, Selling price, Edit. [REF L12119, L12120, L12504] Upload pictures and Upload compositions also exist [DIGEST §3.22]; pictures match by file name = stock code. The "Other lists" card on the same page belongs to other modules.

### 10.5 Item page
- Head with the item name and actions Edit item, Duplicate, Deactivate or Reactivate; a strip of six small cards; tabs Overview, Stock, Compatibility, Lifecycle, Commercial, Documents, Activity. [REF L1434 to L1438, L4649, L4653] P5 shows Overview, Stock, Commercial and Activity only. [U-7]
- **Stock tab** [REF L8676 to L8682]: card "Main Stockroom" (On hand, Reserved, Available, then Stock status, Issued to jobs, Expiring / expired lines, Inventory value, Reorder levels; buttons Receive, Reserve, Stock Overview); card "Issued to jobs"; table "Lots / batches" with Lot, Expiry, On hand, Reserved, Available, Issued to jobs, Status, View. A `none` item shows "Not stock tracked".
- Lot detail opens as a dialog from the lot link. [REF L4846]

### 10.6 Consumables & accessories tab
- Segments All, Expiring within 90 days (count), Expired (count); search; "n of m lines"; buttons Upload — on AEDs (AED register, P4b), Upload — stock, Add stock. [REF L12005]
- Columns: Stock code, Description, Type, Lot, Shelf life / expiry, Quantity, Supplier, Received, Location. Sorted by earliest expiry. [REF L12006, L12007]
- **Add stock** dialog, in order [REF L12031 to L12041]: Type (narrows the codes), Stock code *, Description (read-only, with a tracking hint), Lot * and Shelf life / expiry * (lot items only), Quantity * (whole number, at least 1), Received date * (not in the future), Supplier *, Receipt reference * (both required, the reference field is added [DEC-25]), Delivery order no. It posts a receipt into the Main Stockroom.

### 10.7 Stock Overview tab
- Actions: Receive Stock, Adjust Stock, and More: Issue stock, Reserve stock, Expiry alerts, Reorder levels. [REF L1442] Adjustments [U-2] and Stock Transactions [U-4] are added to More. Transfer Stock is in the reference's markup but hidden in its final version [REF L8489]; it is shown under More, because DEC-5 allows transfers.
- KPI cards: Items in stock, On hand, Reserved, Available, Issued to jobs, Low stock, Out of stock, Outside stockroom. [REF L8498]
- Filters: Item type, Tracking method, Stock status, Expiry status. Category, Supplier and Compatible AED come later [DEC-21]. Quick filters: Low stock, Out of stock, Expiring 30, 60 and 90 days, Quarantine. [REF, `xdefs` and `XQUICK`, L4792]
- Columns: Item, SKU, Tracking, On hand, Reserved, Available, Lot / serial, Expiry, Reorder level, Status, row menu. [REF L4806] Row menu: Item stock, Lot detail, Reserve, Issue, Adjust. [REF L4810; Transfer hidden]
- Below the table: "Issued to jobs — job custody" and "Balances outside the Main Stockroom — for reconciliation". [REF L8504]

### 10.8 Stock dialogs
| Dialog | Fields in order | Save button |
|---|---|---|
| Receive stock [REF L4857, L4858, L8514] | Receipt reference *, Receipt date *, Supplier *, Purchase order reference, Delivery order, Received by (read-only, the signed-in user [DEC-26]), Notes; then item lines (Add item): Item, Tracking, Quantity, and for lot items Lot / batch number, Manufacture date, Expiry date. The reference also has a Unit cost to type; here the standard cost is copied instead and shown only with `stock.read_cost` [follows DEC-4, DEC-10]. The destination is hidden: always the Main Stockroom | Save receipt |
| Issue stock [REF L4871 to L4873] | Reason * (Internal use, Sample) [U-3], Location *, Item *, then Lot and Quantity; Reference, Notes | Save issue |
| Transfer stock [REF L4863, L4867; DEC-5] | Transfer reference, Transfer date, From location, To location (must differ), then item lines, Notes. The reference's Received by belongs to its in-transit step and is not built | Save transfer |
| Adjust stock [REF L4878 to L4880] | Reason *, Location *, Item *, then Lot, Previous quantity (read-only), New quantity, Adjustment (calculated); Notes [U-1] | Submit for approval |
| Reserve stock [REF L4885 to L4887] | Reservation reference, Location, Item, Lot, Quantity, Reserved for * (Job, Project, Customer, Internal, Other), Reference, Required date, Reservation expiry, Notes | Save reservation |
| Reservations [REF L4849] | list: Reference, Item, Location, Lot / serial, Qty, Reserved for, Required, Expires, Status, Release | none |
| Expiry alerts [REF L4850] | list: Item, Lot / serial, Location, Qty, Expiry date, Days remaining, Item alert, Status | none |
| Reorder levels [REF L4851] | list: Item, Location, Min, Reorder, Max, Available now, Status; add and edit a level [U-8] | Save level |

FEFO step in Issue: choosing a later-expiring lot shows a warning with **Use recommended lot** or **Continue anyway**; the second asks for a reason. [REF L4871, L4982]

### 10.9 Approved screen improvements
None of these is in the reference. The owner approved all eight on 23/12/2026. [DEC-11]

| # | Improvement | Why |
|---|---|---|
| U-1 | Adjust stock: button "Submit for approval" and a "waiting for approval" result; typed "Approved by" removed | PLAN §8.7 needs a real second person; a typed name proves nothing |
| U-2 | New Adjustments list and detail (number, reason, value, status, history), opened from Stock Overview > More | Staff must find pending, rejected and failed adjustments |
| U-3 | Issue stock: remove Write-off, Lost, Damaged and the typed "Approved by" | A8, DEC-2 |
| U-4 | Show Stock Transactions again, from Stock Overview > More, using the reference's own table [REF L1459, L8509] | The ledger exists but nobody can see it on screen; DIGEST §8 item 5 calls it open |
| U-5 | "Unit cost (SGD)" field on the stock-code form | The final form has none, and A2 needs a cost |
| U-6 | Upload — stock: preview, then one opening-balance adjustment for approval | Direct posting lets a repeated file double the stock |
| U-7 | Item page shows Overview, Stock, Commercial and Activity in P5; Compatibility, Lifecycle and Documents when their data is specified | Empty tabs mislead |
| U-8 | Add and edit reorder levels in the Reorder levels dialog | Low stock needs levels somebody can set |

"Issued to jobs" cards, columns and KPI show an empty state until P6 provides job custody. AED, cabinet, tracker and SIM counts come from the asset API, called by the screen, because `assets` depends on the catalogue and a call back would be a cycle [PLAN §5].

### 10.10 Module boundaries
| Module | Inventory provides | Inventory does not do |
|---|---|---|
| P4b AED register | stock codes of type `aed`, `cabinet`, `tracker`, `sim_card`; the warehouse list; `MarkItemUsed` | hold units, serials, links or allocation. P4b is built first but needs stock codes [DIGEST §7 "Add AED"]; see Q-L12 |
| P5.5 Procurement | `PostReceipt` with the goods-receipt line as `sourceKey` | suppliers, orders, order quantities, invoice matching. A receipt line for a serial unit goes to the asset module's `RegisterUnits`, not here |
| P6 Service | `Reserve`, `Release`, `Issue`, `Reverse` | decide what a job needs, custody, entitlement |
| P7 Billing | item description and selling price as a default to copy | tax, invoice totals, revenue. A price change never alters an existing document [PROPOSED] |

## 11. Tests
[PLAN §8.5 testing rules: real MySQL, 80% floor, contract tests for each endpoint]
- Unit: tracking from type (I4), stock status boundaries, expiry around midnight Singapore time, adjustment value with mixed gains and losses, import parser.
- Integration: every movement type writes matching ledger and balance; multi-line failure leaves nothing behind (L3); lot expiry mismatch; expired and quarantine stock refused; inactive item rules; warehouse not empty.
- Append-only: the application database user is refused UPDATE and DELETE on the ledger; no such query exists.
- **Concurrency:** (a) 200 parallel issues of 1 against 100 on hand: exactly 100 succeed, 100 get `INSUFFICIENT_STOCK`, balance 0, ledger sums to 0. (b) 200 mixed issues, reservations, releases and receipts: never negative, reconciles. (c) Transfers in opposite directions: no unresolved deadlock, total unchanged. (d) 50 calls with one idempotency key: one posting. (e) The same approval event delivered 10 times, in parallel: one posting. (f) First receipt of a new lot from 20 callers: one balance row, correct sum.
- Adjustments: nothing moves before approval; stock moved while pending still ends correct (A6); posting failure, retry and cancel; missing policy and no matching rule both fail closed (A3); expired request picked up by the sweep.
- Reconciliation: clean run; a balance altered directly in the database is found, reported and not repaired.
- **Negative authorisation:** each endpoint refuses every role without the permission (403) and an anonymous caller (401); technician and customer refused everywhere; requester cannot approve their own adjustment, administrator included; office staff cannot approve, edit stock codes or see `unitCost` in detail, list or export; export without step-up refused with 401.
- Serial codes: receipt, issue, transfer, reservation and adjustment of an AED, cabinet, tracker or SIM code are each refused (T8).
- Reservations: release twice in parallel releases once; reserved returns to its earlier value.
- EXPLAIN assertions for N1 to N12 and N14. Playwright: import codes, load opening stock, approve as a second user, receive, issue with a FEFO reason, see the transactions. Screenshot comparison and axe.

## 12. Acceptance criteria
1. Balances change only through ledger postings, and the reconciliation job reports zero drift after the full concurrency suite.
2. 200 concurrent consumers never oversell [PLAN P5-04].
3. No adjustment can post without a second person's approval, including when the approval policy is missing.
4. Every list query shows its expected index in EXPLAIN on a seeded dataset.
5. All negative authorisation tests pass; no personal data in logs, events or search.
6. Each screen in section 10 matches the reference in a screenshot comparison; the only differences are those of 10.9 and those that follow from decisions in 10.6 (supplier and reference required), 10.7 (Transfer Stock shown) and 10.8 (no typed unit cost, no typed "Received by").
7. `make verify` is green and coverage is at least 80% on service and domain.

## 13. Decisions and remaining points
### 13.1 Decisions
All decided by the project owner on 23/12/2026. DEC-n answers the former question Q-On.

| # | Decision |
|---|---|
| DEC-1 | Every stock adjustment needs one approver, a manager or administrator, whatever its value; no second level |
| DEC-2 | Write-off, lost and damaged are adjustments with approval; plain issue only for internal use and sample |
| DEC-3 | Stock may be received without a purchase order in P5, with supplier and reference; from P5.5 a purchase order is required |
| DEC-4 | One standard cost per stock code, kept by the administrator, copied to each movement; an adjustment is refused if the cost is missing; the official accounts stay outside this system |
| DEC-5 | One main stockroom plus quarantine and returns; immediate transfers; more can be added later |
| DEC-6 | AEDs, cabinets, trackers and SIM cards are counted only as individual units in the asset register, SIM records included, not in this ledger |
| DEC-7 | Opening stock: a physical count at go-live, in the last days before the system goes live, then one approved opening-balance import per warehouse |
| DEC-8 | Expired stock is blocked with no override; a later-expiring lot may be taken first with a recorded reason |
| DEC-9 | The type list in 3.1; trainers, manikins, first-aid boxes, stretchers and PPE use `other`, tracked by quantity |
| DEC-10 | The role table in section 7, including hiding cost from office staff |
| DEC-11 | All eight screen improvements U-1 to U-8 in section 10.9 |
| DEC-12 | Expired stock may be moved to quarantine and nowhere else; it leaves only through an approved write-off (owner, 23/12/2026) |
| DEC-13 | Items already past their expiry date cannot be received (owner, 23/12/2026) |
| DEC-14 | Opening stock is loaded once per warehouse: after one import is approved, another is refused. A rejected file may be corrected and loaded again; later mistakes are adjustments with approval (owner, 23/12/2026) |
| DEC-15 | An administrator may reopen a closed warehouse, with a reason; it keeps its history (owner, 23/12/2026) |
| DEC-16 | Taking a later-expiring batch while an earlier batch of the same item is still good needs a short reason, kept in the history (owner, 23/12/2026) [lead: asked when stock is taken, not when it is reserved] |
| DEC-17 | Stock in quarantine that has not expired may be released to normal stock by an administrator, with a reason kept in the history. Expired stock is never released (owner, 23/12/2026) |
| DEC-18 | Expired items found in the opening stock count are left out and disposed of; the opening import refuses expired rows (owner, 23/12/2026) |
| DEC-19 | The expiry date of a batch cannot be changed once it has passed, by anyone; corrections are made before that (owner, 23/12/2026). Replaces Q-L6 for expired batches |
| DEC-20 | "Expired" is its own write-off reason, next to "Damaged" and "Lost" (owner, 23/12/2026) |
| DEC-21 | The Category, Supplier and Compatible AED filters are left out of the first release; Supplier comes with purchasing (P5.5), Compatible AED with the compatibility list (owner, 23/12/2026) |
| DEC-22 | Stock status is judged per stockroom where that stockroom has its own minimum level, otherwise on the item's total (owner, 23/12/2026) |
| DEC-23 | The opening count of a warehouse is one approval for the whole count, however long it is (owner, 23/12/2026) |
| DEC-24 | Stock in quarantine that has not expired may be moved straight to the returns location by an administrator, with a reason kept in the history; it does not pass through normal stock (owner, 23/12/2026). Extends DEC-17 |
| DEC-25 | Supplier and reference (for example the delivery note number) are required on every receipt (owner, 23/12/2026) |
| DEC-26 | "Received by" is always the signed-in user: the server sets it and nobody can change it. Another person who took the delivery can be named in the notes, which keep the usual NRIC/FIN check (owner, 23/12/2026) |

### 13.2 Points for the lead (not put to the owner, who may override)
| # | Question | Default |
|---|---|---|
| Q-L1 | What happens when a reservation passes its expiry date? | Nothing automatic; it is marked overdue in the list and staff release it |
| Q-L2 | Which module owns SIM and tracker units? | Closed: the AED module (`assets`), decided by DEC-6 |
| Q-L3 | Where do composition and compatibility go? | A later slice of this module with its own spec section, as `aed-register.md` expects |
| Q-L4 | Item documents, warranty control, minimum price? | Not built until requested |
| Q-L5 | What may happen to stock of an inactive code? | Issue, transfer and decrease only |
| Q-L6 | How is a wrongly entered expiry date corrected? | Administrator, with a reason, audited; not after the date has passed (DEC-19) |
| Q-L7 | Adjustment reason "Other"? | Left out |
| Q-L8 | Location types `technician` and `other`? | Technician with P6; `other` left out |
| Q-L9 | Should a re-imported stock code update its price? | No, existing codes are skipped |
| Q-L10 | Who is told about low stock and expiry? | Screens only for now |
| Q-L11 | Stock Transactions screen | Closed: approved as U-4 |
| Q-L12 | P4b is built before P5 and stores the stock code as typed text (max 40) | Accept; P5 imports the codes, then reports AED and cabinet codes that match no stock code |

## 14. Approval
Approved by: project owner, 23/12/2026, with the recommendation on all ten questions (DEC-1 to DEC-10), all eight screen improvements (DEC-11) and the time of the stock count (DEC-7). The owner answered the lead directly; the architect recorded the approval on the lead's instruction.
Not part of what was asked, and so not decided by the owner: the points in 13.2 that are not closed, and every value still marked [PROPOSED].
Go-live order: import stock codes with their costs, set up the approval policy and at least two people who can approve, count, import, approve. [follows DEC-1, DEC-4, DEC-7]
Status: Approved.
