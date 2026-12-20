# Plan — DRAFT (issue breakdown)

> Draft planning files. No GitHub issues created yet, no code. Source of truth stays `docs/prd/`.
> When approved, each `P<phase>-<n>` becomes a parent GitHub issue under its phase milestone,
> and each sub-issue is created from the checklists here (labels per `00-overview.md` §2).
> How the agent turns this plan into issues and works through them: `HOW-TO-USE.md`.

| File | Contains |
|---|---|
| [00-overview.md](00-overview.md) | Rules, numbering, feature index (31 parents), sequencing, Should/Could backlog, answered questions, owner inputs |
| [01-phase-0.md](01-phase-0.md) | Phase 0 full sub-issues: 6 parents, 20 sub-issues |
| [02-phase-1.md](02-phase-1.md) | Phase 1 full sub-issues: 13 parents, 68 sub-issues |
| [03-phases-2-to-5.md](03-phases-2-to-5.md) | Phases 2–5 title lists: 12 parents, 47 sub-rows, phase gates |
| [04-must-coverage.md](04-must-coverage.md) | Every Must FR/BR/AC → issue(s). Coverage complete (94 of 94) |
| [CHANGES.md](CHANGES.md) | Revision log (fix id → files and issues changed) |
| [HOW-TO-USE.md](HOW-TO-USE.md) | Steps for creating the GitHub issues and working through them one by one |

## Status
- Phases 0–1: fully specified (88 sub-issues), ready to become issues.
- Phases 2–5: titles + chains fixed (47 sub-rows); expanded when each phase starts.
- Owner inputs still needed: the Word file (before Phase 1 ends), the design of the 4 key
  screens (P0-5/a), and the shop computer for P0-6 and P5-2/b (see `00-overview.md` §8).
- Verified by script: no dependency cycles, no forward-phase blockers, every sub-issue has PRD ids,
  Side, Allowed paths, Blocked by, Size and at most 5 checklist items; all 57 Must FRs, 12 BRs and
  25 ACs are covered.
