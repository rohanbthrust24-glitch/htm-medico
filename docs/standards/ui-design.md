# UI design contract

The owner's design is `reference/aed-database-144.html` (read-only). **Owner rule (22/12/2026): the reference is the source of truth for the
complete UI and UX**: navigation, screen structure, flows and interactions, not only layout, fonts and colours. It is a baseline to improve
on, but every improvement needs the owner's approval first; accessibility and security fixes do not (record them under "Deviations" below).
This page says how. If a screen needs something this page does not cover, copy the closest reference view, extend the shared component
in `apps/web/src/shared`, then add the pattern here. Do not invent a look.

Check list before a UI task is done: (1) values come from tokens only; (2) built from `src/shared` components; (3) a Playwright screenshot of
your page next to the matching reference view, differences listed in the PR; (4) axe passes including contrast (`pnpm e2e` scans real pages).

## 1. Where the values live (the only source)

| File                                 | What                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `apps/web/src/styles/tokens.css`     | CSS variables: colours (light, plus the dark variant), shadows, overlay                                                                                                                                                                                                                                                                                    |
| `apps/web/src/styles/theme.css`      | Tailwind v4 `@theme`: maps tokens to utilities; font stack, type scale, radii, layout sizes. Default palette, sizes and radii are removed, so only design values exist                                                                                                                                                                                     |
| `apps/web/src/styles/fonts.css`      | Self-hosted Inter                                                                                                                                                                                                                                                                                                                                          |
| `apps/web/src/styles/base.css`       | body font, size, focus ring, reduced motion                                                                                                                                                                                                                                                                                                                |
| `apps/web/src/styles/tokens.test.ts` | Fails on: contrast below AA for token pairs; any colour token not in a contrast pair or the explicit `DECORATIVE` list; hex/rgb/hsl/oklch/lab/lch/color-mix colours, named colours, `font-family` or raw px font sizes outside `src/styles`; any Tailwind arbitrary value (`foo-[...]`, `[&_x]:`) outside the `ARBITRARY_ALLOW` list; any JSX `style` prop |
| `apps/web/eslint.config.js`          | `no-restricted-syntax`: JSX `style` prop, colour literals and Tailwind arbitrary values are lint errors (same allow-list)                                                                                                                                                                                                                                  |

Arbitrary-value allow-list (keep it short; each entry needs a reason): `src/shared/ui/Card.tsx` (2fr:3fr definition grid, reference `.dl`);
`src/features/identity/SessionsPage.tsx` (`[&_th]`/`[&_td]` descendant padding with token spacing). No `style` exceptions exist.

Components use utilities such as `bg-surface text-ink-3 border-line rounded-lg text-sm`. Never `bg-[#...]`, `text-[13px]`, `style={{ color }}`.

## 2. Font

Inter, as in the reference (`"Inter","Segoe UI",system-ui,-apple-system,Roboto,Helvetica,Arial,sans-serif`). The reference does not embed Inter and
only names it, so it renders with whatever Inter the viewer has, else the system font. We ship the font: `@fontsource-variable/inter` (SIL OFL 1.1,
licence-compatible), imported in `fonts.css`, files bundled by Vite and served from our origin. No CDN, no third-party request (CSP, PDPA).
Weights used: 400, 500, 600 (700 only if the reference uses it).

Type scale (reference px values): `2xs` 10.5 (kbd, chip count), `xs` 11.5 (table head, small meta), `sm` 12.5 (subtitle, filter, button small),
`base` 13 (body, buttons, table cells), `md` 15 (tab label, dialog title), `lg` 18, `xl` 20 (page title, KPI value, weight 600, tracking -0.015em / -0.02em),
`2xl` 24 (auth panel title only). Line height 1.45 body.

## 3. Colour tokens and contrast

Light theme matches the reference. Ratios are WCAG 2.x contrast (text 4.5:1, UI component edges 3:1).

