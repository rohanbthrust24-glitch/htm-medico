# Dev branch frontend: implementation audit

> Private note (git-ignored). Read-only audit of `origin/dev`, written 28/12/2026.
> Method: `git ls-tree` and `git show`/`git archive` of `origin/dev` into a scratch folder.
> No checkout, merge, reset, install or build was done by this audit. The local branch was
> `integration` at the start and `dev-rohan` at the end; that switch happened outside this audit.
> Paths below are relative to `apps/web/` on `origin/dev` unless they start with `/` or a top folder name.

## 0. Executive summary

- **Branch.**
  - `origin/dev` head: `788fbfb` "manage ui", 28/12/2026 08:06 +0530. The author is an AWS IAM key id, not a person.
  - Its parent is `ced65fd` "Frontend Base" (21/12/2026), and before that `989f73a` (18/12/2026).
  - `788fbfb` changes 76 files (+4506/−297): the AED database, cabinet data layer, inventory pages, shared table tools, Docker files and two "HTML compliance" reports.
- **Codebase.** `dev` is a separate frontend-only codebase: a pnpm + Turborepo monorepo (`aed-management`) with one app, `apps/web`. It has no Go, no `contracts/`, no OpenAPI and no generated client. It is not the same code as `apps/web` on `integration`.
- **Data.** There is no backend connection at all.
  - Every request goes through an in-browser mock adapter, installed unconditionally in `src/main.tsx`.
  - The adapter matches about 150 hand-written mock routes and changes in-memory arrays.
  - Nothing reaches the network; there is no base URL and no `fetch`.
  - Data resets on every page reload. Only the mock session id and UI preferences survive in browser storage.
- **Size.** 17 feature modules, 44 page components, and 6 menu entries that show a "Planned module" placeholder.
- **What works.** Most screens are complete UI flows against the mock: lists, filters, forms, dialogs, status changes, detail tabs and activity logs.
- **What is fake.**
  - Helpdesk tickets and SLA numbers are fixed sample values.
  - Cabinets have a full mock API and table code, but no page: `/cabinets` shows the placeholder.
- **Stack.** React 19.3 + React Router 8 + Ant Design 6 + Tailwind 4 (layout only) + TanStack Query 5 + Zustand 5 + React Hook Form + Zod 4 + lucide icons + dayjs. Built with Vite 8 (Rolldown).
- **Not run.** I did not run any test, lint or build: there is no `node_modules`, the local Node is 24, and `dev` pins Node 26.15.1. Every "works" statement below comes from reading the code.

## 1. Branch inspection

| Item | Value | Evidence |
| --- | --- | --- |
| Current local branch | `integration` at the start, `dev-rohan` at the end (not switched by this audit); ` M .gitignore`, `?? PROJECT_CONTEXT.md` | `git branch --show-current`, `git status --short` |
| `origin/dev` head | `788fbfb` "manage ui", 28/12/2026 | `git log -3 origin/dev` |
| Previous commits | `ced65fd` "Frontend Base" (21/12/2026), `989f73a` (18/12/2026, Rohan Singh) | same |
| Top-level layout | `apps/web` (521 files), `documentation/` (frontend, phases, phase-reports, architecture, requirements, decisions), `docker/`, `.claude/`, root `package.json`, `pnpm-workspace.yaml`, `turbo.json`, `.nvmrc` | `git ls-tree -r --name-only origin/dev` |
| Remote note | `git fetch --dry-run` showed a new remote branch `feature/customer-dev` that is not fetched locally. Not inspected. | fetch output |

## 2. Technology stack (exact versions, from `apps/web/package.json` on dev)

