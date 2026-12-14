# Warehouse Management System — PRD v1.2 (combined copy, archive only)

> Duplicate of docs/prd/*.md for reading. Agents must NOT read this file; use the split files.

# 00 — Overview

> Part of the Warehouse PRD v1.1. Index: `README.md`.

## 1. Product summary

### 1.1 Problem
Stock for a sports equipment and apparel shop is kept in a Word file. Finding an item, knowing real stock, preparing delivery slips for the shop, and producing reports for the shop manager are manual, slow and error-prone. Internet access is unreliable, so the tool must run on the shop's own computer without internet.

### 1.2 Goal
A Persian, offline, professional-grade application that shows at any moment exactly how much of each item (with size and colour) is in the warehouse; records every stock change as "who, when, why"; and produces the shop manager's reports in one click, ready to print on A4.

### 1.3 Success metrics
| Metric | Target |
|---|---|
| Record a typical stock entry or exit | under 20 seconds |
| Find an item by search | result under 300 ms |
| Create and print a 5-line delivery slip | under 1 minute |
| Produce the management summary | 1 click |
| Stock accuracy after 2 weeks of parallel use | under 2% of items differ |
| Data loss | zero (automatic backup, restore tested) |

### 1.4 Secondary goal
A portfolio piece: open source, clean, tested, documented. The source is public, but real shop data never enters the repository.

## 2. Product principles
1. **Offline-first.** No part of the app needs internet to work (fonts, libraries, docs are all local).
2. **The movement ledger is the source of truth.** Stock changes only by recording a movement; every movement is traceable.
3. **Fast data entry.** Daily work (entry, exit, search) is done by keyboard, without extra pages.
4. **Simple today, extensible tomorrow.** API-first design and permission-based roles, so adding a warehouse clerk, a Telegram bot or shop management later needs no rewrite.
5. **Professional in the details.** The practical definition is in `02-quality-and-nfr.md`.

## 3. Users and roles
| Role | Status | Access |
|---|---|---|
| Manager (owner) | now | everything |
| Staff (warehouse clerk) | future | records movements and invoices, edits products, adjusts stock; **cannot archive**, cannot change settings; sees purchase price only if allowed |
| Shop manager | report consumer | not a system user; receives printed or PDF reports |
| Telegram bot | future, optional | via the API; needs internet; not part of the core |

Full permission matrix: `15-auth-and-system.md`.

## 4. Scope
**In scope (v1):** custom categories and attributes; products and variants; stock movements (entry, exit, adjustment, reversal); spreadsheet-style batch entry; advanced search and filters; low-stock alerts; suppliers; delivery invoices to the shop; dashboard and printable reports; import from Word/Excel; password login with recovery; backup and restore.

**Out of scope (future):** in-shop inventory and shop management; multiple delivery destinations; Telegram bot and remote access; barcode; purchase orders; accounting; online sales; periodic stocktake (for now only manual adjustment).


---

# 01 — Business rules

> Part of the Warehouse PRD v1.1. Index: `README.md`.

## 5.1 Glossary
| Term | Meaning |
|---|---|
| Product | General item model, e.g. "Nike Air running shoe" |
| Variant | A concrete combination of a product, e.g. "black, size 42". Stock and price live on the variant |
| Variant-axis attribute | A list attribute that creates variants (size, colour) |
| Movement | One record of a stock change; immutable |
| Reversal | A counter-movement that corrects a wrong movement |

## 5.2 Movement types
| Type | Reasons | Price recorded? |
|---|---|---|
| Entry | purchase / new arrival, opening stock, return from shop (suggested) | purchase price snapshot recorded |
| Exit | delivery to shop (only through an invoice), direct sale (quick), return to supplier | only in the invoice; direct sale has no price |
| Adjustment | increase or decrease with a reason (wrong entry, damage or loss, discrepancy) | no |
| Reversal | undo one movement or one invoice | n/a |

## 5.3 Rules
| ID | Rule |
|---|---|
| BR-01 | A variant's stock changes only by recording a movement. There is no direct edit of the stock number. |
| BR-02 | Every movement has: variant, type, reason, quantity, user, recorded-at, occurred-on (past allowed, future forbidden), optional note. |
| BR-03 | Movements are never edited or deleted. A mistake is corrected with a "reversal" (counter-movement + reason). |
| BR-04 | Stock never goes negative. An exit larger than stock is rejected with a clear message. |
| BR-05 | Delivery to the shop happens only through an invoice. Stock leaves on "confirm", atomically (all lines or none). |
| BR-06 | A confirmed invoice is not editable. Cancelling it reverses all lines. |
| BR-07 | Every variant has an automatic, unique, immutable internal code. The "original code" (the item's own code) is optional and unique when present. |
| BR-08 | Each variant has one purchase price and one sale price (toman, integer). A product-level default is defined and copied to variants. Invoice prices are snapshotted at confirmation and never change afterwards. |
| BR-09 | The alert threshold has a global default and can be overridden per variant. Status: Out of stock (تمام‌شده) = 0; Low stock (کم‌موجود) = 1..threshold; In stock (موجود) otherwise. |
| BR-10 | A product, category or supplier with history is never deleted, only archived. |
| BR-11 | Stock value = quantity x purchase price. Potential profit = (sale price - purchase price) x quantity. Because direct sales are recorded without price, "realised sales profit" is not calculated. |
| BR-12 | Opening stock (from import) is shown separately from purchases in the monthly movement report. |


---

# 02 — Quality bar and non-functional requirements

> Part of the Warehouse PRD v1.1. Index: `README.md`.

## 6. Definition of "professional" (Quality Bar)
Acceptance checklist, not aspiration. Each item must be verifiable before releasing v1.
- **Data:** no path to negative stock, duplicate submit, or a lost movement; service-layer tests for stock rules with at least 90% coverage.
- **All states:** every page has designed empty, loading (skeleton), error and success states.
- **Messages:** errors in plain Persian with a remedy ("stock is 3, 5 requested"), never technical codes.
- **Keyboard:** all daily tasks work without a mouse.
- **Persian typography:** half-spaces, digits and RTL reviewed in tables, forms and print.
- **Print:** every printable template is tested on real A4 paper.
- **Data safety:** backup restore has actually been tested at least once.
- **Performance:** the budget below is measured in CI.
- **Consistency:** only design tokens are used; ad-hoc colours or spacing are forbidden.
- **Security:** hashed passwords, CSRF, lockout after failed attempts, no keys or data in Git.
- **Delivery:** install from a single zip; README, user guide and Changelog.

## 10. Non-functional requirements
| Category | Criterion |
|---|---|
| Offline | All features work without internet; no request to a CDN or external service |
| Performance | lists under 200 ms; search under 300 ms; dashboard under 1 s; 200-row batch save under 3 s |
| Capacity | designed for 20,000 variants and 500,000 movements without visible slowdown |
| Data integrity | all stock operations transactional (atomic); SQLite in WAL mode; survives sudden power loss |
| Backup | automatic, to a separate disk; restore tested; periodic health check |
| Security | hashed passwords, HttpOnly session, CSRF, login rate limit, upload validation (type and size), no secrets in the repo |
| Accessibility | AA contrast, full keyboard navigation, labels on form controls |
| Compatibility | latest Chrome, Edge, Firefox; the shop computer's OS must be confirmed (`60-open-questions.md`) |
| Print | A4 template with safe margins; correct Persian and RTL in print and PDF |
| Maintainability | automated tests, lint, semantic versioning, Changelog |


---

# 10 — Catalog: categories, attributes, products, variants

> Part of the Warehouse PRD v1.1. Priorities: **Must** required for v1, **Should** important but deferrable, **Could** if time allows.

## 7.1 Categories and attributes
| ID | Requirement | Priority |
|---|---|---|
| FR-CAT-01 | Create, edit and archive a tree of categories (parent/child, unlimited depth, custom order) | Must |
| FR-ATT-01 | Define custom attributes: name, type (list, text, number, yes/no), unit, and whether it is "variant-axis" | Must |
| FR-ATT-02 | List attributes have ordered values (for colour: a swatch) | Must |
| FR-ATT-03 | Attach attributes to categories; subcategories inherit from the parent by default and can add or remove | Must |
| FR-ATT-04 | Ready-made templates on first run: letter sizes, numeric sizes, common colours, gender (men/women/kids). All editable and deletable | Must |
| FR-ATT-05 | Quick-create an attribute or value while creating a product, without leaving the form | Should |
| FR-ATT-06 | Merge two duplicate values (e.g. two spellings of "black") without breaking stock | Could |
| FR-CAT-02 | Icon or colour for a category | Could |

## 7.2 Products and variants
| ID | Requirement | Priority |
|---|---|---|
| FR-PRD-01 | Create a product: name, category, brand, description, main image, original code (optional), default prices | Must |
| FR-PRD-02 | Auto-generate variants from selected values (size x colour matrix) and edit price and opening stock in a grid | Must |
| FR-PRD-03 | A product with no variant-axis attribute automatically gets one default variant | Must |
| FR-PRD-04 | Add or deactivate a variant after creation without losing history | Must |
| FR-PRD-05 | Automatic unique internal code per variant; optional original code; duplicate prevention | Must |
| FR-PRD-06 | Main image: pick a file or drag and drop; server-side resize and thumbnail; default placeholder image when absent | Must |
| FR-PRD-07 | Copy a product to enter similar items quickly | Should |
| FR-PRD-08 | Bulk edit several products (price, category, alert threshold) | Should |
| FR-PRD-09 | Free-form tags (new, discount, ...) | Could |

Non-axis attributes (text, number, yes/no) are stored in the product's `specs`; axis attributes are list type and create variants. Rules: `01-business-rules.md`. Schema: `31-data-model.md`.


---

# 11 — Stock movements and alerts

> Part of the Warehouse PRD v1.1. Rules: `01-business-rules.md` (BR-01..BR-06, BR-09).

## 7.3 Stock movements
| ID | Requirement | Priority |
|---|---|---|
| FR-STK-01 | Quick entry: search variant, quantity, reason, save; fully by keyboard | Must |
| FR-STK-02 | Quick exit (direct sale, return to supplier) without price; supplier per FR-SUP-02; optional free-text note | Must |
| FR-STK-03 | Batch entry and exit: spreadsheet-like grid, add rows by search, paste from Excel, per-row validation, preview, atomic save | Must |
| FR-STK-04 | Manual adjustment (increase or decrease) with a mandatory reason | Must |
| FR-STK-05 | Reverse a movement (manager only) with a reason; a counter-movement is created | Must |
| FR-STK-06 | Movement history per variant on the product page | Must |
| FR-STK-07 | Movements page: full table, filters, Excel export | Must |
| FR-STK-08 | Prevent duplicate recording (double click or form resubmit) | Must |
| FR-STK-09 | Each batch save gets a group id so the whole batch can be reversed at once | Should |
| FR-STK-10 | 10-second "undo" after saving | Should |

## 7.5 Low-stock alerts
| ID | Requirement | Priority |
|---|---|---|
| FR-NTF-01 | Compute each variant's status: Out of stock, Low stock, In stock (rule BR-09) | Must |
| FR-NTF-02 | Bell icon in the header and a dashboard card; "Out of stock" ranks above "Low stock" | Must |
| FR-NTF-03 | Global threshold in settings, per-variant override (also in bulk edit) | Must |
| FR-NTF-04 | "Needs purchase" page with filters and printable export | Must |
| FR-NTF-05 | "Seen" button to temporarily hide an alert until the next status change | Should |
| FR-NTF-06 | Optional "target stock" field; suggested purchase quantity = target - current | Should |


---

# 12 — Delivery invoices (warehouse to shop)

> Part of the Warehouse PRD v1.1. Rules: BR-05, BR-06, BR-08 in `01-business-rules.md`.

There is one fixed destination (the shop); its name, logo, address and phone are stored once in settings and printed in the invoice header.

| ID | Requirement | Priority |
|---|---|---|
| FR-INV-01 | Create an invoice: choose variants by search or from the product list (checkboxes), quantities; save as draft | Must |
| FR-INV-02 | Confirm invoice: atomic exit of all lines; on insufficient stock, list the problem lines | Must |
| FR-INV-03 | Automatic sequential number (format: see `60-open-questions.md`) | Must |
| FR-INV-04 | A4 print template: shop header (name, logo), number, Jalali date, table (row, code, name, size/colour, quantity, unit price, line total), grand total, signature boxes for deliverer and receiver | Must |
| FR-INV-05 | PDF export using the same print template | Must |
| FR-INV-06 | Option to show or hide prices on the slip | Should |
| FR-INV-07 | Cancel a confirmed invoice with a reason; stock is restored through reversals | Must |
| FR-INV-08 | Invoice history with search, filters, re-print and re-download | Must |
| FR-INV-09 | Create a new invoice from a previous one | Could |

Statuses: draft, confirmed, cancelled. Confirmed invoices store snapshots of name, variant label and prices, so old printouts never change.


---

# 13 — Dashboard and reports

> Part of the Warehouse PRD v1.1. Valuation rule: BR-11 in `01-business-rules.md`.

| ID | Requirement | Priority |
|---|---|---|
| FR-RPT-01 | Summary cards: stock value at purchase and at sale price, potential profit, number of products and variants, out of stock, low stock, today's movements | Must |
| FR-RPT-02 | Donut chart: distribution by top-level category with a "quantity / value" switch | Must |
| FR-RPT-03 | Line chart: entries, exits and net; daily, weekly or monthly; selectable range (7, 30, 90 days or custom) with Jalali dates; bucketed in the Asia/Tehran time zone | Must |
| FR-RPT-04 | Top lists: low stock, fastest moving, stagnant (no movement for 90 days) | Should |
| FR-RPT-05 | Printable A4 reports with PDF and Excel export: current stock (grouped by category), needs purchase, monthly movement (by reason), stock value (by category) | Must |
| FR-RPT-06 | **One-page management summary (A4):** total stock, values, potential profit, month movement, out-of-stock and low-stock lists, purchase suggestions, month's deliveries | Must |
| FR-RPT-07 | Month-over-month comparison on cards (percent change) | Could |


---

# 14 — Initial import

> Part of the Warehouse PRD v1.1. The shop's current stock is a Word file; import quality decides initial data quality.

| ID | Requirement | Priority |
|---|---|---|
| FR-IMP-01 | Import from Excel or CSV using a downloadable template | Must |
| FR-IMP-02 | Extract data from the existing Word file into an editable intermediate table (final structure decided after seeing the file) | Must |
| FR-IMP-03 | Preview (dry run): valid rows, warnings (possible duplicates), errors; fix before commit | Must |
| FR-IMP-04 | Column mapping; auto-create unknown categories, attributes and values after user confirmation | Must |
| FR-IMP-05 | Record each variant's stock as an "opening stock" movement; the whole import can be reversed at once | Must |
| FR-IMP-06 | Saveable import result report | Should |

Normalise Persian text on import (Arabic yeh/kaf, half-spaces, digits) so duplicates are detected correctly.


---

# 15 — Authentication, roles, system and settings

> Part of the Warehouse PRD v1.1 (includes the v1.1 appendix on login, recovery and permissions).

## 7.8 Login and users
**Decision:** username + password login with a server-side session cookie. OTP login via Telegram or email is **not part of the core** because it needs internet, which contradicts offline-first; it may be added later as an optional online method. Accounts are created only by the manager; there is no public sign-up.

| ID | Requirement | Priority |
|---|---|---|
| FR-AUT-01 | First-run setup: create the manager account with username and password | Must |
| FR-AUT-02 | Login with username and password; session via HttpOnly cookie; "remember me" (about 30 days) | Must |
| FR-AUT-03 | Strongly hashed passwords, minimum password rules, change password, temporary lockout after repeated failures | Must |
| FR-AUT-04 | Logout and terminate all sessions | Should |
| FR-AUT-05 | Permission-based access model from the start; the manager can add a staff user from the UI | Should |
| FR-AUT-06 | Record the user on every movement and invoice; activity log (login, reversal, import, settings change) | Must |
| FR-AUT-07 | **Recovery codes:** at first-run, 8 one-time codes are shown once to print or save; stored hashed. One code allows setting a new password | Must |
| FR-AUT-08 | **Local password reset:** a command or executable `reset-password` runnable only on the machine itself (for lost recovery codes); revokes all sessions and is logged | Must |
| FR-AUT-09 | Manager resets a staff password: a temporary password is generated and must be changed at next login | Must |
| FR-AUT-10 | After any reset or password change, all previous sessions of that user are revoked and the event is logged | Must |
| FR-AUT-11 | Failed login and recovery attempts are rate limited (lockout with increasing delay) | Must |
| FR-AUT-12 | Optional OTP login via Telegram or email, only when online (outside v1) | Could |

**Cookie details:** HttpOnly, `SameSite=Lax`; the `Secure` flag is set only when the app is served over HTTPS (it stays off on `localhost` and plain-HTTP LAN, otherwise the browser rejects the cookie). The session is stored server-side; "remember me" keeps it up to 30 days.

## Permission matrix
Enforced on the server, not only by hiding buttons.
| Action | Manager | Staff |
|---|---|---|
| View products, stock, movements | yes | yes |
| Create and edit products and variants | yes | yes |
| **Archive** product, variant, category, attribute | yes | **no** |
| Record entries and exits (quick and batch) | yes | yes |
| Adjust stock (reason mandatory) | yes | yes |
| Reverse a movement | yes | no |
| Create and confirm invoices | yes | yes |
| Cancel a confirmed invoice | yes | no |
| Create and edit suppliers | yes | yes |
| Archive a supplier | yes | no |
| See purchase price, stock value and profit | yes | configurable (default: no) |
| Import | yes | no |
| Settings, users, backup, reset others' passwords | yes | no |

## 7.9 Settings, backup and running
| ID | Requirement | Priority |
|---|---|---|
| FR-SYS-01 | Shop settings: name, logo, address and phone (invoice header), invoice number format | Must |
| FR-SYS-02 | Default threshold, digit style (Persian or Latin), theme (light, dark, follow system) | Must |
| FR-SYS-03 | Automatic backup on app close and daily, into a user-chosen folder (USB or second disk), keeping the last N copies | Must |
| FR-SYS-04 | "Back up now" and "Restore from backup" buttons (a safety backup is taken before restore) | Must |
| FR-SYS-05 | Health check: stored stock vs sum of movements, with a warning in settings | Should |
| FR-SYS-06 | Start with one script, auto-open the browser, show the address | Must |
| FR-SYS-07 | Access from the local network (optional, off by default) | Could |
| FR-SYS-08 | Separate command to generate seed data for the public demo | Should |


---

# 16 — Suppliers

> Part of the Warehouse PRD v1.1. Suppliers are a separate table (not free text).

| ID | Requirement | Priority |
|---|---|---|
| FR-SUP-01 | Create, edit and archive a supplier: name (unique), phone, note | Must |
| FR-SUP-02 | Choose a supplier on "purchase" entries and on "return to supplier" exits (optional for entries, mandatory for returns) | Must |
| FR-SUP-03 | Quick-create a supplier from inside the movement form | Should |
| FR-SUP-04 | Filter movements by supplier and a "purchases and returns per supplier" report | Should |
| FR-SUP-05 | A supplier with history is never deleted, only archived | Must |

Data-model change: `supplier` table; `stock_movement.supplier_id` (nullable) replaces the free-text counterparty. New page: `/suppliers`. Permissions: see matrix in `15-auth-and-system.md`.


---

# 17 — Search and filters

> Part of the Warehouse PRD v1.1.

Text search and filters are shared by all lists. Active filters appear as removable chips above the table (single or clear-all). Filters are kept in the URL and survive returning from a detail page; frequently used filters can be saved.

## 8.1 Products and variants list
| Filter | Details |
|---|---|
| Free text | name, internal code, original code, brand; Persian normalisation (Arabic yeh/kaf, half-space, Persian and Latin digits) and highlighted matches |
| Stock status | all, in stock, low stock, out of stock |
| Quantity range | from ... to ... |
| Price range | sale price and purchase price, separately |
| Category | including subcategories |
| Attributes | each variant-axis attribute (size, colour, gender...) multi-select; OR between values of one attribute, AND between attributes |
| Brand | multi-select |
| State | active or archived |
| Image | has image or no image |
| Last movement | date range (find stagnant stock) |
| Created | Jalali date range |
| Sort | name, stock, price, last movement, created (asc and desc) |

## 8.2 Movements and invoices
| List | Filters |
|---|---|
| Movements | Jalali date range, type (entry, exit, adjustment, reversal), reason, user, product or variant, category, supplier, invoice, show or hide reversed movements |
| Invoices | date range, status (draft, confirmed, cancelled), number, search by contained item |


---

# 20 — UX and visual design

> Part of the Warehouse PRD v1.1.

## 9.1 Visual direction
- **Equal light and dark themes:** each is designed and reviewed separately (dark is not an inverted light); default follows the system.
- **Warm neutral base** (charcoal and stone greys) with **one low-saturation accent**; the exact colour is chosen and approved in the design step.
- **Colour only for meaning:** red = out of stock, amber = low stock, green = success. No other decorative colours.
- **Dashboard-like but calm:** tables are the heart of the app; high information density with orderly spacing, not clutter.
- **Charts:** muted colours, direct labels on data, no exaggerated animation.

## 9.2 What must NOT appear (avoid the generic look)
Purple or blue gradients; large cards with heavy shadows and very round corners; colourful icons or emoji; glassmorphism; welcome or hero pages; filler text; the same "three cards in a row" layout everywhere; the same shadow on everything.

## 9.3 Detail principles
- Hierarchy through weight, size and spacing, not colour and shadow; thin separators.
- Tabular (equal-width) digits in tables with proper alignment; amounts with thousands separators and the word "toman".
- One icon family with constant stroke width.
- Interaction feedback under 150 ms; loading via skeletons, not big spinners.
- Each empty state explains what to do and has an action button.
- Global search and commands with **Ctrl+K**; keyboard shortcuts for entry, exit and invoice.
- Clear focus ring; at least WCAG AA contrast in both themes.

## 9.4 Main pages
| Route | Page | Note |
|---|---|---|
| /login | Login | username, password, "remember me" |
| / | Dashboard | cards, donut, line chart, alerts |
| /products | Products | table with filters, selectable columns, thumbnails |
| /products/new, /products/:id | Create and detail | tabs: info, variants (matrix), movements, invoices |
| /stock/entry | Quick entry and exit | keyboard form |
| /stock/batch | Batch entry and exit | Excel-like grid with paste |
| /movements | Movements | full table and filters |
| /invoices, /invoices/new | Invoices | list, create, print preview |
| /reports | Reports | management summary and printable reports |
| /alerts | Needs purchase | alerts and purchase suggestions |
| /categories, /attributes | Categories and attributes | tree and value management |
| /suppliers | Suppliers | list and edit |
| /import | Import | steps: file, mapping, preview, commit |
| /settings | Settings | shop, threshold, appearance, backup, users |

## 9.5 Reference quick-entry flow
1) focus on search; 2) type part of a name or code; 3) pick with Enter; 4) quantity; 5) Enter to save and start the next. The chosen variant shows its image, current stock and status to reduce mistakes. Errors appear in the same row, in plain Persian.

## 9.6 Localisation
- Vazirmatn font bundled locally (no CDN).
- Persian or Latin digits via one setting; default Persian.
- Jalali calendar everywhere; store Gregorian (UTC), display Jalali in the Asia/Tehran zone.
- Amounts in toman, integer, with thousands separators.
- Persian search normalisation (Arabic yeh/kaf, half-space, digits).

## 9.7 Design process
Before coding, design four key screens in a design tool, in both themes: **1) dashboard, 2) product creation with the variant matrix, 3) batch entry, 4) A4 delivery slip.** What is settled in these four defines the design tokens (colour, spacing, type); all other pages are built from them.


---

# 30 — Architecture and engineering standards

> Part of the Warehouse PRD v1.1 (includes the v1.1 frontend and backend standards).

**Idea:** one application. The frontend is built once and served by Django itself: one process, one port, no Docker on the shop computer.

## 11. Stack
| Layer | Choice | Reason |
|---|---|---|
| Backend | Python, Django (current LTS), Django REST Framework | mature, ORM and migrations, built-in auth, sessions, CSRF and permissions |
| Database | SQLite (WAL) | single file, simple backup, enough for this scale; movable to PostgreSQL |
| Auth | Session + HttpOnly cookie + CSRF | right for a local app; simpler and safer than JWT here |
| Frontend | React, TypeScript, Vite | type safety and strong tooling |
| Client data | TanStack Query, TanStack Table (virtualised grid for batch entry) | caching and fast tables |
| Forms | React Hook Form + Zod | live validation |
| Styling | Tailwind CSS + shadcn/ui + design tokens | full control of the look |
| Charts | Recharts | donut and line |
| Dates | a Jalali calendar library (e.g. date-fns-jalali) | Jalali display |
| Image, Excel, Word | Pillow, openpyxl, python-docx | no external service |
| Print and PDF | HTML template with A4 print CSS; the PDF method is chosen in phase 0 with a Persian sample | installing WeasyPrint on Windows is painful |
| Packaging | start script and a zip in GitHub Releases (portable Python + built frontend) | install without internet |
| Tests | pytest, Vitest, Playwright | |
| CI | GitHub Actions for tests and lint only | |

Exact versions of every tool are verified from official sources at project start.

## Architecture rules
1. API-first: every feature first in the API, then the UI; a Telegram bot or mobile app would use the same API.
2. Stock logic only in `StockService`; views, import and invoices only call it.
3. The frontend never computes stock; it only displays.
4. Money: integer toman. Time: UTC in the database.
5. No external resource (CDN, font, image) at runtime.

## Parallel development
Server and client are built at the same time, contract-first: the committed `docs/api/openapi.yaml`
is the shared contract; the client uses MSW mocks and generated types until endpoints exist; each
feature has a contract issue, then a server issue and a client issue that run in parallel; the CI
fails on a stale spec. Full rules: root `CLAUDE.md` section 10.

## Frontend standards
| Area | Rule |
|---|---|
| Structure | feature folders `features/<name>/{api,hooks,components,lib}`; `pages` only composes and has no logic |
| API layer | one HTTP client (CSRF, standard errors, redirect to login on 401); types generated from the backend's OpenAPI spec, not hand-written |
| React Query | keys built only in `queryKeys.ts` (never inline); one custom hook per query and mutation (e.g. `useProducts`, `useCreateMovement`); defined cache invalidation after each mutation (movement -> products, dashboard, alerts) |
| Stock in UI | no optimistic updates on stock; the server is the only authority |
| TanStack Table | server-side pagination, sorting, filtering; columns defined in separate files; virtualised batch grid; column chooser and row density |
| React Hook Form + Zod | one Zod schema per form; Persian messages; server errors mapped onto the right field; server is the validation authority, client improves UX; each form submit carries an idempotency key |
| Filter state | filters, sort and page live in the URL (shareable, refresh-safe, correct back button); not duplicated in separate state |
| Global state | no Redux; server state in React Query, UI state local or in the URL, light settings (theme, digits) in one simple Context |
| Errors and states | global ErrorBoundary, 403 and 404 pages, standard toast, skeleton and empty state for every list |
| Code quality | TypeScript `strict`, no `any`, ESLint and Prettier enforced in CI |
| Accessibility | `jsx-a11y` in lint and automated accessibility tests on main pages |
| Tests | Vitest + Testing Library for hooks and pages; MSW for API mocking; Playwright for three critical paths (login, record movement, confirm invoice) |
| Performance | lazy routes and code splitting; `memo` only after measuring |

## Backend standards
- Business logic only in the service layer; views are thin.
- Ruff for lint and format, pytest for tests, type hints on services.
- Every non-reversible decision has an ADR; domain terms live in `GLOSSARY.md` (the coding tool reads them before every task).
- Guard tests for BR-01..BR-06 exist from phase 0 and are mandatory in CI.
- Migrations only through Django's own tooling; no manual database edits.


---

# 31 — Data model (logical)

> Part of the Warehouse PRD v1.1 (includes the supplier change).

| Table | Key fields | Rules |
|---|---|---|
| category | name, parent (optional), order, archived, icon/colour | simple tree via parent; no physical delete |
| attribute | name, type (list/text/number/boolean), unit, is variant-axis | |
| attribute_option | attribute, label, order, colour | for list attributes |
| category_attribute | category, attribute, required?, order | inheritance from parent at application level |
| product | name, category, brand, description, main image, original code, default prices, specs (JSON for non-axis attributes), archived | |
| variant | product, internal code (unique, immutable), original code (unique, optional), purchase price, sale price, stock (stored), alert threshold (optional), target stock (optional), archived | `CHECK (stock >= 0)` |
| variant_option | variant, attribute, option | unique on (variant, attribute); prevent two variants of one product with the same combination |
| supplier | name (unique), phone, note, archived | never physically deleted |
| stock_movement | variant, type, reason, quantity (signed), unit price snapshot, occurred-on, recorded-at, user, note, supplier (optional), invoice (optional), group id, reversed movement (for reversals, unique), submit idempotency key | append-only; `CHECK` that the quantity sign matches the type |
| invoice | number (unique), status, dates, user, cancel reason, total | |
| invoice_item | invoice, variant, quantity, unit price and item name (snapshot), line total | old printouts never change when prices or names change |
| import_batch | source file, user, status, summary | allows whole-import reversal |
| app_setting | key, value | shop name and logo, threshold, digits, invoice number format |
| audit_log | user, action, entity, changes (JSON without secrets), IP, time | |
| alert_ack | variant, status at acknowledgement, time | for "seen" |
| recovery_code | user, code hash, used-at | 8 one-time codes per manager (FR-AUT-07) |

## Stock integrity rules
1. Stored stock is updated only inside `StockService`, in the same transaction that inserts the movement. No database trigger updates it, so it is never counted twice.
2. Write transactions in SQLite run in IMMEDIATE mode so two concurrent writes cannot make stock negative or wrong (verify the exact Django option name for the chosen version).
3. Changing or deleting a movement is forbidden in the application layer and also blocked by a database trigger.
4. A health-check command compares stored stock with the sum of movements and reports mismatches (FR-SYS-05).
5. Required indexes: movement (variant, occurred-on), (occurred-on), (type, occurred-on), (user, occurred-on); variant (product); product (category).
6. Search uses a Persian-normalised text column and FTS5 for fast prefix search.


---

# 40 — Acceptance criteria

> Part of the Warehouse PRD v1.1. AC-23 to AC-25 were added in v1.1.

| ID | Scenario | Success criterion |
|---|---|---|
| AC-01 | First run | create the manager account, log in, and stay logged in after closing the browser with "remember me" |
| AC-02 | Shoe with sizes 39-45 and 3 colours | 21 variants with automatic internal codes; default price copied to all |
| AC-03 | Shorts with colour only | no size column is shown |
| AC-04 | Create a new category and attribute ("season") | no code change; the attribute appears in the product form of that category |
| AC-05 | Enter 10 units of a variant | an entry movement is recorded and stock becomes 10 |
| AC-06 | Direct sale of 3 units | exit movement without price; stock 7 |
| AC-07 | Exit of 8 from stock 7 | rejected with the message "stock is 7" |
| AC-08 | Double click on save | only one movement is recorded |
| AC-09 | Stock reaches the threshold or below | "low stock" in the bell and dashboard; at zero, red "out of stock" with top priority |
| AC-10 | Paste 50 rows from Excel with 2 bad rows | errors shown in preview; save only after fixing, atomically |
| AC-11 | 5-line invoice | on confirm, 5 exit movements referencing the invoice; A4 slip with correct Persian; identical PDF |
| AC-12 | Cancel a confirmed invoice | 5 reversals and stock restored; status "cancelled" |
| AC-13 | Reverse one wrong movement | counter-movement with a reason; both visible in history |
| AC-14 | Search "Nike shoe 42" (including Arabic yeh/kaf variants) | result under 300 ms with highlighting |
| AC-15 | Combined filter: category, size, low stock, price range | correct result with active chips |
| AC-16 | Dashboard | donut (quantity/value) and 30-day line chart with Jalali dates; totals equal the sum of movements |
| AC-17 | Management summary | one A4 page with values, potential profit, out-of-stock and low-stock, month movement |
| AC-18 | Backup and restore | closing the app writes a backup into the chosen folder; restoring on a clean machine returns the same data |
| AC-19 | No internet | everything works and no external request is made |
| AC-20 | Power cut during batch save | either all rows are saved or none |
| AC-21 | Import a sample Word file | preview, commit as "opening stock", and whole-import reversal |
| AC-22 | Switch theme | no flash or jump; persists after reopening |
| AC-23 | Lost password | a recovery code sets a new password; the code cannot be used twice; all old sessions are revoked; the event is logged |
| AC-24 | Staff user tries to archive a product (direct API call) | server returns 403; the UI hides the action |
| AC-25 | Return to supplier | supplier is mandatory; exit is recorded with the supplier; appears in the supplier filter |


---

# 50 — Phasing and risks

> Part of the Warehouse PRD v1.1. Estimates are rough, for one person, and become precise after phase 0. Every phase ends with something runnable.

## 14. Phases
| Phase | Content | Time |
|---|---|---|
| 0 — Skeleton | repo, CI, Django + Vite, serve frontend from Django, run script, local font, login, Persian PDF sample on the shop computer, design of the 4 key screens, **GLOSSARY, initial ADRs, root and sub CLAUDE.md files, guard tests, dev proxy, OpenAPI export and type generation, MSW setup, and one walking-skeleton endpoint working end to end (server + client)** | 1 week |
| 1 — Core | categories, attributes and templates, products and variant matrix, StockService with tests, quick entry and exit, reversal, thresholds and alerts, search and filters, backup, **suppliers, recovery codes, permission matrix** | 3 weeks |
| 2 — Import and batch | Word/Excel import, batch grid. **After this phase, 2 weeks of parallel use in the shop begin.** | 1-2 weeks |
| 3 — Invoice and print | delivery invoice, A4 template, PDF, history, cancellation | 1-2 weeks |
| 4 — Dashboard and reports | cards, donut, line chart, printable reports, management summary | 2 weeks |
| 5 — Polish and release | Quality Bar review, zip package, README, guide, seed data, screenshots, licence | 1-2 weeks |
| Later | staff roles UI refinements, in-shop stock, Telegram bot, barcode, purchase orders | — |

## 15. Risks and mitigation
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Messy Word file | high | medium | see a sample early; extract into an editable intermediate table; dry run |
| Complexity of variant matrix and batch grid | high | high | design early; prototype in phase 0 and 1; test in isolation |
| Persian print and PDF on Windows | medium | high | sample in phase 0 on the shop computer |
| Data loss | medium | high | WAL, backup to a second disk, tested restore, UPS |
| Scope creep | high | medium | only Must in v1; every addition removes an equal item |
| Generic-looking UI | medium | medium | early design of 4 screens, tokens, review against `20-ux-ui.md` section 9.2 |
| Wrong stock from data-entry mistakes | medium | high | validation, undo, reversal, 2 weeks parallel use |
| Data leak in the public repo | low | high | `.gitignore`, secret scan before commit, only fake data in the repo |
| Dependency incompatibility | medium | low | pin versions; zip includes dependencies |
| Single-developer time limit | high | medium | each phase delivers something usable |


---

# 60 — Open questions and required inputs

> Part of the Warehouse PRD v1.1. Do not guess these; ask the owner.

| # | Topic | Why it matters |
|---|---|---|
| 1 | **The Word file of products** (prices may be removed) | decides the exact import method |
| 2 | OS and specs of the shop computer | packaging and PDF method |
| 3 | Shop name, logo and invoice header text | print template |
| 4 | Price on the delivery slip: sale, purchase, or none? (suggested: sale price with a hide option) | template and reports |
| 5 | Invoice number format (suggested: 1405-0001, restarting each year) | FR-INV-03 |
| 6 | Is "target stock" needed for suggested purchase quantity? | FR-NTF-06 |
| 7 | Is "return from shop" needed as an entry reason? | `01-business-rules.md` 5.2 |
| 8 | Should a future staff user see purchase price and profit? | permission model |
| 9 | Source licence: MIT or AGPL | public release |
| 10 | Application name | repo, UI and slips |
| 11 | Accent colour and preferred visual references | `20-ux-ui.md` |
| 12 | Backup location and number of copies (USB, second disk) | FR-SYS-03 |


---

