# Plan 02 — Phase 1: Core (DRAFT)

> Milestone `phase-1`. Goal per `50-plan-and-risks.md` §14: categories, attributes and
> templates, products and variant matrix, StockService with tests, quick entry and exit,
> reversal, thresholds and alerts, search and filters, backup, suppliers, recovery codes,
> permission matrix. S ≈ ≤2 h, M ≈ ≤4 h of focused work.
> Self-contained sub-issues per `00-overview.md` §3: max 5 checklist items, one side,
> Allowed paths; staff-fixture 403 tests for every manager-only write endpoint (G4).

---

## P1-0 — Platform basics: settings store, permission framework, audit log
- PRD: FR-SYS-01 (store), FR-SYS-02 (default values), FR-AUT-06 (log), permission matrix `15-auth-and-system.md` §7.8.
- Goal: settings key/value store with typed defaults; roles + base permission classes + staff test fixtures; audit-log model and helper. Later features build on all three.
- Blocked by: P0-4

### P1-0/contract
- PRD: FR-SYS-01, FR-SYS-02, FR-AUT-06.
- Side: contract
- Allowed paths: `docs/api/`
- Blocked by: P0-4/server
- Size: S
- Acceptance checklist:
  - [ ] Spec: settings get/set (keys: global alert threshold, digit style, theme, shop name, logo path, address, phone, invoice number format), with defaults and validation.
  - [ ] Spec: current-user payload gains role + permission flags (incl. whether purchase price, stock value and profit are visible); standard 403 shape.

### P1-0/server-a — Settings store
- PRD: FR-SYS-01, FR-SYS-02 (storage half; UI is P5-1).
- Side: server
- Allowed paths: `server/`, `docs/api/`
- Blocked by: P1-0/contract
- Size: S
- Acceptance checklist:
  - [ ] `app_setting` key/value model per `31-data-model.md`; typed get/set service with defaults for all keys above.
  - [ ] Settings changes audit-logged (uses P1-0/server-c helper); settings write is manager-only (staff-fixture 403 test).

### P1-0/server-b — Permission framework
- PRD: permission matrix `15-auth-and-system.md` §7.8; FR-AUT-05 (framework half).
- Side: server
- Allowed paths: `server/`
- Blocked by: P1-0/contract
- Size: S
- Acceptance checklist:
  - [ ] Roles manager/staff; base permission classes per the matrix; `perm('...')` map exposed to payloads.
  - [ ] Test fixtures: staff user factory so 403 tests work before any staff UI exists.
  - [ ] Shared price-visibility mechanism (serializer mixin or permission flag): purchase price, stock value and profit are omitted for staff by default; every later payload exposing them must use it (staff-fixture test).

### P1-0/server-c — Audit log
- PRD: FR-AUT-06 (helper half; viewer is P1-12).
- Side: server
- Allowed paths: `server/`
- Blocked by: P1-0/contract
- Size: S
- Acceptance checklist:
  - [ ] `audit_log` model per `31-data-model.md` (JSON changes without secrets); `audit.record(...)` helper.
  - [ ] Login/logout events from P0-4 and settings changes recorded through it (test).

### P1-0/integration
- PRD: FR-AUT-06; matrix §7.8.
- Side: integration
- Allowed paths: `client/e2e/`
- Blocked by: P1-0/server-a, P1-0/server-b, P1-0/server-c
- Size: S
- Acceptance checklist:
  - [ ] Playwright: staff fixture user gets 403 on a settings write; setting round-trips via API.

## P1-1 — Categories & attributes
- PRD: FR-CAT-01, FR-ATT-01..04 (`10-catalog.md` §7.1); AC-04; BR-10.
- Goal: category tree with archive; custom attributes (types, axis flag, ordered values, swatch); category↔attribute attachment with inheritance; ready-made templates.
- Blocked by: P0-4 (server halves: P1-0)

### P1-1/contract
- PRD: FR-CAT-01, FR-ATT-01..03.
- Side: contract
- Allowed paths: `docs/api/`
- Blocked by: P0-4/server
- Size: S
- Acceptance checklist:
  - [ ] Spec: category CRUD + archive + reorder; attribute/option CRUD (ordered, colour); attach/detach; templates seed.
  - [ ] Errors: duplicate name, tree cycle, archive rules.

