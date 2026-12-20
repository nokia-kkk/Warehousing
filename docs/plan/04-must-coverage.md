# Plan 04 — Must-ID coverage table (DRAFT)

> Every **Must** FR/BR/AC ID mapped to the issue(s) that deliver it.
> FR-SYS-08 is Should in the PRD (F12) — it is NOT in this table; it is scheduled in P5-3/a.
> ACs appear at the integration issue that verifies them, plus implementing halves.

## Must FRs (57)
| ID | Requirement (short) | Issue(s) |
|---|---|---|
| FR-CAT-01 | Category tree CRUD + archive | P1-1 (server-a, client) |
| FR-ATT-01 | Custom attributes (types, axis flag) | P1-1 (server-a, client) |
| FR-ATT-02 | Ordered list values with swatch | P1-1 (server-a, client) |
| FR-ATT-03 | Attachment + inheritance | P1-1 (server-a) + P1-2/client-d (spec inputs) |
| FR-ATT-04 | Ready-made templates on first run | P1-1/server-b |
| FR-PRD-01 | Product create | P1-2/server-a + P1-2/client-d (G5) |
| FR-PRD-02 | Variant matrix + grid | P1-2/server-b + P1-2/client-b |
| FR-PRD-03 | Default variant, no axis attribute | P1-2/server-b |
| FR-PRD-04 | Add/deactivate variant, history kept | P1-2/server-b + P1-2/client-e (G5) |
| FR-PRD-05 | Internal code auto/unique; original code | P1-2/server-a |
| FR-PRD-06 | Image upload, resize, thumbnail, placeholder | P1-2/server-c + P1-2/client-c |
| FR-STK-01 | Quick entry (keyboard) | P1-5 (server, client) |
| FR-STK-02 | Quick exit (no price) | P1-5 (supplier: P1-3 picker) |
| FR-STK-03 | Batch grid, paste, preview, atomic | P2-1 |
| FR-STK-04 | Adjustment, mandatory reason | P1-5 |
| FR-STK-05 | Reverse movement (manager) | P1-6 |
| FR-STK-06 | Per-variant movement history | P1-6 |
| FR-STK-07 | Movements page, filters, export | P1-9 |
| FR-STK-08 | Duplicate-submit prevention | P1-4/e (server) + P1-5/client |
| FR-NTF-01 | Stock status computation (BR-09) | P1-7/server |
| FR-NTF-02 | Bell + dashboard card, priority | P1-7 (server + client) |
| FR-NTF-03 | Global threshold + override | P1-0/server-a (store) + P1-7 (read + override) |
| FR-NTF-04 | Needs-purchase page + printable export | P1-7 |
| FR-INV-01 | Create invoice, draft | P3-1 |
| FR-INV-02 | Confirm atomically, problem lines | P3-1 |
| FR-INV-03 | Sequential number | P3-1 (format from P1-0 store; open question 5) |
| FR-INV-04 | A4 print template | P3-2 |
| FR-INV-05 | PDF export, same template | P3-2 (method: P0-6 ADR) |
| FR-INV-07 | Cancel with reason | P3-3 |
| FR-INV-08 | History, filters, re-print | P3-3 |
| FR-RPT-01 | Summary cards | P4-1 |
| FR-RPT-02 | Donut, quantity/value switch | P4-1 |
| FR-RPT-03 | Line chart, ranges, Tehran bucketing | P4-1 |
| FR-RPT-05 | Printable reports + exports | P4-2 |
| FR-RPT-06 | One-page management summary | P4-3 |
| FR-IMP-01 | Excel/CSV import + template | P2-2 |
| FR-IMP-02 | Word extraction | P2-3 (blocked: real file) |
| FR-IMP-03 | Preview dry run | P2-2 |
| FR-IMP-04 | Mapping + auto-create with confirmation | P2-2 |
| FR-IMP-05 | Opening-stock movements + whole reversal | P2-2 |
| FR-AUT-01 | First-run manager account | P0-4 |
| FR-AUT-02 | Login, session cookie, remember me | P0-4 |
| FR-AUT-03 | Hashed passwords, rules, change, lockout | P0-4 (baseline) + P1-11/server-a (change) + P1-11/server-c (lockout) |
| FR-AUT-06 | User on movements; activity log | P1-0/server-c (helper) + P1-12/server-b (list API) + P1-12/client (viewer) |
| FR-AUT-07 | 8 recovery codes, hashed, once | P1-11/server-a + P1-11/client |
| FR-AUT-08 | Machine-only reset-password command | P1-11/server-b |
| FR-AUT-09 | Manager resets staff password (temp, forced change) | P1-12/server-a (moved from P1-11 — F1) |
| FR-AUT-10 | Sessions revoked + logged after resets | P1-11/server-a + P1-12/server-a |
| FR-AUT-11 | Rate-limited lockout | P1-11/server-c + P1-11/client |
| FR-SYS-01 | Shop settings | P1-0/server-a (store) + P5-1 (page/logo upload) |
| FR-SYS-02 | Default threshold, digit style, theme | P1-0/server-a (defaults) + P5-1 (page) + P0-5/b (theme layer) |
| FR-SYS-03 | Automatic backup, folder, keep N | P1-10 |
| FR-SYS-04 | Back up now / restore with safety | P1-10 |
| FR-SYS-06 | One-script start, auto-open browser | P0-2 (v0) → P5-2/a (final) |
| FR-SUP-01 | Supplier CRUD + archive | P1-3 |
| FR-SUP-02 | Supplier on purchase/return (mandatory on return) | P1-3 (picker) + P1-5 (contract + server) |
| FR-SUP-05 | Archive-only delete with history | P1-3/server |