| Concern | Library and version | Where it is used |
| --- | --- | --- |
| Framework | `react` / `react-dom` 19.3.1 | `src/main.tsx` (StrictMode + `createRoot`) |
| Language | `typescript` 6.0.3 | `tsconfig.*.json` |
| Build tool | `vite` 8.4.4 + `@vitejs/plugin-react` 6.3.1 (Rolldown `codeSplitting` groups) | `vite.config.ts` |
| Monorepo runner | `turbo` 2.11.17 (root) | `/package.json`, `/turbo.json` |
| Package manager | `pnpm@12.29.0` (`packageManager` field). Workspace is `apps/*`. | `/package.json`, `/pnpm-workspace.yaml` |
| Node | `.nvmrc` = 26.15.1 but `engines.node` = `>=24.15.0` (they disagree) | `/.nvmrc`, `/package.json` |
| Routing | `react-router` 8.5.5 (data router: `createBrowserRouter`, `RouterProvider` from `react-router/dom`, `lazy` routes, `handle` breadcrumbs) | `src/app/App.tsx`, `src/app/router/routes.tsx` |
| UI components | `antd` 6.7.4: Layout, Menu, Drawer, Table, Card, Modal, Select, DatePicker, Tabs, Segmented, Skeleton, `App` (message API) | `src/app/layouts/*`, `src/shared/components/*` |
| Styling | Ant Design theme tokens + Tailwind CSS 4.3.5 (`@tailwindcss/vite`) for layout and spacing only. Tailwind sits in cascade layers, so antd styles win. | `src/app/providers/theme.ts`, `src/styles/tokens.ts`, `src/styles/global.css` |
| Server state | `@tanstack/react-query` 5.108.8 | every `modules/*/hooks/use-*.ts`, `src/core/query/query-client.ts` |
| Client state | `zustand` 5.1.0: auth state, UI preferences (persisted), AED column choices | `src/core/auth/auth.store.ts`, `src/stores/ui-preferences.store.ts`, `src/modules/aed/stores/aed-columns.store.ts` |
| API communication | Own `apiClient` over a swappable `ApiAdapter` port. The only adapter is the mock. No fetch/axios (axios is banned by ESLint). | `src/core/api/client.ts`, `src/core/api/contracts/api-adapter.ts` |
| Forms | `react-hook-form` 7.93.0 + `@hookform/resolvers` 7.0.22 | `shared/components/RecordFormDialog`, `FormField`, `ReasonDialog` |
| Validation | `zod` 4.6.7: forms, the env, and every response (envelope check) | `modules/*/schemas/*.ts`, `core/config/env.ts`, `core/api/client.ts` |
| Tables | antd `Table` wrapped in `shared/components/DataTable` (server-style paging, sort, density, selection, column hiding). No TanStack Table. | `src/shared/components/DataTable/DataTable.tsx` |
| Charts | **None.** No chart library in `package.json`; dashboards use stat cards only. | `package.json` |
| Icons | `lucide-react` 1.94.0 | `src/app/router/navigation.ts`, buttons |
| Dates | `dayjs` 1.11.23 (DatePicker values) | `shared/components/DateInput`, `DateRangeFilter` |
| i18n | **None** (English strings inline) | n/a |
| Tests | `vitest` 5.1.2 + jsdom 31.3.0 + Testing Library; `@playwright/test` 1.66.1 (installed Chrome channel) | `vitest.config.ts`, `playwright.config.ts`, 35 `*.test.ts(x)`, 6 e2e specs |
| Lint/format | ESLint 10.17 (typescript-eslint strict type-checked, import-x, jsx-a11y, react-hooks, react-refresh), Prettier 3.10.3 | `eslint.config.js`, `.prettierrc.json` |

## 3. Project structure

```
src/
  main.tsx                 start-up: installMockApi(), restoreSession(), render <App/>
  app/                     composition root (only place that knows every module)
    App.tsx                QueryClient + createBrowserRouter(appRoutes)
    install-mock-api.ts    builds the mock adapter from every module's mock.ts
    mock-relationships.ts  cross-module lookups for the mock (names, "in use" checks)
    providers/             AppProviders (antd ConfigProvider + App, QueryClientProvider), theme.ts
    router/                routes.tsx, navigation.ts (single source for menu+routes+access),
                           ProtectedRoute, RequirePermission, StartPageRedirect, with-sections
    layouts/               MainLayout, AuthLayout, SidebarNavigation, UserMenu, RouteBreadcrumb
    pages/                 NotFound, PlannedModule, RouteError, Unauthorized
  core/                    no UI: api client + error + envelope, auth store + token,
                           env, permissions, query client, error messages
  mocks/                   mock adapter, generic in-memory repository, activity log,
                           catalogue route factory, list-query parser, demo organisations
  modules/<feature>/       pages/ components/ hooks/ services/ schemas/ types/ utils/
                           repositories/ (mock data + in-memory store) mock.ts (mock routes)
                           routes.ts index.ts (public surface)
  shared/                  reusable UI components, hooks, utils, types
  stores/                  ui-preferences.store.ts
  styles/                  tokens.ts, global.css
  test/                    render-app.tsx, setup.ts, demo-day.ts
```

**How it starts** (`src/main.tsx`):
1. `installMockApi()` builds the mock adapter and registers it with `setApiAdapter`.
2. `restoreSession()` calls `POST /auth/refresh` through the mock. If a session id is in `sessionStorage`, the user is signed in again.
3. `<App/>` creates the QueryClient and the router.

**How the modules connect:**
- **Imports.** A module exposes only `index.ts` (hooks, components, keys, route factories). ESLint enforces this (`eslint.config.js`, `noDeepModules`, `noServices`, `noRepositories`). Pages call hooks, hooks call services, and services call `apiClient`. Only `repositories/` and `mock.ts` may touch `mocks/`.
- **Routes.** `src/app/router/navigation.ts` is the one list that drives the sidebar, the routes, the breadcrumbs and the page permissions. A menu item without `routes` renders `PlannedModulePage`.
- **Detail tabs.** Each detail page shows tabs from other modules (for example, the customer page has Sites, AEDs, Visits, Contracts and Invoices). The composition root injects them through `RelatedTab` objects (`src/shared/types/related-tab.ts`), so modules do not import each other's pages.
- **Mock.** Cross-module rules for the mock (for example "a customer with sites cannot be deleted") are wired in `src/app/install-mock-api.ts` and `src/app/mock-relationships.ts`.

