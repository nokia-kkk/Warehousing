# Plan 00 — Overview (DRAFT)

> Draft planning files in `docs/plan/` — not yet GitHub issues, no code.
> Source of truth: `docs/prd/` v1.1. Milestone = phase (`50-plan-and-risks.md` §14).
> Parent issue = one full feature (31 total). Sub-issues follow root `CLAUDE.md` §10:
> `[contract] -> [server] + [client] -> [integration]`.

## 1. Rules used to build this plan
- One GitHub milestone per phase 0..5; every phase ends with something runnable.
- v1 scope = **Must** requirements only (risk table: "only Must in v1"). Should/Could items are
  collected in §6 (backlog) — nothing is silently dropped or silently included (Q2 answered).
- Sub-issues are sized S or M (max half a day each). Integration sub-issues run the matching
  Playwright path from `40-acceptance.md` against the real server.
- **Global sizing rule:** a sub-issue with more than 5 checklist items, or one that mixes
  concerns, must be split. Each sub-issue touches ONE side (server | client | contract |
  integration | infra | docs | design | spike) and is S or M. `single`-shaped work is allowed
  only for spikes, owner-only design work, and docs.
- **Permissions (G4):** every write endpoint declares its permission class per the matrix in
  `docs/prd/15-auth-and-system.md`; its server sub-issue includes a staff-fixture 403 test for
  each manager-only action it exposes. P1-12 sweeps the matrix rows whose endpoints exist in phase 1; every
  later server sub-issue carries its own staff-fixture test; P5-3/e re-runs the full sweep before release.
- **Price visibility (H8):** every payload that contains purchase price, stock value or profit goes
  through ONE shared mechanism created in P1-0/server-b (hidden for staff by default); P1-12/server-c
  only wires the configurable toggle and the phase-1 test sweep.
- **ADRs:** any sub-issue may add its own ADR file under `docs/adr/` in addition to its Allowed paths.
- **Self-contained sub-issues (G1):** every sub-issue carries PRD ids, Side, Allowed paths,
  Blocked by, Size, and a checklist of at most 5 items (template in §3).
- Parallel work: one server session + one client session may run at the same time; both start
  only after their parent's `[contract]` sub-issue is merged. Neither touches the other's folder.
- Requirement IDs (FR/BR/AC) appear in the issue, the commit message and the test names.
- Nothing here is invented; items the PRD leaves undecided are in §7/§8.

## 2. Numbering and labels
- Parent issue: `P<phase>-<n>` (e.g. `P1-12`). Issue title: `[P1-12] Users, permissions & audit viewer`.
- Sub-issues: `P<phase>-<n>/<side>` (e.g. `P1-5/server`, `P1-4/a`), suffixed `-a`, `-b`... when a
  side is split. Labels: `contract`, `server`, `client`, `integration`, `infra`, `docs`,
  `design`, `spike`, plus the phase (`phase-0`...).
- **E2E test folder (G1):** all integration tests live in `client/e2e/` (Playwright), decided
  once in P0-1/b and recorded in ADR-0001.

## 3. Sub-issue template (used in files 01 and 02)
```
### P<phase>-<n>/<side> — <title>
- PRD: <exact FR/BR/AC ids this sub-issue satisfies + doc refs>
- Side: server | client | contract | integration | infra | docs | design | spike
- Allowed paths: <files/folders, ONE side only; folders from CLAUDE.md §9 layout>
- Blocked by: <explicit sub-issue ids; a contract names the contract/server sub-issue it depends on,
  never its own parent; server/client are blocked by their contract (plus the server sub-issues they
  call); integration by both server and client>
- Size: S | M
- Acceptance checklist:
  - [ ] item (max 5; test names reference the PRD ID)
```

## 4. Feature index (31 parent issues)

### Phase 0 — Skeleton (6)
| ID | Feature | PRD refs | Blocked by | Shape |
|---|---|---|---|---|
| P0-1 | Repo & CI scaffold (rigs a-d) | `30-architecture` | — | infra+docs |
| P0-2 | App skeleton: Django + Vite, one process, start script v0 | FR-SYS-06 (v0) | P0-1 | server+client+integration |
| P0-3 | Contract pipeline & walking skeleton (public endpoint) | `30-architecture`; CLAUDE §10 | P0-2 | contract+server+client+integration |
| P0-4 | First-run setup & login (session cookie, remember me) | FR-AUT-01, FR-AUT-02; AC-01 | P0-3 | contract+server+client+integration |
| P0-5 | Design foundations (a owner design, b provisional tokens, c final tokens) | `20-ux-ui` §9.1–9.7; AC-22 | a: —; b: P0-2; c: P0-5/a+P0-5/b | design+client |
| P0-6 | Persian print/PDF spike on the shop computer | `50-plan-and-risks` §15; AC-11 (print) | P0-2 | spike |

