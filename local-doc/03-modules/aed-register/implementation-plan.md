# AED Register: plan (not started)

Next after the stock-code import. Spec `docs/specs/aed-register.md` (approved). Contract: 25 `/v1/aeds*` paths, 11 events.
Order: P4b-02c migrations (0500 to 0549; `asset_lookups`, aeds, components, history) -> P4b-02e AED backend -> P4b-03a screens.
Gates: CONTRACT-OPEN AED part (lane A), owner action 96 (leavers named on past work), `aed.*` permission seed,
transaction-aware share-locked `Sites` method in `internal/customers/module.go` (Shubham).
Stock code on an AED: optional; may now be checked against `inventory.Items.ItemByCode` if the owner chooses that over typed
text (Q-L12), and the asset module reports first use with `MarkItemUsed`.