### P1-1/server-a — Models, tree, inheritance, archive + permission
- PRD: FR-CAT-01, FR-ATT-01..03; BR-10.
- Side: server
- Allowed paths: `server/`, `docs/api/`
- Blocked by: P1-1/contract, P1-0/server-b
- Size: M
- Acceptance checklist:
  - [ ] Models per `31-data-model.md`; archive-only delete for entities in use (BR-10 test).
  - [ ] Cycle prevention; inheritance: child sees parent attributes unless overridden (test).
  - [ ] Manager-only archive: staff-fixture 403 test (G4).

### P1-1/server-b — Template seeding + AC-04
- PRD: FR-ATT-04; AC-04.
- Side: server
- Allowed paths: `server/`
- Blocked by: P1-1/server-a
- Size: S
- Acceptance checklist:
  - [ ] First-run seeding of FR-ATT-04 templates, editable/deletable afterwards (test).
  - [ ] AC-04: new category + "season" attribute via API, no code change (test).

### P1-1/client
- PRD: FR-CAT-01, FR-ATT-01..04 (UI half).
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P1-1/contract, P0-5/b
- Size: M
- Acceptance checklist:
  - [ ] `/categories` tree + `/attributes` options editor (swatch, order); create/edit/archive flows.
  - [ ] Inheritance indicator; Persian empty/loading/error states; keyboard-usable; URL-held list state.

### P1-1/integration
- PRD: AC-04.
- Side: integration
- Allowed paths: `client/e2e/`
- Blocked by: P1-1/server-b, P1-1/client
- Size: S
- Acceptance checklist:
  - [ ] Playwright AC-04: category → list attribute → attach → appears in that category's product form.

## P1-2 — Products & variants
- PRD: FR-PRD-01..06; BR-07, BR-10; AC-02, AC-03.
- Goal: products with variant matrix (isolated, high-risk), internal codes, images, detail tabs.
- Blocked by: P1-1

### P1-2/contract
- PRD: FR-PRD-01..05.
- Side: contract
- Allowed paths: `docs/api/`
- Blocked by: P1-1/contract
- Size: S
- Acceptance checklist:
  - [ ] Spec: product CRUD + archive; variant generation; variant update (price, threshold, original code, deactivate); image upload; paginated list.
  - [ ] Errors: duplicate original code, invalid matrix, image too large/wrong type.

### P1-2/server-a — Product/variant models, codes, archive + permission
- PRD: FR-PRD-01, FR-PRD-05; BR-07, BR-10.
- Side: server
- Allowed paths: `server/`
- Blocked by: P1-2/contract, P1-0/server-b
- Size: S
- Acceptance checklist:
  - [ ] Product + variant + variant_option models per `31-data-model.md` (`CHECK stock >= 0`, unique combinations).
  - [ ] Internal code auto, unique, immutable; original code optional-unique (BR-07 tests); archive-only delete with history (BR-10 test).
  - [ ] Manager-only archive: staff-fixture 403 test (G4).
  - [ ] Variant purchase price goes through the P1-0 visibility mechanism (staff-fixture test: omitted).

### P1-2/server-b — Matrix generation + variant lifecycle
- PRD: FR-PRD-02, FR-PRD-03, FR-PRD-04; AC-02, AC-03.
- Side: server
- Allowed paths: `server/`
- Blocked by: P1-2/server-a
- Size: S
- Acceptance checklist:
  - [ ] AC-02: 39–45 × 3 colours → 21 variants, default price copied (test); FR-PRD-03 default variant (test).
  - [ ] AC-03: colour-only → no size column (test); add/deactivate variant keeps history (FR-PRD-04 test).

### P1-2/server-c — Image upload
- PRD: FR-PRD-06.
- Side: server
- Allowed paths: `server/`
- Blocked by: P1-2/server-a
- Size: S
- Acceptance checklist:
  - [ ] Upload with type/size validation (NFR security row); Pillow resize + thumbnail; placeholder when absent (test).

### P1-2/client-a — Product list + detail shell
- PRD: FR-PRD-01 (list half); `20-ux-ui.md` §9.4.
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P1-2/contract, P0-5/b
- Size: S
- Acceptance checklist:
  - [ ] `/products` list (thumbnails, server-side pagination/sort) + detail shell with tabs (info, variants, movements, invoices placeholders).