| Token pair                                                   | Values                       | Ratio                |
| ------------------------------------------------------------ | ---------------------------- | -------------------- |
| `ink` on `bg` / `surface`                                    | #111827 on #F3F4F6 / #FFFFFF | 16.12 / 17.74        |
| `ink-2` on `surface`                                         | #374151 on #FFFFFF           | 10.31                |
| `ink-3` on `surface` / `bg` / `surface-2`                    | #646B78                      | 5.36 / 4.87 / 5.13   |
| `on-accent` on `accent` (primary button)                     | #FFFFFF on #1D4ED8           | 6.70                 |
| `accent-ink` on `surface` (links, active tab)                | #1D4ED8 on #FFFFFF           | 6.70                 |
| `accent-2` on `accent-soft` (chips)                          | #1E40AF on #EEF3FF           | 7.85                 |
| `ok` on `ok-soft`                                            | #14742F on #E8F5EC           | 5.24                 |
| `warn` on `warn-soft`                                        | #B45309 on #FEF3E2           | 4.58                 |
| `bad` on `bad-soft`                                          | #B91C1C on #FDECEC           | 5.66                 |
| `info` on `info-soft`                                        | #0E7490 on #E6F6FA           | 4.83                 |
| `control-border` on `surface` / `surface-2` (input edge)     | #8A919D on #FFFFFF / #F9FAFB | 3.17 / 3.04          |
| `sb-ink` / `sb-ink-strong` / `sb-dim` on `sb` (navy #0F172A) | #CBD5E1 / #FFFFFF / #94A3B8  | 12.02 / 17.85 / 6.96 |
| white on avatar tiles `av-1..6`                              | all                          | >= 5.0               |

### Contrast deviations from the reference (each needed for AA)

| Token                                     | Reference | Ours    | Why                                                                                                                                                                                                                                                                                                                                                    |
| ----------------------------------------- | --------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ink-3` (secondary text)                  | #6B7280   | #646B78 | 4.39:1 on the page background; now 4.87                                                                                                                                                                                                                                                                                                                |
| `ok` (green text)                         | #15803D   | #14742F | 4.47:1 on its soft background; now 5.24                                                                                                                                                                                                                                                                                                                |
| `sb-dim` (nav group labels, "Powered by") | #64748B   | #94A3B8 | 3.75:1 on navy; now 6.96                                                                                                                                                                                                                                                                                                                               |
| `control-border` (text inputs)            | #D1D5DB   | #8A919D | 1.47:1; WCAG 1.4.11 needs 3:1 for an input edge. #8A919D is the lightest grey that keeps 3:1 on both `surface` and `surface-2` (was #858D9A). Filter buttons, the header search and the reference `.btn` keep #D1D5DB (`line-2`): they are identified by their text label, so 1.4.11 does not require a 3:1 edge. Cards and tables keep `line` #E5E7EB |

Dark theme: the reference has none. The app shipped one earlier, so it stays, derived from the same hues and tested for AA (`tokens.test.ts` runs every pair in both themes).

Colour never carries meaning alone: statuses show a dot or mark plus the word.

## 4. Layout grid and dimensions

- App shell: fixed navy sidebar 232px (collapsed 64px), sticky white header 56px, page padding 18px 24px 40px (16px on phones), 14px vertical gap between blocks. Page background `bg`.
- Below `md` (768px) the sidebar becomes a modal drawer (`ModalLayer`) opened from the header menu button: focus moves in and is trapped, Escape, the close button or the backdrop dismiss it, focus returns to the menu button.
- Sidebar: brand block (`logo-plate` rounded plate 168x74 with the logo, light in both themes, linking to the home route; then "AED Management System" 14/600 and "Asset & Service Platform" 11), group labels 11/400 `sb-dim` with padding 8px 10px 6px, nav rows 36px high with no gap (36px pitch), 6px radius, 17px icons, active row `sb-active` fill + 3px `sb-accent` bar 4px outside the row's left edge, count chip 11/600 pill (neutral, amber `warn`, red `bad`), footer: "Collapse menu" then "Powered by" Genic logo. As in the reference, Dashboard and Reports have no menu entry (the logo leads home); Settings shows only for `settings.read`.
- Header: breadcrumb (group 11.5, then current page 15/600), search 280x34 on `surface-2` with `/` hint directly before the bell, notification bell 34px, user chip (32px initials circle, name 12.5/600, role 11 `ink-3`, chevron). Theme choice and API status live in the user menu, not the header.
- Cards: `surface`, 1px `line`, radius 10px, `shadow-card`. KPI card 82px min height, padding 11px 14px, 32px icon tile radius 8px, label 11.5 `ink-3` above a 20/600 value (line height 23px).
- Controls: 34px high (small 30px), radius 6px, 13px text. Table head 38px, `surface-2`; rows 66px comfortable / 48px compact.
- Overlays: Modal 640px (wide 760px), radius 12px, `shadow-pop`; Drawer 480px from the right, `shadow-drawer`; overlay `overlay`.
- Breakpoints: Tailwind defaults (`sm` 640, `md` 768, `lg` 1024, `xl` 1280). Tables scroll horizontally inside their card, never the page.

## 5. Components (use these; do not rebuild)

| Component                                                          | Import                   | Notes                                                                                                                                                                                    |
| ------------------------------------------------------------------ | ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PageHeader`                                                       | `@/shared/ui`            | h1 20/600 + one-line subtitle + action row: outlined buttons first, solid primary last in the row                                                                                        |
| `Button`                                                           | `@/shared/ui`            | `primary` (blue), `outline`, `ghost`, `danger`; `size` md/sm. Icon 15px + label                                                                                                          |
| `Badge`                                                            | `@/shared/ui`            | dot + label pill, tones neutral/ok/warn/bad/info/accent                                                                                                                                  |
| `StatusTag`                                                        | `@/shared/status-tag`    | rounded pill with a mark; use where a bordered tag is wanted                                                                                                                             |
| `StatCard`                                                         | `@/shared/ui`            | icon tile + label + value, tone neutral/accent/ok/warn/bad/info. Grid: 4 columns at `xl`, 2 at `sm`                                                                                      |
| `Tabs`                                                             | `@/shared/ui`            | tab bar with optional counts; arrow keys; value usually a URL param. Show a count only when it is real                                                                                   |
| `Card`, `SectionCard`, `DefinitionList`                            | `@/shared/ui`            | white card; titled card with icon and action; label/value rows with em dash for empty                                                                                                    |
| `DetailHeader`                                                     | `@/shared/detail-header` | detail page header card: back link, tile, title, meta, badges, action row                                                                                                                |
| `Modal`, `Drawer`                                                  | `@/shared/ui`            | focus trap, Escape, focus restore; footer Cancel left, primary right                                                                                                                     |
| `FormSection`, `FormField`, `TextInput`, `SelectInput`, `TextArea` | `@/shared/form`          | two-column grid, label above, hint under, error red with text; inputs keep a 2px accent focus outline (WCAG 2.4.7/1.4.11) plus the reference soft ring                                   |
| `FormDialog`, `FormAlert`                                          | `@/shared/form`          | modal with a form, optional lock while a request runs; box for a failure of the whole form. Texts come from the feature                                                                  |
| `LoadingBlock`                                                     | `@/shared/states`        | loading skeleton with one status message for screen readers                                                                                                                              |
| `TextLink`                                                         | `@/shared/ui`            | blue link to a record, in tables and cards                                                                                                                                               |
| `FilterBar`, `FilterSelect`, `FilterChip`, `QuickFilter`           | `@/shared/filter-bar`    | state lives in the URL, chips remove one filter                                                                                                                                          |
| `DataTable` + `useTableUrlState`                                   | `@/shared/data-table`    | sort chevrons, `density`, optional `selection` (select-all column), `total` for "Showing 1-25 of N", "Sorted by X", `embedded` inside a list card; `ThumbCell` for the 46px product tile |
| `FilterBar`, `FilterSearch`, `FilterSelect`                        | `@/shared/filter-bar`    | grey band; 32px filter buttons with chevron opening an APG listbox (keyboard: arrows, Home/End, Enter, Escape)                                                                           |
| `ModalLayer` (`Dialog`, `Modal`, `Drawer`, phone nav)              | `@/shared/ui`            | one modal behaviour: role=dialog + aria-modal, focus in, Tab trap, Escape at document level (top layer only), background `inert`, body scroll lock, focus restored to the opener         |
| `AvatarCell`, `StatusText`, `DensityToggle`                        | `@/shared/data-table`    | initials tile + 2 lines; coloured status word + muted detail; Comfortable/Compact                                                                                                        |
| `RecordCrumbProvider`, `useRecordCrumb`                            | `@/shared/breadcrumb`    | the shell provides it; a detail page calls `useRecordCrumb(name)` and the header trail ends with that record. In memory only. Phones show only the current page                          |
| `EmptyState`, `ErrorState`                                         | `@/shared/states`        | dashed empty card; red error card with retry and trace id                                                                                                                                |

Exact search on Customers and Sites: values with 8 or more digits are refused because they look like phone numbers, so a longer postal
code (for example US ZIP+4) cannot be searched. SAP Company ID, industry and classification stay out of the browser URL, history and
storage. They live in memory with the page of the list: Back from a record restores both, while a reload, a shared link, a new visit through
the menu, leaving the customers and sites pages, sign-out or another user starts without them. An old link that carries one is cleaned on
opening. While one is active, Back does not step through the pages of the list ("First page" does), because its cursor is not in the URL.

Mass upload, export and owner report (P4a-03b). The reference shows one "Mass upload" dialog that holds the result as well. Here the
dialog only chooses kind and file; the result has its own page `/customers/imports/:id`, so that it can be left and opened again while
the API works. `/customers/exports/:id` is the page of the export email. Both addresses hold the job id only. "Inactive owners"
(`/customers/owner-report`), the two job pages and "Anonymise" are not in the reference. Left out because the API does not offer them:
the list of accepted values per column, the name of the record in the error table, and names in the owner report. Further differences:
there is no "Download these rows with the problems", because the API keeps no row content; "Download error report" gives row, column and
problem instead. The table has one line per problem, not one per row, and the counts are a plain list instead of coloured chips.
Awaiting the owner's look at the screenshots.

`/design` (dev builds only, `import.meta.env.DEV`) shows them together with fictional values. It is not in production bundles.

## 6. Screen patterns (which reference view to copy)

Screenshots in `docs/standards/ui/` (`ref-*` = reference, `ours-*` = our build).

| Pattern                   | Use for                                                                                                                                         | Reference view                                                                      | Shape                                                                                                                                                                                                                                                                                                                        |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| List page                 | every module list: AED Database, Customers, Sites, Technicians, Cabinets, Contracts, Service Visits, Helpdesk, RMA, Quotations, Invoices, Users | AED Database (`ref-list-aed-database.png`); also Helpdesk (`ref-list-helpdesk.png`) | breadcrumb header; `PageHeader` with actions; KPI `StatCard` grid; one card holding `Tabs` with counts, search + `FilterSelect` row, quick filters, "Showing 1-25 of N" line with sort note, `DataTable`, pagination                                                                                                         |
| Detail / profile page     | AED profile, customer, site, service visit, helpdesk ticket, contract, quotation and invoice view                                               | AED profile (`ref-detail-aed-profile.png`)                                          | breadcrumb with the record id as the last crumb; `DetailHeader` (back link, title, id/serial meta, status `Badge`s, action row); a row of small stat cards; `Tabs` (Overview, Location, Components, Documents, Activity ...); Overview = two `SectionCard`s side by side, left cards of linked items, right `DefinitionList` |
| Create/edit form          | add or edit any record                                                                                                                          | Add AED and New quotation (`ref-modal-form-quotation.png`)                          | `Modal` (640, or 760 wide) with title + one-line subtitle; `FormSection`s of two-column `FormField`s; required marked; system fields disabled with a hint; footer Cancel and primary Save. Long forms scroll inside the modal body, footer stays                                                                             |
| Line-item forms           | quotation, invoice, purchase order                                                                                                              | New quotation                                                                       | header fields in two columns, then a "Line items" block: outlined "Add line" and a table of lines (type, item, qty, unit price, tax, total). Totals come from the API, never computed here                                                                                                                                   |
| Drawer                    | quick view of a row, map pin, activity                                                                                                          | `.drawer` in the reference                                                          | `Drawer` 480px from the right with the same header and footer as a modal                                                                                                                                                                                                                                                     |
| Confirm / blocking dialog | cancel, retire, reverse                                                                                                                         | reference modal with a reason field                                                 | `Modal`, danger button right, reason `TextArea` required                                                                                                                                                                                                                                                                     |
| Empty and error           | any list or card                                                                                                                                | reference "empty-row"                                                               | `EmptyState` (dashed card, bold title, muted body, action), `ErrorState`                                                                                                                                                                                                                                                     |
| Auth pages                | sign-in, MFA, forgot/reset, invite, change password                                                                                             | none in the reference (no sign-in view); brand language of its sidebar              | `AuthCard`: navy brand panel left (logo plate, product name, neutral tagline), white form card right, stacked on phones. Copy never reveals whether an account exists                                                                                                                                                        |

Screens the reference shows only as lists (Service Visits, Helpdesk, Invoices, Customers) have their detail pages specified by the AED profile pattern until the owner supplies something different. If the owner's final design for a detail page differs, update this table first.

## 6a. Measured against the reference (Playwright, 1440x900, `apps/web/e2e/layout.spec.ts` asserts +-2px)

| Element                      | Reference                                                                                 | Ours before                               | Ours now                                                            |
| ---------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------- | ------------------------------------------------------------------- |
| Header search                | 280 x 34, right, next to bell                                                             | ~384 x 34 plus API badge and theme select | 280 x 34 next to the bell; theme and API status in the account menu |
| User chip                    | 32px avatar, name 12.5/600, role 11                                                       | 36px, 13 / 11.5                           | 32px, 12.5/600, 11                                                  |
| Breadcrumb current           | 15/600                                                                                    | 15/600                                    | 15/600 (parent 11.5 vs 12; within tolerance)                        |
| Nav row pitch / active       | 36px, no gap, rgba(29,78,216,.28), 3px #60A5FA bar at -4px                                | 36px + 2px gap (38 pitch), 2px bar        | 36px pitch, 3px bar at -4px                                         |
| Nav group label              | 11/400, pad 8 10 6                                                                        | 11.5/500                                  | 11/400, same padding (colour is the AA deviation)                   |
| Page h1 / subtitle / actions | y74 / y105 12.5/1.45 / y139                                                               | y74 / y99 / y131                          | y74 / y105 / y139.1                                                 |
| KPI card                     | 82h, 32px tile, label 11.5 above, value 20/600                                            | 66h, 36px tile                            | 82h, 32px tile at y212, value 20/23                                 |
| Tab                          | 46h, 13.5/500, 16px icon, 11/600 count pill, blue when active                             | 46h, 15px, no icon, 10.5 pill             | 46h, 13.5/500, icon, 11/600 pill (accent-ink on accent-soft)        |
| Filter row                   | grey band 12 16, 32h buttons, chevron, #D1D5DB border                                     | native 30h selects, #858D9A border        | grey band, 32h listbox buttons with lucide chevron, #D1D5DB border  |
| Table                        | checkbox column, sort chevrons, "Showing 1-25 of N ... Sorted by X", 66h rows, 46px thumb | none of the extras                        | all present (`selection`, `total`, `ThumbCell`); 66h rows           |

### Deviations from the reference (behaviour and looks)

Accessibility/security (no approval needed): contrast token changes above; ModalLayer modal behaviour (focus trap, inert page, Escape) for
dialogs, step-up prompt and phone drawer; filter buttons open an APG listbox; 2px focus outlines; idle warning dialog (identity spec);
MFA QR drawn locally on a light quiet zone; logo plate and QR stay light in the dark theme.
Navigation: as in the reference, Dashboard and Reports have no menu entry (`inMenu: false`); the home route and its breadcrumb stay, and the
logo links to it. The reference also hides Settings and has no other way into user or role administration (its user chip only switches demo
personas), so Settings stays in the menu for `settings.read` holders: an approved deviation (owner, 23/12/2026).
User and role administration (P2-05b): the reference has no such screens, so they reuse its patterns. Settings is the reference's "list, used
for, Open" table; Users and Roles follow the list page; one user or one role follows the profile page. The permission matrix (checkbox and
scope per permission, grouped by module) is new. The breadcrumb of a user or role ends in its name without the list between; the page has a
"Back to" link. No KPI cards or tab counts, because the API gives no counts. The history of a user from the audit log is
missing until `GET /v1/audit-events` is live (P2-04b). Awaiting the owner's look at the screenshots.
Not yet built or different (owner decision pending): header search and bell are disabled placeholders; no Columns/Preset/Export menus;
cursor paging (First/Next) instead of numbered pages; theme choice and API status live in the user menu; dark theme exists; sign-in, MFA,
forced change and recovery-code screens have no reference view; breadcrumb parent 11.5px vs 12px.