**Dashboard** (`src/modules/dashboard/pages/DashboardPage.tsx`):
- **Contents:** stat cards for the AED total, the cabinet total, and SLA open, at-risk and breached; plus a "Recent service activity" list.
- **Access:** each card is wrapped in `<Can permission=…>`, so it loads only what the role may see.
- **Data source:** all of it comes from the mock. The SLA cards come from fixed sample tickets.

**Configuration files:**
- Root: `/package.json`, `/turbo.json`, `/pnpm-workspace.yaml`, `/.nvmrc`.
- Web app: `apps/web/vite.config.ts`, `vitest.config.ts`, `playwright.config.ts`, `eslint.config.js`, `tsconfig.app.json`, `tsconfig.node.json`, `.env.example`, `index.html`.
- Docker: `/docker/Dockerfile`, `/docker/compose.yaml`, `/docker/nginx/default.conf`.

## 4. Page and route inventory

Legend for **Status**:
- **Functional (mock)**: the full UI flow (list, create, edit, state changes) is wired through hook → service → mock route, and the mock applies validation and business rules. Data lives in memory only. Nothing is connected to a real server.
- **Partial**: some actions or data are missing or fixed.
- **UI-only**: screens exist but the data has no rules (fixed sample values).
- **Placeholder**: "Planned module… is not built yet".

I did not run the app. The statuses come from reading the code; each module also has its own unit tests, which I did not run.

### Public pages (`AuthLayout`, `src/modules/auth/routes.ts`)

| Page | Route | Source | Main interactions | Status |
| --- | --- | --- | --- | --- |
| Login | `/login` | `modules/auth/pages/LoginPage.tsx` | Username + password form (RHF + Zod). The demo usernames are listed on purpose. Shared mock password in `modules/auth/types/demo-credentials.ts`. | Functional (mock) |
| Forgot password | `/forgot-password` | `modules/auth/pages/ForgotPasswordPage.tsx` | The email form returns a `demoResetToken` in the response (mock only; a real API must never do this) | Functional (mock) |
| Reset password | `/reset-password?token=` | `modules/auth/pages/ResetPasswordPage.tsx` | New password form. The token is single-use, 30 minutes, kept in memory. | Functional (mock) |

### Signed-in pages (`ProtectedRoute` → `MainLayout` → `RequirePermission`)

