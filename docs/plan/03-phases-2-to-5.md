# Plan 03 — Phases 2–5: title lists (DRAFT)

> Full sub-issues are written for phases 0–1 only (`01-phase-0.md`, `02-phase-1.md`).
> These phases get title lists now; each phase's sub-issues are expanded in the same pattern
> when the phase starts. Columns Side and Allowed paths added per G1.
> E2E/integration allowed paths below abbreviate `client/e2e/` as `e2e/`.

---

## Phase 2 — Import and batch (3 features) — after this, 2 weeks of parallel use in the shop

| ID | Title | PRD / AC | Side | Allowed paths | Blocked by | Notes |
|---|---|---|---|---|---|---|
| P2-1/contract | Batch grid — spec | FR-STK-03; AC-10, AC-20 | contract | docs/api/ | P1-5 | 200-row save < 3 s (NFR) |
| P2-1/server | Batch save endpoint (atomic, per-row errors) | FR-STK-03; AC-10, AC-20 | server | server/, docs/api/ | P2-1/contract | One transaction (AC-20) |
| P2-1/client | Excel-like grid with paste and row errors | FR-STK-03; AC-10 | client | client/src/ | P2-1/contract, P0-5/b | Virtualised TanStack Table |
| P2-1/integration | AC-10/AC-20 path | AC-10, AC-20 | integration | e2e/ | P2-1/server, P2-1/client | 50 rows, 2 bad, all-or-nothing |
| P2-2/contract | Excel/CSV import — spec | FR-IMP-01, 03, 04, 05; AC-21 | contract | docs/api/ | P1-4 | Normalisation mandatory |
| P2-2/server | Import engine: dry run, mapping, auto-create, opening-stock movements, whole-import reversal | FR-IMP-01, 03, 04, 05; AC-21 | server | server/, docs/api/ | P2-2/contract | `import_batch` table; staff-fixture 403 test: import is manager-only (G4) |
| P2-2/client | `/import` wizard: file → mapping → preview → commit | FR-IMP-01, 03, 04 | client | client/src/ | P2-2/contract, P0-5/b | Manager-only (matrix, G4) |
| P2-2/integration | AC-21 path with sample file | AC-21 | integration | e2e/ | P2-2/server, P2-2/client | Preview → commit → reversal |
| P2-3/contract | Word extraction — spec | FR-IMP-02 | contract | docs/api/ | P2-2 + the real Word file (§8 of 00-overview) | Cannot be written before the sample |
| P2-3/server | Word → intermediate table extractor | FR-IMP-02 | server | server/, docs/api/ | P2-3/contract | python-docx |
| P2-3/client | Word import review screen | FR-IMP-02 | client | client/src/ | P2-3/contract, P0-5/b | Feeds P2-2 pipeline |
| P2-3/integration | Import the real (fake-data) Word file | FR-IMP-02 | integration | e2e/ | P2-3/server, P2-3/client | Dry run on actual structure |

## Phase 3 — Invoice and print (3 features)

| ID | Title | PRD / AC | Side | Allowed paths | Blocked by | Notes |
|---|---|---|---|---|---|---|
| P3-1/contract | Invoice create & confirm — spec | FR-INV-01..03; BR-05; AC-11 | contract | docs/api/ | P1-5, P1-0 | Number format from P1-0 store (open question 5) |
| P3-1/server | Invoice model + confirm: atomic exit, insufficient-stock lines, sequential number; add `invoice_id` FK migration (G2a) | FR-INV-01..03; BR-05; BR-08 | server | server/, docs/api/ | P3-1/contract | Guard BR-05/BR-08 enabled here (P1-4/a seams); prices/value/profit use the P1-0 visibility mechanism (H8) |
| P3-1/client | `/invoices/new`: variant picker, quantities, draft → confirm | FR-INV-01, 02 | client | client/src/ | P3-1/contract, P0-5/b | Per-line insufficient-stock errors |
| P3-1/integration | AC-11 movements half + invoice filter exercise | AC-11; FR-STK-07 | integration | e2e/ | P3-1/server, P3-1/client | Also exercises the P1-9 invoice filter (G9) |
| P3-2/contract | Print & PDF — spec (print data endpoint) | FR-INV-04, 05; AC-11 | contract | docs/api/ | P3-1, P0-6, P1-0 | Prices option per open question 4 |
| P3-2/server | Print view + PDF with snapshots | FR-INV-04, 05; BR-08 | server | server/, docs/api/ | P3-2/contract | Snapshots: old printouts never change; prices/value/profit use the P1-0 visibility mechanism (H8) |
| P3-2/client | Print preview, A4 CSS, signature boxes | FR-INV-04 | client | client/src/ | P3-2/contract, P0-5/b | Real A4 print test (Quality Bar) |
| P3-2/integration | AC-11 print half: slip + identical PDF | AC-11 | integration | e2e/ | P3-2/server, P3-2/client | On real paper |
| P3-3/contract | Cancel & history — spec | FR-INV-07, 08; BR-06; AC-12 | contract | docs/api/ | P3-1 | Cancel manager-only (matrix, G4) |
| P3-3/server | Cancel with reason → reversals; history + filters + re-print | FR-INV-07, 08; BR-06 | server | server/, docs/api/ | P3-3/contract | Guard BR-06 enabled here; staff-fixture 403 test |
| P3-3/client | `/invoices` list, filters, cancel dialog, re-print | FR-INV-07, 08 | client | client/src/ | P3-3/contract, P0-5/b | |
| P3-3/integration | AC-12 path | AC-12 | integration | e2e/ | P3-3/server, P3-3/client | Reversals, stock restored, cancelled |