Screenshots: `docs/standards/ui/ours-shell.png`, `ours-design-gallery.png`, `ours-sign-in.png` next to `ref-list-aed-database.png`.
The `ref-*.png` captures show the prototype's sample records, so they are kept local and git-ignored: open `reference/aed-database-144.html` at 1440x900 to recreate them.

### Idle warning and session watch (identity spec "Session expiry"; `SessionExpiryWarning.tsx`)

- User activity (DEC-22): a request carries the activity header (extends the 30 min idle timeout) only when it is not a background
  call AND a real user input happened in the last 10 s (key press, pointer press, click, browser back or forward, page load;
  `USER_ACTION_WINDOW_MS` in `src/api/client.ts`). `click` is included because screen readers and voice control often activate a
  control with a click event alone; script-created events are not filtered out, because some assistive tools (voice control
  extensions) send exactly those. Reconnect refetches, retries, reads resumed after a network drop and polls never count. Query
  defaults also turn off refetch on window focus and on reconnect.
- Deadline is `session.idleExpiresAt` from GET /v1/me. Time left is measured against server time: the client keeps the offset from the
  `Date` header of the latest API response (`serverNow`), so a fast or slow client clock changes nothing. `Date` is readable because the
  API is same-origin; a cross-origin API would need `Access-Control-Expose-Headers: Date`.
