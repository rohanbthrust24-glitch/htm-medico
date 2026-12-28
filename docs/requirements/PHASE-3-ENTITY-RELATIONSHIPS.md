# Phase 3 — Customer, Site and AED relationships

Describes the frontend and the mock API. It is not a database design.

```mermaid
erDiagram
  CUSTOMER ||--o{ SITE : "has"
  CUSTOMER ||--o{ AED : "holds"
  SITE ||--o{ AED : "has installed"
```

| Record | ID | Refers to |
| --- | --- | --- |
| Customer | `CUS-00001` | — |
| Site | `SITE-00001` | `customerId`, required, never changes |
| AED | `AED-000001` | `customerId` and `siteId`, both set (installed) or both empty (in stock) |

Only IDs are stored. Names and counts (`customerName`, `siteName`, `siteCount`, `aedCount`) are worked
out when the API answers. IDs are generated and are not used again after a deletion.

## Rules

All rules between the three records are in `apps/web/src/app/mock-relationships.ts`, with unit tests.

| Rule | Answer of the mock API |
| --- | --- |
| A site needs an existing customer that is not Inactive or Former Customer | 422 on `customerId` |
| The site of an AED must exist, belong to the chosen customer and be Active | 422 on `siteId` |
| An AED may stay where it is after its customer or site became inactive | Accepted |
| Customer, site and installation date of an AED belong together | 422 on the missing field |
| A customer with sites or AEDs cannot be deleted | 409 `CUSTOMER_IN_USE` |
| A site with AEDs cannot be deleted, retired AEDs included | 409 `SITE_IN_USE` |
| Only an AED in stock can be deleted | 409 `AED_IN_USE` |
| A retired AED cannot be allocated, moved or retired again | 409 `AED_RETIRED` |

Nothing is deleted or changed along with another record.

## Limits

- Cabinets, service visits and tickets still refer to customers and sites **by name**, because their
  modules are not built. They are not counted before a deletion, and they are the reason that customer
  and site names cannot be changed.

## Unresolved decisions

1. May customer and site names be changed once all records link by ID?
2. Can an installed AED return to stock? The prototype does not define it.
3. Should deactivating a customer also deactivate its sites? Today it does not.
4. "Replace AED" links an old and a new unit in the prototype. Not in the Phase 3 brief.
5. Real lists of industries and account owners; several contacts per customer and site.
6. Who may see which customers (limits per record, decision B-11).