### P1-2/client-b — Variant matrix grid — HIGH RISK, ISOLATED
- PRD: FR-PRD-02 (grid half); AC-02 (UI half).
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P1-2/contract, P0-5/b, P0-5/c
- Size: M
- Acceptance checklist:
  - [ ] Matrix generation UI: select axis values → grid rows (edit price + opening stock per row), built isolated first per risk table.
  - [ ] All states; Zod validation, Persian messages; matches the owner's final design.

### P1-2/client-c — Image upload UI
- PRD: FR-PRD-06 (UI half).
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P1-2/contract, P0-5/b
- Size: S
- Acceptance checklist:
  - [ ] Pick or drag-and-drop with preview and progress; placeholder display when absent.

### P1-2/client-d — Product create/edit form
- PRD: FR-PRD-01 (form half).
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P1-2/contract, P0-5/b
- Size: M
- Acceptance checklist:
  - [ ] Name, category, brand, description, original code, default prices.
  - [ ] Per-category attribute inputs (non-axis specs from FR-ATT-03 attachment); Zod + Persian errors.

### P1-2/client-e — Variants tab editing
- PRD: FR-PRD-04 (UI half), FR-PRD-02 (price edit).
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P1-2/contract, P0-5/b
- Size: S
- Acceptance checklist:
  - [ ] Variants tab: edit price and original code; add or deactivate a variant with confirm (the alert-threshold override UI is owned by P1-7/client).

### P1-2/integration
- PRD: AC-02, AC-03; FR-PRD-04.
- Side: integration
- Allowed paths: `client/e2e/`
- Blocked by: P1-2/server-b, P1-2/client-b, P1-2/client-d, P1-2/client-e
- Size: S
- Acceptance checklist:
  - [ ] Playwright AC-02 (21 variants) and AC-03 (no size column).
  - [ ] Create product through the form → deactivate a variant → history kept (G5).

## P1-3 — Suppliers
- PRD: FR-SUP-01, FR-SUP-05; BR-10; AC-25 (picker part; movement flow is P1-5).
- Goal: supplier CRUD + archive + reusable picker. (F2: no movement FK or payload here.)
- Blocked by: P1-0

### P1-3/contract
- PRD: FR-SUP-01.
- Side: contract
- Allowed paths: `docs/api/`
- Blocked by: P0-4/server
- Size: S
- Acceptance checklist:
  - [ ] Spec: supplier CRUD + archive; list with name search. (Movement payload supplier field is P1-5/contract — F2.)
  - [ ] Errors: duplicate name.

### P1-3/server
- PRD: FR-SUP-01, FR-SUP-05; BR-10.
- Side: server
- Allowed paths: `server/`, `docs/api/`
- Blocked by: P1-3/contract, P1-0/server-b
- Size: S
- Acceptance checklist:
  - [ ] Supplier model per `31-data-model.md` (name unique); archive-only delete with history (FR-SUP-05 test).
  - [ ] Manager-only archive: staff-fixture 403 test (G4, d).

### P1-3/client
- PRD: FR-SUP-01 (UI half).
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P1-3/contract, P0-5/b
- Size: S
- Acceptance checklist:
  - [ ] `/suppliers` list/create/edit/archive, all states; searchable picker component for P1-5 reuse.

### P1-3/integration
- PRD: FR-SUP-01.
- Side: integration
- Allowed paths: `client/e2e/`
- Blocked by: P1-3/server, P1-3/client
- Size: S
- Acceptance checklist:
  - [ ] Playwright: create supplier, see it in the picker; staff cannot archive (403).

## P1-4 — StockService & movement core (server only)
- PRD: BR-01..BR-04; FR-STK-08 (server half); `31-data-model.md` integrity rules 1–5.
- Goal: the only writer of stock — guard tests first (as xfail markers), then model fields, trigger and indexes, service, idempotency.
- Blocked by: P1-2, P1-3 (the nullable supplier FK needs the supplier model)

### P1-4/a — Guard tests BR-01..BR-06, tests-first
- PRD: BR-01..BR-06 (BR-05/06 enabled when P3-1 and P3-3 land); AC-07 (server half).
- Side: server
- Allowed paths: `server/`
- Blocked by: P1-2/server-a, P1-3/server
- Size: S
- Acceptance checklist:
  - [ ] Guard tests written FIRST against service seams and merged as `xfail(strict=True)` (or skipped with a reason) so CI stays green: BR-01 stock only by movement; BR-02 no future occurred-on; BR-03 immutability; BR-04 non-negative "stock is N"; BR-05/06 seams.
  - [ ] Tests named after the IDs and run in the mandatory CI job from P0-1/c; P1-4/b, c and d remove each marker when its rule becomes true; BR-05/BR-06 stay marked until P3-1 and P3-3.