- The cached /me is never trusted alone (another tab on the same session may have extended it). At 2 minutes left, and again at the
  deadline, /me is re-read in the background (no activity header) and the fresh deadline wins. One read in flight at a time, at least
  5 s apart, backing off 2 s to 30 s after failures. The re-read and "Stay signed in" are not paused while the browser reports offline:
  they fail at once, and "Stay signed in" then says the server cannot be reached.
- Every GET /v1/me goes through `readMe` and the query cache: the sign-in page's cache clear cancels a read in flight (a late reply never
  lands), and a reply for another user or another session than the cached one clears the cache and reloads the home page, so the
  previous person's data never shows under the new name. A 401 on any read goes to sign-in at once.
- Tabs: sign-in and sign-out are announced on the `htm-medico-session` BroadcastChannel as `{ type: 'signed-in' | 'signed-out' }`
  (no personal data). Without BroadcastChannel, the same type plus a timestamp is written to localStorage key `htm-medico-session`,
  whose `storage` event reaches the other tabs. A tab that hears one hides the page and re-reads /me in the background at once;
  failed re-reads are retried with the backoff above, and the page stays hidden until one succeeds.
- A reload after another person or a new session signed in discards unsaved input in this tab (form fields, unsent changes). This is
  deliberate: the old person's data must not stay on screen under the new session, and the new session must not submit the old
  person's input.
