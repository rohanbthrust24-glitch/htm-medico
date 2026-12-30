# Stock Code: implementation plan

Branch `feat/P5-02c-stock-codes` (from `integration` `03b106d`). Tasks: catalogue part of P5-02b, stock-code part of P5-02c,
Settings card of P5-03a.

| Step | Files | State |
| --- | --- | --- |
| Migration `stock_items` | `apps/api/migrations/0600_stock_items.sql` | done |
| Permission seed | `apps/api/migrations/0601_seed_stock_item_permissions.sql` | done |
| Queries, sqlc block | `apps/api/queries/inventory/stock_items.sql`, `apps/api/sqlc.yaml`, generated `apps/api/gen/inventorydb/` | done |
| Domain (I1 to I7, limits) | `apps/api/internal/inventory/domain/item.go` | done |
| Store | `apps/api/internal/inventory/store/store.go` | done |
| Service (authz, tx, audit, outbox, idempotency, keyset) | `apps/api/internal/inventory/service/{service,items,errors}.go` | done |
| HTTP | `apps/api/internal/inventory/http/{handler,convert}.go` | done |
| Module interface | `apps/api/internal/inventory/module.go` (`Items`: ItemsByID, ItemByCode, MarkItemUsed) | done |
| Wiring | `apps/api/internal/routes/{inventory,routes,identity}.go`, `apps/api/cmd/api/{inventory,modules}.go`, `contracttest/pending_operations.txt` (-7) | done |
| Screen | `apps/web/src/features/inventory/*`, `app/router.tsx`, Settings row in `features/identity/admin/{SettingsPage.tsx,messages.ts}` | done |
| Stock-code import | `/v1/inventory-import-templates/stock-items`, `/v1/inventory-imports/stock-items*` | next |
| Picture | register file purpose `stock_item_picture` in `internal/app/files.go` (API and worker), `service.Files` port | later |
| Levels, lots on the item | with P5-02b ledger | later |