## Must BRs (12)
| ID | Rule (short) | Issue(s) |
|---|---|---|
| BR-01 | Stock changes only by movement | P1-4/a (guard test) + P1-4/d |
| BR-02 | Movement fields, no future occurred-on | P1-4/a + P1-4/b + P1-5 (occurred_on in payload and form) |
| BR-03 | Movements immutable | P1-4/a + P1-4/c (trigger) + P1-6 (behaviour) |
| BR-04 | Never negative; clear rejection | P1-4/a + P1-4/d + P1-5 (UX) |
| BR-05 | Delivery only via invoice, atomic | P1-4/a (seam) + P3-1 (realisation) |
| BR-06 | Confirmed invoice immutable; cancel reverses | P1-4/a (seam) + P3-3 |
| BR-07 | Internal code unique/immutable | P1-2/server-a |
| BR-08 | Prices, default copied, snapshots | P1-2/server-b (copy) + P1-4/d (fields) + P1-5/server (entry price snapshot) + P3-1 (invoice snapshot) |
| BR-09 | Threshold statuses | P1-7/server |
| BR-10 | With history: archive, never delete | P1-1/server-a, P1-2/server-a, P1-3/server |
| BR-11 | Stock value, potential profit | P4-1 + P4-3 |
| BR-12 | Opening stock separate in monthly report | P4-2 |

## Must ACs (25)
| ID | Scenario (short) | Verified in |
|---|---|---|
| AC-01 | First run, login, remember me | P0-4/integration |
| AC-02 | 21 variants, codes, price copied | P1-2/server-b + P1-2/integration |
| AC-03 | Colour-only, no size column | P1-2/server-b + P1-2/integration |
| AC-04 | New category + attribute, no code change | P1-1/server-b + P1-1/integration |
| AC-05 | Entry 10 → stock 10 | P1-5/server + integration |
| AC-06 | Direct sale 3 → stock 7 | P1-5/server + integration |
| AC-07 | Exit 8 from 7 rejected | P1-4/a + P1-5/server + integration |
| AC-08 | Double click → one movement | P1-4/e + P1-5/client + integration |
| AC-09 | Low/out-of-stock alerts, priority | P1-7/server + integration |
| AC-10 | 50-row paste, 2 bad, atomic | P2-1/integration |
| AC-11 | 5-line invoice + slip + PDF | P3-1/integration + P3-2/integration |
| AC-12 | Cancel → reversals, restored | P3-3/integration |
| AC-13 | Reverse, both in history | P1-6/server + integration |
| AC-14 | Normalised search < 300 ms, highlight | P1-8/server-a + integration |
| AC-15 | Combined filters with chips | P1-8/server-b + integration |
| AC-16 | Dashboard totals = sum of movements | P4-1/server + integration |
| AC-17 | One-page summary | P4-3/integration |
| AC-18 | Backup + restore | P1-10/integration (repeat P5-2/b) |
| AC-19 | Offline, zero external requests | P5-2/b (final; enforced from P0-2/integration offline guard) |
| AC-20 | Power cut during batch → all or none | P2-1/server + integration |
| AC-21 | Word sample: preview, commit, reversal | P2-2/integration + P2-3/integration |
| AC-22 | Theme switch: no flash, persists | P0-5/b (+ re-verified P0-5/c — G7) |
| AC-23 | Recovery code reset, single-use, revoke | P1-11/server-a + integration |
| AC-24 | Staff API archive → 403 | P1-12/server-c (sweep) + P1-12/integration |
| AC-25 | Return to supplier: mandatory, filterable | P1-5/server + P1-5/integration (rejection — F2) + P1-9 (supplier filter) |

## Coverage notes
- All 57 Must FRs, 12 BRs, 25 ACs map to ≥1 issue. FR-SYS-08 (Should) deliberately absent (F12).
- AC-19 final check in P5-2/b; standing enforcement from P0-2/integration (CI offline guard).
- AC-21 spans P2-2 (pipeline) and P2-3 (Word path), checked once the real file structure is known.
- FR-AUT-03 split: baseline P0-4, completion P1-11. FR-AUT-09 owned by P1-12 (F1).
- BR-05/BR-06 guard tests written at P1-4/a seams (merged as xfail markers so CI stays green), enabled at P3-1 and P3-3; the other guard markers are removed by P1-4/b, c, d.
- AC-25 rejection half moved to P1-5 (F2); supplier filter part in P1-9.