| Menu group / page | Route | Source (pages) | Main components and interactions | Status |
| --- | --- | --- | --- | --- |
| Start | `/` | `app/router/StartPageRedirect.tsx` | Redirects to the first page the role may open | Functional |
| Dashboard | `/dashboard` | `modules/dashboard/pages/DashboardPage.tsx` | 5 stat cards, recent visits list | Partial (SLA numbers are fixed sample values) |
| AED Database | `/aeds` | `modules/aed/pages/AedListPage.tsx` | Summary cards, view tabs (`use-aed-view.ts`), DataTable with column presets and column chooser (Zustand, not persisted), multi-value filters, installation date range, CSV export of all rows or the selected rows, add/edit/allocate/delete dialogs | Functional (mock) |
| AED detail | `/aeds/:aedId` | `modules/aed/pages/AedDetailPage.tsx` | Edit, allocate, retire (with reason), delete; activity timeline; tabs Service visits and Contracts | Functional (mock) |
| Cabinets | `/cabinets` | none (placeholder) | The menu item has no `routes`, so `PlannedModulePage` shows. Data layer is complete but no page: `modules/cabinet/{mock.ts (11 routes), hooks, services, schemas, components/CabinetSummaryCards, CabinetViewTabs, cabinet-columns}`. Only `useCabinetTotal` is used (dashboard). | Placeholder (unused UI pieces ready) |
| Customers | `/customers` | `modules/customer/pages/CustomerListPage.tsx` | DataTable, search, filters, create dialog | Functional (mock) |
| Customer detail | `/customers/:customerId` | `modules/customer/pages/CustomerDetailPage.tsx` | Edit, status change, delete (blocked when in use); tabs Sites, AEDs, Service visits, Contracts, Invoices; activity | Functional (mock) |
| Sites | `/sites`, `/sites/:siteId` | `modules/site/pages/SiteListPage.tsx`, `SiteDetailPage.tsx` | List, create/edit, status, delete; tabs AEDs, Service visits, Contracts | Functional (mock) |
| Technician Management | `/technicians`, `/technicians/:technicianId` | `modules/technician/pages/TechnicianListPage.tsx`, `TechnicianDetailPage.tsx` | List, create/edit, status, skills dialog, held certificates table, delete; tab Service visits | Functional (mock) |
| ↳ Skills | `/technicians/skills` | `modules/technician/pages/SkillListPage.tsx` | `CataloguePage` (generic list + inline form + delete) | Functional (mock) |
| ↳ Technician certificates | `/technicians/certificates` | `modules/technician/pages/HeldCertificateListPage.tsx` | `HeldCertificateTable` + `HeldCertificateDialog` | Functional (mock) |
| ↳ Certificate types | `/technicians/certificate-types` | `modules/technician/pages/CertificateTypeListPage.tsx` | `CataloguePage` | Functional (mock) |
| Contracts | `/contracts`, `/contracts/:contractId` | `modules/contract/pages/ContractListPage.tsx`, `ContractDetailPage.tsx` | List, create/edit; activate, suspend, renew, extend, terminate dialogs; coverage add/remove; delete; tabs Billing and invoices, Payments | Functional (mock) |
| ↳ Contract types | `/contracts/types` | `modules/contract/pages/ContractTypeListPage.tsx` | `CataloguePage` | Functional (mock) |
| ↳ Contract coverage | `/contracts/coverage` | `modules/contract/pages/ContractCoveragePage.tsx` | `CoverageTable` | Functional (mock) |
| Reports | `/reports` | none | `PlannedModulePage` | Placeholder |
| Service Management | `/service`, `/service/visits/:visitId` | `modules/service/pages/VisitListPage.tsx`, `VisitDetailPage.tsx` | Visit list + create; detail: edit, assign technician, reschedule, cancel, start, stop, notes, checklists (item results, finish, mark incomplete) | Functional (mock) |
| ↳ PM schedules | `/service/schedules`, `/service/schedules/:scheduleId` | `modules/preventive-maintenance/pages/ScheduleListPage.tsx`, `ScheduleDetailPage.tsx` | List, create/edit, status, plan a visit, delete | Functional (mock) |
| ↳ Service history | `/service/history` | `modules/service/pages/ServiceHistoryPage.tsx` | `VisitTable` | Functional (mock) |
| ↳ Service categories / types / checklists | `/service/categories`, `/service/types`, `/service/checklists` | `modules/service-catalogue/pages/*ListPage.tsx` | `CataloguePage`; checklist items field | Functional (mock) |
| Assignment Management | `/assignments` | none | `PlannedModulePage` | Placeholder |
| Helpdesk | `/helpdesk` | none | `PlannedModulePage`. `modules/helpdesk` has only 2 read-only mock routes (`/tickets`, `/tickets/sla-summary`) used by SLA and the dashboard. | Placeholder |
| SLA Management | `/sla` | `modules/sla/pages/SlaOverviewPage.tsx` | Stat cards + ticket table with filters. The page itself says the SLA statuses are fixed sample values. | UI-only |
| Products | `/products`, `/products/:productId` | `modules/product/pages/ProductListPage.tsx`, `ProductDetailPage.tsx` | List, create/edit, status, delete (blocked when in use); tab Stock | Functional (mock); `cabinetCount` is always 0 |
| Inventory: stock overview | `/inventory` | `modules/inventory/pages/StockOverviewPage.tsx` | Summary cards, product stock table, export; stock actions: receipt, issue, adjustment, transfer, reorder levels | Functional (mock) |
| ↳ Stock by warehouse | `/inventory/balances` | `modules/inventory/pages/StockBalancePage.tsx` | Table, filters, export | Functional (mock) |
| ↳ Stock movements | `/inventory/movements`, `/inventory/movements/:movementId` | `modules/inventory/pages/MovementListPage.tsx`, `MovementDetailPage.tsx` | Table, date range, export; detail with "receive transfer" | Functional (mock) |
| Warehouses | `/warehouses`, `/warehouses/:warehouseId` | `modules/warehouse/pages/WarehouseListPage.tsx`, `WarehouseDetailPage.tsx` | List, create/edit, status, delete; tab Stock | Functional (mock) |
| Quotations | `/quotations` | none | `PlannedModulePage` | Placeholder |
| Invoices | `/invoices`, `/invoices/:invoiceId` | `modules/billing/pages/InvoiceListPage.tsx`, `InvoiceDetailPage.tsx` | List, create/edit draft with lines (GST 9% or none, decimals in cents with `bigint`), issue, cancel (reason), record a payment | Functional (mock) |
| Payments | `/payments`, `/payments/:paymentId` | `modules/billing/pages/PaymentListPage.tsx`, `PaymentDetailPage.tsx` | List, record payment, read-only detail | Functional (mock) |
| Billing Dashboard | `/billing` | `modules/billing/pages/BillingDashboardPage.tsx` | Totals cards from `GET /billing/summary` | Functional (mock) |
| Users | `/users`, `/users/:userId` | `modules/user/pages/UserListPage.tsx`, `UserDetailPage.tsx` | List, create/edit, status (cannot change own account) | Functional (mock). No password setting for new users: all accounts use the demo password. |
| Roles | `/roles`, `/roles/:roleId` | `modules/role/pages/RoleListPage.tsx`, `RoleDetailPage.tsx` | List, create/edit, permission grid, status (protected or in-use roles refused) | Functional (mock) |
| Settings | `/settings` | none | `PlannedModulePage` | Placeholder |
| Fallbacks | `*`, error boundary, no access | `app/pages/NotFoundPage.tsx`, `RouteErrorPage.tsx`, `UnauthorizedPage.tsx` | | Functional |

**Totals:**
- 44 page components (3 public and 41 signed-in), plus 4 app-level pages.
- 6 placeholder menu entries: Cabinets, Reports, Assignment Management, Helpdesk, Quotations, Settings.
- There is no import (file upload) UI anywhere, although an `import` permission action exists.

## 5. API and mock architecture