## Phase 4 — Dashboard and reports (3 features)

| ID | Title | PRD / AC | Side | Allowed paths | Blocked by | Notes |
|---|---|---|---|---|---|---|
| P4-1/contract | Dashboard — spec (cards, donut, line, Tehran bucketing) | FR-RPT-01..03; BR-11; AC-16 | contract | docs/api/ | P1-7 | Server aggregates |
| P4-1/server | Report endpoints | FR-RPT-01..03; BR-11 | server | server/, docs/api/ | P4-1/contract | Jalali, Tehran bucketing; totals = sum of movements; prices/value/profit use the P1-0 visibility mechanism (H8) |
| P4-1/client | `/` dashboard (Recharts, muted, direct labels) | FR-RPT-01..03 | client | client/src/ | P4-1/contract, P0-5/b | < 1 s (NFR) |
| P4-1/integration | AC-16 path | AC-16 | integration | e2e/ | P4-1/server, P4-1/client | Totals equal sum of movements |
| P4-2/contract | Printable reports — spec (4 reports + exports) | FR-RPT-05; BR-12 | contract | docs/api/ | P1-9 | Opening stock separate (BR-12) |
| P4-2/server | Report data + Excel/PDF export | FR-RPT-05 | server | server/, docs/api/ | P4-2/contract, P0-6 (PDF ADR) | Reuses P1-7, P1-9 aggregation; prices/value/profit use the P1-0 visibility mechanism (H8) |
| P4-2/client | `/reports` print layouts + exports | FR-RPT-05 | client | client/src/ | P4-2/contract, P0-5/b, P3-2 (shared A4 CSS — F6) | |
| P4-2/integration | 4 reports on A4, values correct | FR-RPT-05 | integration | e2e/ | P4-2/server, P4-2/client | Quality Bar print item |
| P4-3/contract | Management summary — spec | FR-RPT-06; AC-17 | contract | docs/api/ | P4-1 | |
| P4-3/server | Summary endpoint | FR-RPT-06; BR-11 | server | server/, docs/api/ | P4-3/contract | "Purchase suggestions" = FR-NTF-04 out/low list without quantities until FR-NTF-06 (F9); prices/value/profit use the P1-0 visibility mechanism (H8) |
| P4-3/client | One-click A4 summary + PDF | FR-RPT-06 | client | client/src/ | P4-3/contract, P0-5/b | 1-click metric |
| P4-3/integration | AC-17 path | AC-17 | integration | e2e/ | P4-3/server, P4-3/client | One A4 page, all sections |

## Phase 5 — Polish and release (3 features)

| ID | Title | PRD / AC | Side | Allowed paths | Blocked by | Notes |
|---|---|---|---|---|---|---|
| P5-1/contract | Settings page — spec (if any API gap vs P1-0) | FR-SYS-01, 02 (UI) | contract | docs/api/ | P1-0/server-a, P0-5/b | Shop fields, logo upload (open questions 3, 5) |
| P5-1/server | Logo upload + any settings gaps | FR-SYS-01 | server | server/, docs/api/ | P5-1/contract | Type/size validation; audit-logged; staff-fixture 403 test: settings write is manager-only |
| P5-1/client | `/settings` page: shop fields, logo upload, threshold, appearance, digit style | FR-SYS-01, 02 (UI) | client | client/src/ | P5-1/contract, P0-5/b | Built on P1-0 endpoints (F1) |
| P5-1/integration | Settings page path | FR-SYS-01, 02 | integration | e2e/ | P5-1/server, P5-1/client | Digit toggle affects all screens |
| P5-2/a | Packaging + final start script (zip, portable Python + built frontend) | FR-SYS-06 (final) | infra | `server/`, `scripts/`, `.github/` | P5-1 | Risk-table mitigation |
| P5-2/b | Clean-machine offline check + restore test | AC-19; AC-18 repeat | integration | e2e/ | P5-2/a | NEEDS THE OWNER (shop machine) |
| P5-3/a | Seed data command (public demo) | FR-SYS-08 (**Should** — F12) | server | server/ | P5-2/a | Fake data only |
| P5-3/b | README + licence (open question 9) | Quality Bar delivery | docs | docs/, README.md | P5-2/a | |
| P5-3/c | User guide (Persian, printed + in-app) | Quality Bar delivery | docs | docs/ | P5-3/b | Separate deliverable (F11) |
| P5-3/d | Performance-budget check in CI: list 200 ms, search 300 ms, dashboard 1 s, 200-row batch 3 s | `02-quality-and-nfr.md` NFR table | infra | .github/ | P5-2/a | F11 |
| P5-3/e | Release review: Quality Bar walkthrough + FULL permission-matrix sweep re-run (every matrix row, all endpoints) | `02-quality-and-nfr.md` Quality Bar; AC-24 (re-run) | integration | e2e/ | P5-3/d, P5-2/b | One staff-fixture 403 test per matrix row; walk the Quality Bar checklist |

## Phase gates (from `50-plan-and-risks.md` §14)
- **End of phase 2:** 2 weeks of parallel use in the shop begin (real data needed — see §8 of `00-overview.md`).
- **End of phase 3:** printed slips and PDFs reach the shop manager.
- **End of phase 4:** management summary in one click.
- **End of phase 5:** install from a single zip on a clean machine; restore tested; Quality Bar walked; perf budgets measured in CI.

## Deferred backlog
All Should/Could items stay out of these phases — listed once in `00-overview.md` §6 (Q2 answered).