### Phase 1 — Core (13)
| ID | Feature | PRD refs | Blocked by | Shape |
|---|---|---|---|---|
| P1-0 | Platform basics: settings store, permission framework, audit log | FR-SYS-01 (store), FR-SYS-02 (defaults), FR-AUT-06 (log) | P0-4 | contract+server+integration |
| P1-1 | Categories & attributes | FR-CAT-01, FR-ATT-01..04; AC-04 | P0-4 (server: P1-0) | full |
| P1-2 | Products & variants (matrix isolated) | FR-PRD-01..06; BR-07; AC-02, AC-03 | P1-1 | full |
| P1-3 | Suppliers (CRUD, archive, picker) | FR-SUP-01, FR-SUP-05; AC-25 (part) | P1-0 | full |
| P1-4 | StockService & movement core (5 server steps, guard tests first as xfail markers) | BR-01..BR-04; FR-STK-08 | P1-2, P1-3 | server only |
| P1-5 | Quick entry, exit & adjustment | FR-STK-01, 02, 04, 08; AC-05..AC-08; AC-25 | P1-3, P1-4 | full |
| P1-6 | Reversal & per-variant movement history | FR-STK-05, FR-STK-06; AC-13 | P1-5 | full |
| P1-7 | Alerts & needs-purchase | FR-NTF-01..04; BR-09; AC-09 | P1-0, P1-4 | full |
| P1-8 | Products search & filters (FTS + normalisation here) | `17-search-filters` §8.1; AC-14, AC-15 | P1-2, P1-4, P1-7 | full |
| P1-9 | Movements page & Excel export | FR-STK-07; `17-search-filters` §8.2 | P1-4 | full |
| P1-10 | Backup & restore | FR-SYS-03, FR-SYS-04; AC-18 | P1-0 | full |
| P1-11 | Recovery codes & password reset (no staff dependency) | FR-AUT-03, 07, 08, 10, 11; AC-23 | P1-0 | full |
| P1-12 | Users, permissions & audit viewer (phase-1 matrix sweep, price-visibility toggle, FR-AUT-09) | FR-AUT-05, FR-AUT-06, FR-AUT-09; AC-24 | P1-5, P1-0 | full |

FR-AUT-05 (staff user from UI) is **Should** in the PRD but AC-24 (Must) requires a staff user
and server-enforced permissions, so the permission framework lands in P1-0 and the UI/sweep in
P1-12 as Must. If you disagree, AC-24 has no home.

### Phase 2 — Import and batch (3)
| ID | Feature | PRD refs | Blocked by |
|---|---|---|---|
| P2-1 | Batch entry & exit grid | FR-STK-03; AC-10, AC-20 | P1-5 |
| P2-2 | Excel/CSV import with preview & mapping | FR-IMP-01, 03, 04, 05; AC-21 | P1-4 |
| P2-3 | Word file extraction | FR-IMP-02 | P2-2 + the real Word file (§8) |

### Phase 3 — Invoice and print (3)
| ID | Feature | PRD refs | Blocked by |
|---|---|---|---|
| P3-1 | Invoice create & confirm | FR-INV-01..03; BR-05; AC-11 | P1-5, P1-0 |
| P3-2 | A4 print template & PDF | FR-INV-04, FR-INV-05; AC-11 | P3-1, P0-6, P1-0 |
| P3-3 | Invoice cancel & history | FR-INV-07, FR-INV-08; BR-06; AC-12 | P3-1 |

### Phase 4 — Dashboard and reports (3)
| ID | Feature | PRD refs | Blocked by |
|---|---|---|---|
| P4-1 | Dashboard (cards, donut, line) | FR-RPT-01..03; BR-11; AC-16 | P1-7 |
| P4-2 | Printable reports | FR-RPT-05; BR-12 | P1-9, P3-2, P0-6 |
| P4-3 | Management summary | FR-RPT-06; AC-17 | P4-1 |

