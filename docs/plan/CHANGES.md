# CHANGES — revision log

> F1–F14 and G1–G9 were applied in earlier revisions. (An earlier note here claiming F1–F14 were
> "not applied" was inaccurate: they were present and were re-verified.) H1–H14 below are the
> latest corrections, applied and then checked by script (see README "Verified by script").

| Fix | Files | What changed |
|---|---|---|
| F1 | 00-overview.md, 02-phase-1.md, 03-phases-2-to-5.md, 04-must-coverage.md | New parent P1-0 (contract, server-a settings store, server-b permission framework, server-c audit log, integration). P1-1, P1-6, P1-7, P1-10, P1-11, P3-1, P3-2 blocked by P1-0. P5-1 re-scoped to settings page only; P1-12 re-scoped to user management + audit viewer + full matrix sweep + FR-AUT-09; FR-AUT-09 removed from P1-11. Stray "(no)" removed from this row. |
| F2 | 02-phase-1.md (P1-3, P1-5), 04-must-coverage.md | P1-3 keeps CRUD/archive/picker only; movement supplier FK → P1-4/b; payload contract → P1-5/contract; AC-25 rejection server half → P1-5/server. |
| F3 | 00-overview.md, 01-phase-0.md (P0-5), 02-phase-1.md, 03-phases-2-to-5.md | P0-5 split a/b/c; client sub-issues phase 1+ blocked by P0-5/b (see G7 for the final split). |
| F4 | 01-phase-0.md (P0-1, P0-6), 02-phase-1.md (P1-2, P1-4, P1-8, P1-10) | P0-1 split a–d; P1-4 split a–d (guard tests first, tests-first = Q1 answer); FTS5 moved to P1-8/server-a; P1-2 split server a–c + client a–c (matrix isolated); P1-8/server split a–b; P1-10/server split a–c; P0-6 restricted to spikes/ + docs/adr, owner note. |
| F5 | 01-phase-0.md (P0-3) | Walking-skeleton endpoint is PUBLIC (health/app-info); P0-3 checklists + integration fixed; session-protected current-user first in P0-4. |
| F6 | 00-overview.md, 02-phase-1.md (P1-8), 03-phases-2-to-5.md (P4-2) | P1-8 blocked by P1-2, P1-4, P1-7; P4-2 blocked by P1-9, P3-2, P0-6. |
| F7 | 02-phase-1.md (P1-10) | Folder picker → text field (client); path validated exists+writable, Persian errors (server-a). |
| F8 | 01-phase-0.md (P0-2/integration) | Playwright offline guard: fails on any non-localhost request, in CI from phase 0; P5-2 keeps clean-machine check. |
| F9 | 00-overview.md §6, 03-phases-2-to-5.md (P4-3), 04-must-coverage.md | Purchase suggestions = FR-NTF-04 out/low list without quantities until FR-NTF-06; backlog row updated. |
| F10 | 00-overview.md §8 | Owner inputs: Word file before Phase 1 ends; P2-2 manual-Excel fallback; parallel-use timing. |
| F11 | 01-phase-0.md (P0-1/b), 03-phases-2-to-5.md (P5-3) | axe in client rig + main pages; P5-3 perf-budget check (P5-3/d) + separate user guide (P5-3/c). |
| F12 | 00-overview.md, 03-phases-2-to-5.md (P5-3/a), 04-must-coverage.md | FR-SYS-08 labelled Should everywhere, kept in P5-3/a, not in Must table. Phase 0 header count = 6. 00-overview_1.md never existed (no-op). No `P1-05` style used. |
| F13 | 00-overview.md §7, all files | Q1–Q3 answered, [provisional] removed everywhere; Q4 open → F10. |
| F14 | all files | Feature index (31 parents), counts, sequencing, coverage table, phase 2–5 lists regenerated. |
| G1 | 00-overview.md §3, 01-phase-0.md, 02-phase-1.md, 03-phases-2-to-5.md | Self-contained template: PRD ids, Side, Allowed paths, Blocked by, Size, ≤5 items on EVERY sub-issue; Side + Allowed paths columns in file 03; E2E folder `client/e2e/` fixed and recorded in ADR-0001 (P0-1/b, P0-1/d). |
| G2 | 02-phase-1.md (P1-4, P0-1/b), 00-overview.md | P1-4 blocked by P1-2, P1-3; `invoice_id` plain integer in P1-4/b, FK migration item in P3-1/server; Playwright rig moved P0-3/integration → P0-1/b; P0-2/integration blocked by P0-1/b; P0-1/d fills only existing commands, P0-2/P0-3/integration add their own CLAUDE.md command items; P1-3 blocked by P1-0. |
| G3 | 02-phase-1.md (P1-0), 04-must-coverage.md | P1-0/server split: server-a settings, server-b permissions, server-c audit; FR-AUT-06 → P1-0/server-c + P1-12/client. |
| G4 | 00-overview.md §1, 02-phase-1.md (P1-1/server-a, P1-2/server-a, P1-3/server, P1-6/server) | Permission rule added to global rules; staff-fixture 403 test items added; P1-1/server split into server-a + server-b; P1-12/server-b is the final sweep. |
| G5 | 02-phase-1.md (P1-2), 04-must-coverage.md | P1-2/client-d product form + client-e variants tab added; P1-2/integration extended (create → deactivate → history kept); FR-PRD-01 → server-a + client-d, FR-PRD-04 → server-b + client-e. |
| G6 | 01-phase-0.md (P0-2) | P0-2/client split into client-a (core wiring) + client-b (RTL, font, shell, routes). |
| G7 | 00-overview.md §5, 01-phase-0.md (P0-5), 02-phase-1.md | P0-5/b blocked by P0-2 only, delivers provisional tokens + formatters; new P0-5/c applies final token values, blocked by P0-5/a + P0-5/b; phase 1+ client blocked by P0-5/b only; P1-2/client-b also blocked by P0-5/c; AC-22 row updated. |
| G8 | 03-phases-2-to-5.md (P5-2, P5-3) | P5-2 split a/b; P5-3 split a/b/c/d; each row has Side + Allowed paths. |
| G9 | 02-phase-1.md (P1-9/contract), 03-phases-2-to-5.md (P3-1/integration), README.md | Invoice-filter note in P1-9/contract; exercise item in P3-1/integration; README counts re-counted from headings (P0: 19 subs, P1: 64 subs, P2–5: 46 rows). |
| H1 | 01-phase-0.md | Vite `/api` dev proxy added to P0-2/client-a (+ `client/vite.config.*` allowed); proxy round-trip check added to P0-2/integration. |
| H2 | 01-phase-0.md, 02-phase-1.md, 03-phases-2-to-5.md | Every "(parent blockers)" replaced by explicit sub-issue ids; no sub-issue is blocked by its own parent (cycles gone). Notation like `P3-1/P3-3` rewritten so it cannot be read as a sub-issue id. |
| H3 | 01-phase-0.md | P0-5/b restyles only the P0-2 shell (P0-4/client uses tokens from the start); theme persisted per browser (ADR); formatters read a local provider until P5-1/client wires the settings store. |
| H4 | 01-phase-0.md | Removed the stray "FR-AUT-12 n/a" reference from P0-2/client-b. |
| H5 | 02-phase-1.md (P1-5/contract, server, client) | `occurred_on` (BR-02) added to payload, server rule and form; entry purchase-price snapshot taken by the server (BR-08, §5.2). |
| H6 | 02-phase-1.md (P1-12), 04-must-coverage.md | Audit-log list API added (P1-12/contract + server-b); P1-12 server split into server-a (users, FR-AUT-09), server-b (audit list), server-c (price toggle + sweep); coverage rows updated. |
| H7 | 01-phase-0.md (P0-1/c), 02-phase-1.md (P1-4/a), 00-overview.md §7 | Guard tests merged as `xfail(strict=True)` so CI stays green; later P1-4 sub-issues remove the markers; the CI job passes while no guard tests exist yet. |
| H8 | 00-overview.md §1, 02-phase-1.md (P1-0/server-b, P1-2/server-a, P1-7/server), 03-phases-2-to-5.md | ONE shared price-visibility mechanism from P1-0; every payload exposing purchase price, value or profit uses it (P1-2, P1-7, P3-1, P3-2, P4-1, P4-2, P4-3). |
| H9 | 00-overview.md §1, 02-phase-1.md (P1-12/server-c), 03-phases-2-to-5.md | Matrix sweep is progressive: P1-12 covers phase-1 rows; P2-2/server and P5-1/server carry their own 403 tests; new P5-3/e re-runs the full sweep and the Quality Bar walkthrough. |
| H10 | 01-phase-0.md (P0-2/server), 03-phases-2-to-5.md (P5-2/a), README | `scripts/` added to allowed paths for the start script and packaging; root CLAUDE.md repo map updated with `scripts/` and `docs/plan/`. |
| H11 | 02-phase-1.md (P1-11), 04-must-coverage.md | P1-11/server split into server-a (codes, reset with code, session revocation; extends the P0-4 first-run response), server-b (machine command), server-c (lockout); integration gets a lockout check. |
| H12 | 02-phase-1.md (P1-4), 04-must-coverage.md, 00-overview.md | P1-4 is now a–e: a guard tests, b model fields + CHECK + FKs, c append-only trigger + reversal link + indexes, d StockService core, e idempotency. References renumbered. |
| H13 | 02-phase-1.md (P1-2/client-e), 00-overview.md §8 | Threshold override UI is owned by P1-7/client only; P0-5/a must be delivered before P1-2/client-b and P0-5/c. |
| H14 | README.md, CHANGES.md | Counts recomputed from the files: P0 = 20 sub-issues (incl. the P0-6 spike), P1 = 68, phases 0–1 = 88, phases 2–5 = 47 rows. |