- "Stay signed in" always sends the activity header, however the button was activated (`USER_ACTION` marker). Without a readable
  `Date` header, its reply also sets the client's estimate of server time (the server just set the deadline to its now + 30 min), so
  the warning closes and opens again only at the real 2 minutes left.
- The warning dialog is modal and takes keyboard focus, so characters typed into a field at the moment it opens are lost. Keeping
  focus in the field would need a non-modal dialog (the field would otherwise be inert) and a second focus model for one dialog; not
  done. Raised for the owner as a possible improvement.
- Past the known deadline, until a read confirms the session, the page is hidden (`hidden`) behind an opaque "Checking your session"
  screen (also after waking from sleep). A successful read shows it again.
  While a re-read fails, or gives no answer for 5 s, that screen adds "Cannot reach the server. Check your connection and try again."
  to its status line and offers "Try again": an immediate background re-read (never user activity) that cancels the pending one.
- 12 hour absolute limit: a /me reply whose `idleExpiresAt` equals (or passes) its own `absoluteExpiresAt` means no request can extend
  the session. The warning then uses its own title and text ("Your session is about to end"; signed in for the maximum of 12 hours,
  save any work now) and shows as soon as it is known: at 2 minutes left, or at once when "Stay signed in" returns the capped deadline
  (for example the limit one minute after the idle deadline). Its main button is "Back to my work"; that button, Close and Escape
  only close the dialog for this deadline, with no request, so the page can be used to save work. A non-modal notice in the style of
  the reference toast (bottom right, navy; on a phone full width with equal 20 px margins) keeps the time left on screen until the end.
  Its `role="status"` element stays mounted empty and is filled when the dialog closes, so it is announced once; only the hidden
  countdown changes. While it shows, the page gets extra space at the bottom (`pb-24`) so the notice never hides the last control
  (`e2e/session-limit.spec.ts` checks this at 375x667, 390x844 and 667x375, at the page end and after Tab). The notice is its own layer
  on `<body>` (`data-live-notice`), above every dialog (z-70) and left out of a dialog's inert background; it holds nothing focusable,
  so an open dialog keeps its focus, Tab trap and Escape. While it shows, every modal layer gets the same bottom space
  (`notice-open:pb-24`), so neither the dialog nor its buttons slide under it (checked with dialogs open at 375x667, 390x844, 667x375
  and 1440x900). A capped deadline is never used as a server time reference.
