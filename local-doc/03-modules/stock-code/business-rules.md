# Stock Code: business rules applied (from the approved spec, nothing invented)

Source: `docs/specs/inventory.md` 2 (I1 to I7), 3.1, 5, 7 (DEC-10), 10.3, 10.4; contract `contracts/openapi/api.yaml` 7304 to 7652.
- I1 unique without case: `code_key` lowercase + `uq_items_code`; 409 `stock_item.duplicate_code`.
- I2 exactly as SAP: the code is not trimmed or changed; pattern `^[A-Za-z0-9](( ?[A-Za-z0-9._/-])* ?[A-Za-z0-9])?$`, 2 to 40.
- I3 administrator only: `stock_item.create/update/deactivate/import` granted to administrator only (0601).
- I4 tracking derived: aed, cabinet, tracker, sim_card = serial; consumable = lot; service_item = none; others = quantity.
  Stored and enforced by `ck_items_tracking`.
- I5 code fixed once created (no route changes it; PATCH refuses `stockCode` as an unknown field). Type locked once used:
  `used_at` set by `MarkItemUsed`; 409 `stock_item.in_use`; the guard is also in the UPDATE (`used_at IS NULL`).
- I6 selling price SGD optional, DECIMAL(19,4), string in the API, no float.
- I7 active/inactive, never deleted; deactivate needs a reason (3 to 200, no NRIC); 409 `state_conflict` when already so.
- DEC-10 cost: `unitCost` left out of every answer without `stock.read_cost` (office staff); administrator, auditor, manager see it.
- Read: `stock_item.read` for administrator, office staff, auditor, manager. Technician and customer: none.
- Cabinet type only on cabinet codes; expiry alert days only on lot items (default 60, 1 to 365).
- Not taken from the old `dev` UI (not approved): category, sub-category, manufacturer, model, part number, notes, status
  Discontinued, delete, non-admin creation.