### 5.1 Separation of data sources

| Kind | What | Evidence |
| --- | --- | --- |
| **1. Real backend integration** | **None.** There is no HTTP adapter, no `fetch`/`XMLHttpRequest`/axios, no base URL and no API env variable. ESLint bans axios: "Phase 1 uses the mock API only". | `src/core/api/client.ts`, `eslint.config.js` (`noNetworkLibraries`), `documentation/frontend/MOCK-API-CONVENTIONS.md` ("the application makes no network requests") |
| **2. Mock API integration** | Every module's data goes `apiClient` → `ApiAdapter` → `createMockApiAdapter`. The adapter matches `MockRoute` entries, runs a server-side-style permission check, and calls a handler over in-memory repositories. | `src/app/install-mock-api.ts`, `src/mocks/adapters/mock-api-adapter.ts`, `src/modules/*/mock.ts` |
| **3. Static/hardcoded data** | Seed arrays in `modules/*/repositories/*.mock-data.ts` and `mocks/data/demo-organisations.ts`. Fixed SLA pattern in `modules/helpdesk/repositories/ticket.repository.ts` (`SLA_PATTERN`). Demo usernames and shared password in `modules/auth/types/demo-credentials.ts`. Customer dropdowns such as `DEMO_ACCOUNT_OWNERS` and `DEMO_INDUSTRIES` in `modules/customer/types/customer.types.ts`. Permission catalogue in `core/permissions/permissions.ts`. | files named |

### 5.2 How the mock is installed

1. `src/main.tsx` calls `installMockApi()` on every start. There is **no condition**: no env flag and no dev-only check, and the production build (Dockerfile → nginx) ships with it.
2. `installMockApi()` (`src/app/install-mock-api.ts:129`):
   - It creates the auth mock (`createAuthMock`) and collects every module's routes into one `createMockApiAdapter({ routes, authenticate, delayMs, errorRate, errorPath })`.
   - It registers the adapter with `setApiAdapter`.
   - The file's own comment calls this "The only place that decides where data comes from. To use the Go API, install an HTTP adapter here instead."
3. **HTTP interception:** none. This is not MSW and not a fetch patch. The client never builds an HTTP request; it calls `adapter.request({ method, path, query, body, accessToken })` directly (`src/core/api/client.ts:26`).
4. **Adapter behaviour** (`src/mocks/adapters/mock-api-adapter.ts`):
   - It waits `VITE_MOCK_DELAY_MS`, and can simulate a 503 by `VITE_MOCK_ERROR_RATE`/`VITE_MOCK_ERROR_PATH`.
   - It matches `method` and a `:param` path.
   - `authorize()` returns 401 `UNAUTHENTICATED` without a valid token, or 403 `FORBIDDEN` without the permission.
   - It wraps handler output in `{ success, message, data }`, assigns a `mock-00001` request id, and returns 404 `ENDPOINT_NOT_FOUND` for unmatched paths.
5. **Storage:**
   - Records live in memory: `createMockRepository` (`src/mocks/repositories/create-mock-repository.ts:72`, "records live until the page is reloaded").
   - Activity logs, reset tokens, changed passwords and issued access tokens are in-memory Maps.
   - Browser storage holds only:
     - `sessionStorage['aed.mock-session']`: user id + expiry, standing in for an HttpOnly cookie (`modules/auth/repositories/session-storage.ts`).
     - `localStorage['aed.ui-preferences']`: sidebar collapsed and table density, through zustand `persist` (`src/stores/ui-preferences.store.ts`).
   - So after a reload the user stays signed in but all edits are lost.
6. **Base URL:** none exists. The paths are bare (`/aeds`, `/customers/:id`, …).
7. **Response contract:**
   - Envelope `{ success: true, message, data }`.
   - Lists use `{ items, pagination: { page, pageSize, total, totalPages } }`.
   - Errors are `{ success: false, message, code, errors }`.
   - Every response is checked with Zod in `parseEnvelope` (`src/core/api/client.ts:16`); a mismatch becomes `INVALID_RESPONSE`.
8. **Auth flow:**
   - The access token lives in a module variable (`core/auth/access-token.ts`).
   - On a 401 `UNAUTHENTICATED`, the client refreshes the token once (`POST /auth/refresh`, shared promise) and repeats the request.
   - The QueryClient's `onError` handlers end the session on `NO_SESSION` or `SESSION_EXPIRED` (`core/query/query-client.ts`).

### 5.3 Mock route counts (`modules/*/mock.ts`, counted by `path:` entries)

| Module | Routes | Module | Routes |
| --- | --- | --- | --- |
| auth | 6 | inventory | 14 |
| user | 5 | warehouse | 8 |
| role | 7 | product | 8 |
| customer | 8 | service | 15 |
| site | 8 | preventive-maintenance | 7 |
| aed | 9 | service-catalogue | 3 + catalogue factory |
| cabinet | 11 | technician | 14 (incl. factory) |
| contract | 13 + catalogue factory | billing | 11 |
| helpdesk | 2 (read-only) | | |