- Re-read fails on the network (decision): the session is not signed out while the last known deadline is still ahead; the warning
  shows from that deadline with the countdown. 30 s after the later of the deadline and the last successful read, the tab leaves for
  sign-in (with returnTo) and drops the cache. It does not call logout, so a server session still alive (kept by another tab) is not
  ended; only this tab shows sign-in. The 30 s covers `Date` rounding and request latency.

### Email change link (identity spec DEC-18; `EmailChangeConfirmPage.tsx`)

Route `/email-change/confirm#token=...` (the notification worker must build the link this way). Same pattern as the reset and invite
pages: token from the fragment only, removed from the address bar at once, nothing posted until the one "Confirm email address" button;
every invalid link (missing, malformed, expired, used, unknown) shows one same message; success clears the cache, tells other tabs, and
leads to sign-in.

## 7. Do and don't

Do: put counts only from API data; show unbuilt modules disabled (`aria-disabled`, "Coming soon") or hide them by permission; keep one h1 per page;
label every control; keep text in `src/i18n/en.ts`; use lucide icons at 15-18px with `aria-hidden`.

Don't: write a hex colour, `font-family`, `text-[13px]`, any `foo-[...]` value or a `style` prop in a component; add a library for something `src/shared` covers;
use red/green alone to convey status; show demo numbers in production code; hide a button instead of enforcing permission on the API;
put personal data in the `q` param, URLs or the search index.
