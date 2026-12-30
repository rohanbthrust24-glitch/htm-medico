# Technical decisions (28/12/2026)

- Catalogue split from the rest of P5-02b: only `stock_items` and its permissions; ranges 0600 and 0601 of inventory.
- Permission id prefix `01950000-0000-7000-8000-000206xxxxxx` for inventory (identity 000200, customers 000204).
- Seeded now: stock_item.read/create/update/deactivate/import and stock.read_cost; the rest with their routes.
- Pictures refused (422) until a file purpose is registered; nil port instead of a fake.
- Branch `feat/P5-02c-stock-codes`; not pushed and not committed (needs AI review and, for migrations, a second developer).