### Phase 5 — Polish and release (3)
| ID | Feature | PRD refs | Blocked by |
|---|---|---|---|
| P5-1 | Settings PAGE only (shop fields, logo upload, threshold, appearance, digit style) | FR-SYS-01, FR-SYS-02 (UI) | P0-5/b, P1-0 |
| P5-2 | Packaging, zip release, offline + clean-machine verification | FR-SYS-06 (final); AC-19 | P5-1 |
| P5-3 | Seed data, README, licence, user guide, perf-budget check, release review + full matrix sweep | FR-SYS-08 (Should); Quality Bar | P5-2 |

## 5. Sequencing notes
- P1-1, P1-3, P1-10, P1-11 start after P0-4 (+ P1-0 for their server halves) and can run in
  parallel with P1-2 (one server + one client session at a time).
- P1-4 is the backbone; P1-5, P1-6, P1-7, P1-8, P1-9 depend on it. P1-4 also needs P1-3
  (movement model has a nullable supplier FK).
- Design no longer blocks all client work: P0-5/b delivers a provisional token set blocked only
  by P0-2; every client sub-issue phase 1+ is blocked by P0-5/b; only P1-2/client-b (variant
  matrix, high-risk) also waits for P0-5/c (final tokens).
- High-risk items isolated early: variant matrix (P1-2/client-b), Persian PDF (P0-6 spike).
- Phase 2 ends with the 2-weeks-of-parallel-use milestone (`50-plan-and-risks.md` §14).

## 6. Backlog — Should/Could items NOT scheduled in v1 (Q2 answered: all deferred)
| Items | Where they would belong later |
|---|---|
| FR-ATT-05 (quick-create attribute), FR-ATT-06, FR-CAT-02 | catalog polish |
| FR-PRD-07 (copy product), FR-PRD-08 (bulk edit), FR-PRD-09 (tags) | catalog polish |
| FR-STK-09 (batch group id), FR-STK-10 (10-second undo) | stock UX (FR-IMP-05 whole-import reversal is Must and independent, via `import_batch`) |
| FR-NTF-05 (seen/ack) | alerts polish |
| FR-NTF-06 (target stock) — adds the suggested quantity later; until then P4-3 "purchase suggestions" = out-of-stock + low-stock list (FR-NTF-04 data) without quantities (F9) | alerts polish |
| FR-INV-06 (hide prices), FR-INV-09 | invoice polish |
| FR-RPT-04 (top lists), FR-RPT-07 (month-over-month) | reports polish |
| FR-IMP-06 (import report) | import polish |
| FR-AUT-04 (terminate all sessions — partially delivered by FR-AUT-10 revocation), FR-AUT-12 (OTP) | auth polish |
| FR-SUP-03 (quick-create supplier), FR-SUP-04 (per-supplier report) | suppliers polish |
| FR-SYS-05 (health check), FR-SYS-07 (LAN access) | system polish |
| Saved filters (`17-search-filters.md` intro; no FR ID — Q3 answered: backlog) | search polish |

## 7. Planning questions — answered
- **Q1 (guard tests):** written tests-first as the FIRST sub-issue of P1-4 (P1-4/a); the CI job
  that runs them exists from P0-1/c; they are merged as `xfail(strict=True)` markers so CI stays
  green, and P1-4/b, c and d remove each marker as its rule becomes true.
- **Q2 (backlog):** all Should/Could items deferred to the post-v1 backlog (§6).
- **Q3 (saved filters):** stays in the backlog (no FR ID in the PRD).
- **Q4 (Word file):** still open — see §8.

PRD open questions 1..12 (`60-open-questions.md`) are carried into the issue of the feature
that needs them; they block the *contract* sub-issue of: P2-3 (Q1), P0-6, P3-2 (Q2, Q3, Q4),
P3-1 (Q5), P1-7 (Q6), P1-5 (Q7), P1-12 (Q8), P5-3 (Q9, Q10), P0-5/a (Q11), P1-10 (Q12).

## 8. Owner inputs needed (F10)
- **The Word file** (fake or redacted data is fine) must be provided **before Phase 1 ends** —
  P2-3 stays blocked by it. Fallback if it never arrives: the owner converts to Excel by hand
  and enters through P2-2.
- The 2-week parallel use in the shop starts after Phase 2 and needs real data in the system by
  either P2-3 (Word) or the P2-2 fallback above.
- Accent colour and visual references (open question 11): needed by P0-5/a, before P0-5/c applies
  final tokens.
- **P0-5/a (the owner designs the 4 key screens) must be delivered before P1-2/client-b and P0-5/c
  start.** The rest of the client work is not blocked by it (provisional tokens in P0-5/b).