### P1-4/b — Movement model fields, CHECK, FKs
- PRD: BR-02; `31-data-model.md` (stock_movement).
- Side: server
- Allowed paths: `server/`
- Blocked by: P1-4/a
- Size: S
- Acceptance checklist:
  - [ ] All BR-02 fields incl. `occurred_on` (future rejected); `CHECK` quantity sign vs type; BR-02 marker removed.
  - [ ] Nullable supplier FK; `invoice_id` as a plain nullable integer with NO FK (the FK is added by a migration in P3-1/server); group id; idempotency-key column.

### P1-4/c — Append-only trigger, reversal link, indexes
- PRD: BR-03; `31-data-model.md` integrity rules 3, 5.
- Side: server
- Allowed paths: `server/`
- Blocked by: P1-4/b
- Size: S
- Acceptance checklist:
  - [ ] Append-only DB trigger blocks update and delete; BR-03 marker removed.
  - [ ] Unique reversal link; integrity-rule-5 indexes.

### P1-4/d — StockService core
- PRD: BR-01, BR-04; `31-data-model.md` integrity rules 1–2.
- Side: server
- Allowed paths: `server/`
- Blocked by: P1-4/c
- Size: M
- Acceptance checklist:
  - [ ] One transaction: stock update + movement insert; IMMEDIATE-mode writes; concurrency test (rule 2).
  - [ ] Never negative (BR-04 marker removed); sign derived from type; price snapshot fields (BR-08 half).
  - [ ] Test: stock changes only through the service (BR-01 marker removed; architecture rule 2).

### P1-4/e — Idempotency keys
- PRD: FR-STK-08 (server half); AC-08 (server half).
- Side: server
- Allowed paths: `server/`
- Blocked by: P1-4/d
- Size: S
- Acceptance checklist:
  - [ ] Same key returns the original result and records exactly one movement (AC-08 test).

## P1-5 — Quick entry, exit & adjustment
- PRD: FR-STK-01, 02, 04, 08 (client half); BR-02 (occurred_on); AC-05..AC-08; FR-SUP-02; AC-25 (rejection half — F2); open question 7 (reason list).
- Goal: keyboard-first entry/exit/adjustment; supplier on purchase/return; duplicate-submit protection.
- Blocked by: P1-3, P1-4

### P1-5/contract
- PRD: FR-STK-01, 02, 04; FR-SUP-02; BR-02 (occurred_on); BR-08 (entry price snapshot).
- Side: contract
- Allowed paths: `docs/api/`
- Blocked by: P1-3/contract, P1-4/a
- Size: S
- Acceptance checklist:
  - [ ] Spec: create-movement (type, reason, variant, quantity, `occurred_on`, note, supplier, idempotency key); reasons per `01-business-rules.md` §5.2; the payload carries the supplier field (F2).
  - [ ] Errors: negative stock wording, unknown variant, missing supplier on return, missing adjustment reason, future `occurred_on`, duplicate key returns the original result.

### P1-5/server
- PRD: FR-STK-04; FR-SUP-02; BR-02 (occurred_on); BR-08 (entry snapshot); AC-05, AC-06, AC-07, AC-25.
- Side: server
- Allowed paths: `server/`, `docs/api/`
- Blocked by: P1-5/contract, P1-3/server, P1-4/e
- Size: S
- Acceptance checklist:
  - [ ] Endpoints call only `StockService` (view-level test).
  - [ ] AC-05 (entry 10 → stock 10), AC-06 (sale 3 → stock 7, no price), AC-07 (exit 8 from 7 rejected "stock is 7") tests.
  - [ ] Adjustment requires reason (FR-STK-04); return-to-supplier without supplier rejected (AC-25 server half, F2).
  - [ ] `occurred_on` defaults to today; past allowed, future rejected (BR-02 test).
  - [ ] Entry movements record the purchase-price snapshot taken from the variant at record time (BR-08, §5.2 test).