That is about 150 route entries in total. `mocks/utils/create-catalogue-routes.ts` adds list, options, create, update and delete routes for each catalogue (contract types, service categories, types and checklists, skills, certificate types).

### 5.4 Representative data flow: AED Database list

```
AedListPage (modules/aed/pages/AedListPage.tsx:69)
  └ useAedView() → ListState + apiParams        (hooks/use-aed-view.ts; URL search params)
  └ useAedList(apiParams)                       (hooks/use-aeds.ts: useQuery key ['aeds','list',params])
      └ listAeds(params)                        (services/aed.service.ts:17)
          └ apiClient.get('/aeds', paginatedSchema(aedSchema), toQueryParams(params))
              └ send() → dispatch() adds accessToken → adapter.request(...)   (core/api/client.ts)
                  └ createMockApiAdapter: delay → match GET /aeds → authorize('aed:view')
                      └ handler (modules/aed/mock.ts:180):
                          parseListQuery → applyAedFilters(aedRepository.all())
                          → queryRecords(search/sort/page) on toAed(record)
                          └ aedRepository = createMockRepository(seed: aedSeed)  (in memory)
              ← { success, message, data } → Zod parse → Paginated<Aed>
  └ <DataTable data={aeds.data} …/>             (shared/components/DataTable)
```

Writes follow the same path. For example, `AedFormDialog` → `useSaveAed` → `createAed`/`updateAed` → `POST /aeds` or `PUT /aeds/:id`. The handler validates with the same Zod form schema, checks uniqueness and place rules, and writes to the repository and the activity log. The hook then invalidates the `aeds`, `customers` and `sites` query keys.

### 5.5 The files you asked about

- **`src/app/install-mock-api.ts`:** the composition root of the mock (described in 5.2). It also defines cross-module rules for the mock:
  - Contract coverage sources; `Cabinet: null` with the comment "Phase 4: cabinets still link to customers and sites by name only".
  - Invoice references; `'Service request': null`.
  - Product usage: AEDs matched by stock code, ignoring case; `cabinetCount: 0`.
  - The account directory: only active users with active roles get permissions.
- **`src/modules/cabinet/mock.ts`:**
  - 11 routes: `GET /cabinets`, `/cabinets/summary`, `/:id`, `/:id/activity`, `/:id/aed-history`; `POST /cabinets`; `PUT /:id`, `/:id/allocation`, `/:id/status`, `/:id/aed`; `DELETE /:id`.
  - Multi-value filters, an AED presence filter and an installation date range (`applyCabinetFilters`).
  - The in-memory store and the append-only AED history are in `repositories/cabinet.repository.ts`.
  - It is exported as a constant `cabinetMockRoutes`, while the other modules use factory functions.
  - No page calls it except the dashboard total.
- **`src/modules/aed/mock.ts`:**
  - 9 routes: list, summary, detail, activity, create, update, allocation, retire, delete.
  - Service status is derived from `nextServiceDate` (`utils/service-state.ts`).
  - New AEDs start `Available` with health `Unknown`.
  - Place checks are delegated to `relationships.checkPlace`.
- **`src/modules/product/mock.ts`:**
  - 8 routes: list, options, detail, activity, create, update, status, delete.
  - `GET /products/options` accepts any of `product:view`, `aed:view`, `cabinet:view` or `inventory:view`.
  - Usage counts come from AEDs and inventory through `install-mock-api.ts`.

## 6. Shared component inventory