### P1-5/client
- PRD: FR-STK-01, 02, 08 (client half); BR-02 (date field); AC-08 (client half); `20-ux-ui.md` §9.5.
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P1-5/contract, P0-5/b
- Size: M
- Acceptance checklist:
  - [ ] `/stock/entry` keyboard flow per §9.5 (search → Enter → quantity → Enter → next; image, stock, status shown).
  - [ ] Idempotency key per submit; double click records once (AC-08 client test with MSW); no optimistic stock.
  - [ ] Adjustment mode (mandatory reason) + supplier picker on relevant reasons; in-row Persian errors; all states.
  - [ ] Optional date field (Jalali picker, default today); future dates rejected with a Persian message (BR-02).

### P1-5/integration
- PRD: AC-05..AC-08; AC-25.
- Side: integration
- Allowed paths: `client/e2e/`
- Blocked by: P1-5/server, P1-5/client
- Size: S
- Acceptance checklist:
  - [ ] Playwright AC-05..AC-08 incl. double-click; return-to-supplier rejection without supplier.

## P1-6 — Reversal & movement history
- PRD: FR-STK-05, FR-STK-06; AC-13; matrix (reversal manager-only).
- Goal: reverse one movement (manager) with reason → counter-movement; history tab on product page.
- Blocked by: P1-5

### P1-6/contract
- PRD: FR-STK-05, FR-STK-06.
- Side: contract
- Allowed paths: `docs/api/`
- Blocked by: P1-5/contract
- Size: S
- Acceptance checklist:
  - [ ] Spec: reverse-movement (id, reason); movements-by-variant list.
  - [ ] Errors: already reversed, reversal of reversal, forbidden role.

### P1-6/server
- PRD: FR-STK-05; AC-13 (server half).
- Side: server
- Allowed paths: `server/`, `docs/api/`
- Blocked by: P1-6/contract, P1-5/server, P1-0/server-b
- Size: S
- Acceptance checklist:
  - [ ] Reversal → one counter-movement (unique link), stock updated atomically (test); re-reversal rejected (test).
  - [ ] Reversal manager-only: staff-fixture 403 test (G4).

### P1-6/client
- PRD: FR-STK-06; AC-13 (UI half).
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P1-6/contract, P0-5/b
- Size: S
- Acceptance checklist:
  - [ ] Movements tab: type, reason, quantity, user, Jalali date, reversed badge; manager-only reverse action with reason dialog; Persian messages.

### P1-6/integration
- PRD: AC-13.
- Side: integration
- Allowed paths: `client/e2e/`
- Blocked by: P1-6/server, P1-6/client
- Size: S
- Acceptance checklist:
  - [ ] Playwright AC-13: reverse → counter-movement with reason, both visible in history.

## P1-7 — Alerts & needs-purchase
- PRD: FR-NTF-01..04; BR-09; AC-09; open question 6 (FR-NTF-06 Should → backlog).
- Goal: per-variant status per BR-09, thresholds (global default from P1-0 store + override), bell, needs-purchase page with printable export.
- Blocked by: P1-0, P1-4

### P1-7/contract
- PRD: FR-NTF-01..04.
- Side: contract
- Allowed paths: `docs/api/`
- Blocked by: P1-0/contract, P1-2/contract
- Size: S
- Acceptance checklist:
  - [ ] Spec: status computed server-side on variant payloads (architecture rule 3); threshold override; alerts list (out ranked above low); needs-purchase list + export.

### P1-7/server
- PRD: FR-NTF-01, FR-NTF-03, FR-NTF-04; BR-09.
- Side: server
- Allowed paths: `server/`, `docs/api/`
- Blocked by: P1-7/contract, P1-0/server-a, P1-4/d
- Size: S
- Acceptance checklist:
  - [ ] BR-09 transitions: 0 → out, 1..threshold → low, else in (tests); global default read from the P1-0 settings store, override wins (FR-NTF-03 test).
  - [ ] Alerts endpoint ranks out first (FR-NTF-02 data half); needs-purchase export (FR-NTF-04).
  - [ ] Alert and needs-purchase payloads that expose prices or value use the P1-0 visibility mechanism (staff-fixture test).

### P1-7/client
- PRD: FR-NTF-02 (UI half), FR-NTF-03 (override UI); AC-09 (UI half).
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P1-7/contract, P0-5/b
- Size: S
- Acceptance checklist:
  - [ ] Bell + count + dropdown; red/amber only for meaning; `/alerts` with filters and print/export action; threshold override cell, server-validated.