| Area | Component / file | Shared or feature | Notes |
| --- | --- | --- | --- |
| Shell | `app/layouts/MainLayout.tsx` | App | antd `Layout`. Sticky sider of 232 px (64 px collapsed). Icon rail below 1180 px, `Drawer` below 900 px. Skip link. |
| Sidebar | `app/layouts/SidebarNavigation.tsx` | App | antd dark `Menu` built from `NAVIGATION`, filtered by `can(permission)` |
| Header | `MainLayout` + `RouteBreadcrumb.tsx` + `UserMenu.tsx` | App | Breadcrumb from route `handle.breadcrumb`; user menu with sign-out |
| Auth layout | `app/layouts/AuthLayout.tsx`, `modules/auth/components/AuthPageHeader.tsx` | App/auth | |
| Section tabs | `shared/components/SectionLayout` + `app/router/with-sections.ts` | Shared | Link row for multi-page menu entries (Technicians, Contracts, Service, Inventory) |
| Page frame | `PageContainer`, `PageHeader`, `PageLoader`, `EmptyState`, `ErrorState`, `DemoDataNotice` | Shared | `DemoDataNotice` marks demo data on most pages |
| Buttons | `AppButton` (antd Button + lucide icon, icon-only with label), `RefreshButton`, `ExportMenu` (CSV), `ColumnChooser` | Shared | |
| Access | `Can`, `RecordLink` (link only if permitted), `core/permissions/use-permissions.ts` | Shared/core | UI hiding only; the mock adapter enforces it again |
| Tables | `DataTable` (antd Table: server paging/sort, density toggle, selection across pages, bulk/row actions, hidden columns, tabs/tools slots), `StatusBadge` | Shared | Column definitions are per feature (`*-columns.tsx`) |
| Filters | `SearchFilter` (search + single/multi filters), `DateRangeFilter`, `use-list-params.ts` (list state in URL search params) | Shared | |
| Forms | `FormField`, `RecordForm`, `RecordFormDialog` (RHF + zodResolver in a Modal), `RecordSelect`, `OptionalSelect`, `DateInput`, `shared/utils/apply-server-errors.ts` (422 → field errors) | Shared | Feature forms (`AedForm`, `CustomerForm`, …) build on these |
| Dialogs | `FormDialog`, `ConfirmDialog`, `DeleteDialog`, `ReasonDialog` | Shared | Feature dialogs (Retire, Terminate, Allocate, Transfer, …) live in their modules |
| Drawers | Only the antd `Drawer` for mobile navigation | App | No record drawers |
| Records | `RecordTabs` (detail tabs, incl. injected `RelatedTab`s), `ActivityTimeline` | Shared | |
| Stats | `StatCard`, `StatCardRow` | Shared | Feature summary cards wrap these (`AedSummaryCards`, `InventorySummaryCards`, `BillingTotalsCards`, `CabinetSummaryCards`) |
| Catalogues | `CataloguePage`, `CatalogueFields`, `catalogue-columns`, `shared/hooks/create-catalogue-hooks.ts` | Shared | Generic list + form for simple lookup tables |
| Hooks | `use-list-params.ts`, `use-media-query.ts`, `create-catalogue-hooks.ts` | Shared | Feature hooks: `modules/*/hooks/use-*.ts` (TanStack Query + key factories) |
| Utils | `csv.ts`, `money.ts` (bigint cents, `S$`), `dates.ts`, `format-date.ts`, `validation.ts`, `to-options.ts`, `display-text.ts`, `field-path.ts` | Shared | |
| Tokens/theme | `styles/tokens.ts` (colours, font, layout sizes), `app/providers/theme.ts` (antd `ThemeConfig`), `styles/global.css` (Tailwind import, focus ring, reduced motion) | Shared | One literal colour outside tokens: `darkGroupTitleColor: '#94A3B8'` in `theme.ts` |

## 7. Development workflow (commands from the repository; none run here)

| Step | Command | Source |
| --- | --- | --- |
| Node version | `.nvmrc` → 26.15.1 | `/.nvmrc` |
| Install | `pnpm install` (Dockerfile uses `pnpm install --frozen-lockfile` with `pnpm@12.29.0`) | `/package.json` `packageManager`, `/docker/Dockerfile` |
| Dev server | `pnpm dev` (root → `turbo run dev` → `vite`) | `/package.json`, `apps/web/package.json` |
| Build | `pnpm build` (root → turbo → `tsc -b && vite build`, output `apps/web/dist`) | same |
| Preview | `pnpm --filter @aed-management/web preview` (script `vite preview`) | `apps/web/package.json` |
| Unit tests | `pnpm test` (→ `vitest run`); `test:watch` in the app | same |
| E2E | `pnpm test:e2e` (→ `playwright test`). It builds and starts `vite preview` on port 4173 and needs installed Google Chrome (`channel: 'chrome'`). | `apps/web/playwright.config.ts` |
| Lint / types / format | `pnpm lint` (`eslint . --max-warnings 0`), `pnpm typecheck` (`tsc -b --noEmit`), `pnpm format`, `pnpm format:check` | `apps/web/package.json` |
| Docker | `docker compose -f docker/compose.yaml up --build`: builds the static site into nginx and serves it on `127.0.0.1:${WEB_PORT:-8095}`, with an SPA fallback. The Docker image ships the mock. | `/docker/compose.yaml`, `/docker/nginx/default.conf` |

**Environment variables** (`apps/web/.env.example`, validated by Zod in `src/core/config/env.ts`). There are only mock settings:

| Variable | Default | Meaning |
| --- | --- | --- |
| `VITE_MOCK_DELAY_MS` | 350 | delay per mock request (0–10000) |
| `VITE_MOCK_ERROR_RATE` | 0 | share of requests that fail with a simulated 503 (0–1) |
| `VITE_MOCK_ERROR_PATH` | '' | only simulate errors for paths with this prefix |
| `VITE_MOCK_ACCESS_TOKEN_SECONDS` | 300 | lifetime of the mock access token |
| `VITE_MOCK_SESSION_SECONDS` | 28800 | lifetime of the mock session |

Vitest forces delay 0 and error rate 0 (`vitest.config.ts`). There is **no** API URL variable and **no** Vite dev proxy.

## 8. Findings

### 8.1 Actually functional
- **Inside the browser, against the mock:** auth (login, refresh, logout, forgot/reset), users, roles and permissions, customers, sites, AEDs, technicians and their catalogues, contracts and coverage, service visits with checklists, PM schedules, service catalogue, products, warehouses, inventory movements, invoices, payments and the billing summary.
- **Real rules in the mock code:** uniqueness, "in use" refusals, status transitions, GST arithmetic, stock ledger, permission checks.
- **Nothing persists** beyond a page reload, and nothing talks to a server.