### P1-7/integration
- PRD: AC-09.
- Side: integration
- Allowed paths: `client/e2e/`
- Blocked by: P1-7/server, P1-7/client
- Size: S
- Acceptance checklist:
  - [ ] Playwright AC-09: stock → threshold shows "low stock" in bell; → 0 shows red "out of stock" first.

## P1-8 — Products search & filters
- PRD: `17-search-filters.md` §8.1; AC-14, AC-15; `31-data-model.md` integrity rule 6.
- Goal: normalised FTS search with highlighting < 300 ms; combined filters with URL chips.
- Blocked by: P1-2, P1-4 (last-movement filter), P1-7 (stock-status filter) — F6

### P1-8/contract
- PRD: `17-search-filters.md` §8.1.
- Side: contract
- Allowed paths: `docs/api/`
- Blocked by: P1-2/contract, P1-7/contract
- Size: S
- Acceptance checklist:
  - [ ] Spec: every §8.1 filter as a query param + sort; response includes highlight fragments.

### P1-8/server-a — Normalisation + FTS5
- PRD: AC-14 (server half); `31-data-model.md` rule 6; CLAUDE.md §7.
- Side: server
- Allowed paths: `server/`
- Blocked by: P1-8/contract, P1-2/server-a
- Size: S
- Acceptance checklist:
  - [ ] Persian normalisation utility (yeh/kaf, half-spaces, digits) unit-tested; normalised column + FTS5 index.
  - [ ] AC-14 search test incl. Arabic yeh/kaf variants; timing asserted with a generous CI ceiling.

### P1-8/server-b — Filters
- PRD: AC-15 (server half).
- Side: server
- Allowed paths: `server/`, `docs/api/`
- Blocked by: P1-8/server-a, P1-4/d, P1-7/server
- Size: S
- Acceptance checklist:
  - [ ] Combined filter test: category (incl. subcategories) + size + low stock + price range (AC-15); axis-attribute OR/AND semantics test.

### P1-8/client
- PRD: AC-14, AC-15 (UI halves).
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P1-8/contract, P0-5/b
- Size: M
- Acceptance checklist:
  - [ ] Filter panel + chips (remove one, clear all); filter/sort/page in the URL; highlighted matches.
  - [ ] Jalali date pickers, toman formatting via P0-5/b formatters; debounced search; all states.

### P1-8/integration
- PRD: AC-14, AC-15.
- Side: integration
- Allowed paths: `client/e2e/`
- Blocked by: P1-8/server-b, P1-8/client
- Size: S
- Acceptance checklist:
  - [ ] Playwright AC-14 (normalised query, highlighting) and AC-15 (four filters, chips, URL restore).

## P1-9 — Movements page & Excel export
- PRD: FR-STK-07; `17-search-filters.md` §8.2.
- Goal: full movements table with §8.2 filters and Excel export.
- Blocked by: P1-4

### P1-9/contract
- PRD: FR-STK-07.
- Side: contract
- Allowed paths: `docs/api/`
- Blocked by: P1-5/contract
- Size: S
- Acceptance checklist:
  - [ ] Spec: movements list with all §8.2 filters + xlsx export. Note: the invoice filter exists but has no data until P3-1 (G9).

### P1-9/server
- PRD: FR-STK-07 (server half).
- Side: server
- Allowed paths: `server/`, `docs/api/`
- Blocked by: P1-9/contract, P1-4/d, P1-3/server
- Size: S
- Acceptance checklist:
  - [ ] Filter combination tests (incl. reversed-hiding, supplier); valid xlsx with Persian headers; indexes exercised.

### P1-9/client
- PRD: FR-STK-07 (UI half).
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P1-9/contract, P0-5/b
- Size: S
- Acceptance checklist:
  - [ ] `/movements` TanStack Table (server-side paging/sort, column chooser, density); chips in URL; export button with states.

### P1-9/integration
- PRD: FR-STK-07.
- Side: integration
- Allowed paths: `client/e2e/`
- Blocked by: P1-9/server, P1-9/client
- Size: S
- Acceptance checklist:
  - [ ] Playwright: record movements, filter by type + user, export downloads and opens.

## P1-10 — Backup & restore
- PRD: FR-SYS-03, FR-SYS-04; AC-18; open question 12.
- Goal: automatic backup (daily + on close) to a chosen folder keeping N copies; manual backup/restore with safety copy.
- Blocked by: P1-0