### 8.2 Mock or sample data everywhere
- **Every module's data is mock.**
- **SLA:** SLA statuses are a fixed pattern; the SLA page says so itself.
- **Accounts:** all demo accounts share one published password, and new users get it too.
- **Forgot password:** the endpoint returns the reset token in the response body. That is fine for a demo, but it must not be copied into a real API.

### 8.3 Incomplete or UI-only
- **Placeholders:** Cabinets, Reports, Assignment Management, Helpdesk, Quotations and Settings show only "Planned module".
- **Cabinets:** the data layer, columns, summary cards and view tabs were added in `788fbfb`, but no page or route uses them. AEDs and contracts do not link to cabinets (`Cabinet: null` in coverage sources, `cabinetCount: 0` for products).
- **Helpdesk:** read-only ticket list for SLA and the dashboard only.
- **Other gaps:** there is no file import UI despite the `import` permission. There are no charts and no i18n.

### 8.4 Duplicate or inconsistent patterns
- **Mock route style:** `cabinetMockRoutes` and `helpdeskMockRoutes` are constants; the other modules use `create…MockRoutes(deps)` factories.
- **Uneven page density:**
  - AED Database: presets, column chooser, date range, export and bulk export.
  - Customers, sites, products: plain DataTable + SearchFilter.
  - Movements and balances: export without `DemoDataNotice`.
- **Outdated docs:** `documentation/frontend/MOCK-API-CONVENTIONS.md` lists only `GET /cabinets` and `GET /service-visits`. The code has full cabinet and service-visit write APIs, plus inventory, technician and PM routes that the document does not list.
- **Node version:** `engines.node >=24.15.0` and `.nvmrc 26.15.1` disagree.
- **Literal colour:** `#94A3B8` in `theme.ts`, outside the token file.
- **Rule duplication:** the same Zod form schema serves as both the client form validation and the "server" check in the mock. That is convenient, but business rules now live in frontend code (`modules/*/mock.ts`, `utils/*-rules.ts`, `repositories/stock-ledger.ts`, `billing.calculations.ts`).

### 8.5 Important dependencies
- **UI:** antd 6 (UI and theme) is the biggest coupling. Every shared component imports it.
- **Data:** TanStack Query (server state and caching) and Zod 4 (forms and response checks).
- **Routing:** React Router 8 data routers with `lazy` routes.
- **Client state:** Zustand.

### 8.6 Potential backend integration issues (frontend side only)
1. **Missing adapter:** there is no HTTP adapter. The port (`ApiAdapter.request`) assumes the response is a `{ success, message, data }` envelope. A real API with another error or list shape needs an adapter that maps it, or every Zod envelope check fails with `INVALID_RESPONSE`.
2. **Paging model:** page/pageSize/total paging. Lists, export loops (`listAll*` iterate `totalPages`) and `DataTable` all depend on `total`/`totalPages`; a cursor-based API would need changes there.
3. **Auth model:**
   - A bearer access token in memory plus `POST /auth/refresh` with a cookie-like session.
   - The token is passed as `accessToken` on each request.
   - There is no CSRF header, no MFA or step-up screen, and the login uses a username.
   - A cookie-session API with CSRF and MFA would change `core/api/client.ts`, `core/auth/*` and `modules/auth/*`.
4. **Identifiers:** IDs are readable sequential strings (`AED-000001`, `CAB-00001`, `ROLE-001`), and route params, breadcrumbs and tests use them. UUID ids would change URLs and the seed data.
5. **Concurrency:** writes use `PUT` with the whole object. There is no ETag/`If-Match`, no `Idempotency-Key` and no `PATCH`.
6. **Error codes:** they are UPPER_SNAKE (`VALIDATION_FAILED`, `CUSTOMER_IN_USE`, …), and the 422 field-error map is keyed by field path. A different error format needs mapping in `shared/utils/apply-server-errors.ts` and `core/error-handling/error-message.ts`.
7. **Business logic in the frontend:** rules exist only in mock code (stock ledger, GST maths, contract transitions, visit rules). They must be re-implemented and owned by the backend, and removed from the browser once a real adapter is installed.
8. **Unconditional mock:** `installMockApi()` runs in production builds. Switching to a real API needs an explicit, configured adapter choice, plus an API base URL variable that does not exist yet.
9. **Permissions:** the permission model is `module:action` strings defined in the frontend (`core/permissions/permissions.ts`). A backend with different permission codes needs a mapping or a rewrite of the navigation and `Can` checks.

## 9. What was and was not verified

- **Done:**
  - Read the `origin/dev` tree via `git ls-tree`, `git show` and `git archive` into a scratch folder outside the repo.
  - Read the source files cited above.
  - Counted routes and tests with `grep`/`find`.
- **Not done:**
  - `pnpm install`, `pnpm dev`, `pnpm build`, `pnpm test`, `pnpm lint` and Playwright: no dependencies installed, and Node 26 is not available locally.
  - Feature-by-feature behaviour in a browser.
  - The 35 unit test files and 6 e2e specs exist but were not executed.
- **Out of scope** (as asked): comparison with `reference/aed-database-144.html`, the backend, and the `feature/customer-dev` branch.