### P1-10/contract
- PRD: FR-SYS-03, FR-SYS-04.
- Side: contract
- Allowed paths: `docs/api/`
- Blocked by: P1-0/contract
- Size: S
- Acceptance checklist:
  - [ ] Spec: backup settings (folder path, N), trigger, list, restore; long-running op + polling contract.

### P1-10/server-a — Backup + retention
- PRD: FR-SYS-03 (copy half).
- Side: server
- Allowed paths: `server/`
- Blocked by: P1-10/contract, P1-0/server-a
- Size: S
- Acceptance checklist:
  - [ ] SQLite `backup` API copy (WAL-consistent) + attachments; keeps last N (test).
  - [ ] Folder path validated: exists, writable; Persian errors (F7).

### P1-10/server-b — Scheduler + on-close trigger
- PRD: FR-SYS-03 (automation half).
- Side: server
- Allowed paths: `server/`
- Blocked by: P1-10/server-a, P1-0/server-c
- Size: S
- Acceptance checklist:
  - [ ] Daily schedule + on-app-close hook (mechanism ADR'd if non-obvious); events audit-logged (FR-AUT-06 hook).

### P1-10/server-c — Restore with safety backup
- PRD: FR-SYS-04.
- Side: server
- Allowed paths: `server/`, `docs/api/`
- Blocked by: P1-10/server-a, P1-0/server-b, P1-0/server-c
- Size: S
- Acceptance checklist:
  - [ ] Safety backup first, then restore (test); restore logged; manager-only (staff-fixture 403 test, G4).

### P1-10/client
- PRD: FR-SYS-03, FR-SYS-04 (UI half).
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P1-10/contract, P0-5/b
- Size: S
- Acceptance checklist:
  - [ ] Settings section (shell; final home P5-1): text field for folder path (not a browser picker — F7), keep-N, back-up-now/restore with progress + Persian confirms.

### P1-10/integration
- PRD: AC-18.
- Side: integration
- Allowed paths: `client/e2e/`
- Blocked by: P1-10/server-c, P1-10/client
- Size: S
- Acceptance checklist:
  - [ ] AC-18 path on the dev machine: backup → wipe → restore → same data (shop-machine repeat in P5-2).

## P1-11 — Recovery codes & password reset (no staff dependency)
- PRD: FR-AUT-03 (completion), FR-AUT-07, FR-AUT-08, FR-AUT-10, FR-AUT-11; AC-23.
- Goal: 8 one-time codes; code → new password; machine-only reset command; sessions revoked + logged; rate limiting. (FR-AUT-09 moved to P1-12 — F1.)
- Blocked by: P1-0

### P1-11/contract
- PRD: FR-AUT-07..FR-AUT-11.
- Side: contract
- Allowed paths: `docs/api/`
- Blocked by: P0-4/contract, P1-0/contract
- Size: S
- Acceptance checklist:
  - [ ] Spec: the first-run response returns the recovery codes once; reset-with-code; change-password; login/recovery lockout responses.

### P1-11/server-a — Recovery codes + reset with a code
- PRD: FR-AUT-07, FR-AUT-10; AC-23 (server half).
- Side: server
- Allowed paths: `server/`, `docs/api/`
- Blocked by: P1-11/contract, P0-4/server, P1-0/server-c
- Size: M
- Acceptance checklist:
  - [ ] 8 codes created at first run, stored hashed, returned ONCE by extending the P0-4 first-run response (FR-AUT-07 test).
  - [ ] Reset with a code sets a new password; the code is single-use and reuse is rejected (AC-23 test).
  - [ ] After a code reset or any password change all other sessions of the user are revoked and the event is audit-logged (FR-AUT-10 test).

### P1-11/server-b — Machine-only reset command
- PRD: FR-AUT-08.
- Side: server
- Allowed paths: `server/`
- Blocked by: P0-4/server, P1-0/server-c
- Size: S
- Acceptance checklist:
  - [ ] `reset-password` runs only on the machine itself (management command), not reachable over HTTP (test).
  - [ ] It revokes all sessions of the user and is audit-logged (FR-AUT-08 test).

### P1-11/server-c — Login and recovery lockout
- PRD: FR-AUT-11, FR-AUT-03 (completion).
- Side: server
- Allowed paths: `server/`, `docs/api/`
- Blocked by: P1-11/contract, P0-4/server
- Size: S
- Acceptance checklist:
  - [ ] Failed login and recovery attempts lock with an increasing delay; in-process cache only, no Redis (FR-AUT-11 test).
  - [ ] Lockout response shape per contract; a successful login resets the counter (test).

### P1-11/client
- PRD: FR-AUT-07, FR-AUT-11 (UI halves); AC-23 (UI half).
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P1-11/contract, P0-5/b
- Size: S
- Acceptance checklist:
  - [ ] First-run codes step with print/save + "shown once" warning; forgot-password code flow; forced-change screen; lockout messages in Persian.

### P1-11/integration
- PRD: AC-23; FR-AUT-11.
- Side: integration
- Allowed paths: `client/e2e/`
- Blocked by: P1-11/server-a, P1-11/server-c, P1-11/client
- Size: S
- Acceptance checklist:
  - [ ] Playwright AC-23: code → new password → old session dead → code rejected on reuse.
  - [ ] Playwright: repeated failed logins show the Persian lockout message.

## P1-12 — Users, permissions & audit viewer
- PRD: FR-AUT-05 (Should, pulled as Must per AC-24), FR-AUT-06 (viewer), FR-AUT-09; AC-24; matrix §7.8; open question 8.
- Goal: user management UI, audit-log list API + viewer, price-visibility toggle, phase-1 matrix sweep, FR-AUT-09 ownership (F1).
- Blocked by: P1-5, P1-0

### P1-12/contract
- PRD: FR-AUT-05, FR-AUT-06, FR-AUT-09.
- Side: contract
- Allowed paths: `docs/api/`
- Blocked by: P1-0/contract, P1-5/contract
- Size: S
- Acceptance checklist:
  - [ ] Spec: user list, create staff, deactivate; admin reset-password (temporary password, forced change).
  - [ ] Spec: audit-log list (manager-only; filters user, action, date range, entity); price-visibility setting.

### P1-12/server-a — User management + FR-AUT-09
- PRD: FR-AUT-05, FR-AUT-09, FR-AUT-10.
- Side: server
- Allowed paths: `server/`, `docs/api/`
- Blocked by: P1-12/contract, P1-0/server-b, P1-0/server-c
- Size: S
- Acceptance checklist:
  - [ ] Staff creation and deactivation (manager-only, staff-fixture 403 test).
  - [ ] FR-AUT-09: temporary password, forced change at next login, sessions revoked + logged (tests).

### P1-12/server-b — Audit-log list endpoint
- PRD: FR-AUT-06 (viewer API).
- Side: server
- Allowed paths: `server/`, `docs/api/`
- Blocked by: P1-12/contract, P1-0/server-c
- Size: S
- Acceptance checklist:
  - [ ] List with filters (user, action, date range, entity) and pagination (test); never returns secrets or password hashes.
  - [ ] Manager-only: staff-fixture 403 test.

### P1-12/server-c — Price-visibility toggle + phase-1 matrix sweep
- PRD: AC-24; matrix §7.8; open question 8.
- Side: server
- Allowed paths: `server/`
- Blocked by: P1-12/server-a, P1-3/server, P1-5/server, P1-6/server
- Size: S
- Acceptance checklist:
  - [ ] The configurable toggle drives the P1-0 visibility mechanism (default hidden for staff); the phase-1 endpoints that expose purchase price, value or profit omit them for staff (test per endpoint).
  - [ ] Sweep: one staff-fixture 403 test per matrix row whose endpoint exists in phase 1 (AC-24: direct API archive → 403). Later features carry their own tests; P5-3/e re-runs the full sweep.

### P1-12/client
- PRD: FR-AUT-05, FR-AUT-06 (UI halves).
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P1-12/contract, P0-5/b
- Size: S
- Acceptance checklist:
  - [ ] Settings → users tab (add staff, reset password, deactivate) + audit-log viewer with filters; 403 page; the UI hides forbidden actions.

### P1-12/integration
- PRD: AC-24.
- Side: integration
- Allowed paths: `client/e2e/`
- Blocked by: P1-12/server-c, P1-12/client
- Size: S
- Acceptance checklist:
  - [ ] Playwright AC-24: staff — hidden action and direct API call → 403 from the server.

---

## Phase 1 done when
- AC-02..AC-09, AC-13..AC-15, AC-18, AC-23, AC-24, AC-25 pass on the real server; guard tests BR-01..BR-06 green in CI; stock exists only through `StockService`; manager works a full day keyboard-only.
