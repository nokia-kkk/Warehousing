# HOW-TO-USE.md — turn this plan into GitHub issues and work through them

For the coding agent. Read the root `CLAUDE.md` first, then `docs/plan/README.md`.
Do not write application code while creating issues. Never change wording in the plan files; if
something looks wrong, ask the owner.

## Step 1 — Milestones and labels (show the list, wait for "approved")
- Milestones: `phase-0` … `phase-5` (names as in `docs/prd/50-plan-and-risks.md`).
- Labels: `phase-0`…`phase-5`, `contract`, `server`, `client`, `integration`, `infra`, `docs`,
  `design`, `spike`, `needs-owner`, `blocked`.

## Step 2 — Parent issues (31)
One issue per `P<phase>-<n>` in `00-overview.md` §4. Title `[P1-5] Quick entry, exit & adjustment`.
Body: goal, PRD refs, "Blocked by", and a checklist of its sub-issues (link them after Step 3).

## Step 3 — Sub-issues
- Phases 0 and 1 (88 sub-issues): create every sub-issue exactly as written in `01-phase-0.md` and
  `02-phase-1.md`. Title `[P1-5/server] <title>`; body = the PRD, Side, Allowed paths, Blocked by, Size
  fields and the acceptance checklist, verbatim. Use GitHub Sub-issues if available; otherwise a task
  list in the parent. Labels: its side, its phase; add `needs-owner` to P0-5/a, P0-6 and P5-2/b.
- Phases 2–5: create the parent issues only. When the owner says "start phase N", expand that phase's
  rows from `03-phases-2-to-5.md` into the same template (one side, S or M, at most 5 checklist items)
  and show them for approval before creating them.

## Step 4 — Working order (one issue per session)
1. Pick the lowest-numbered issue whose every "Blocked by" id is closed. Skip `needs-owner` issues
   and tell the owner what is needed.
2. Server and client sub-issues of one feature may run in parallel only after their `[contract]`
   sub-issue is merged (root `CLAUDE.md` §10). Never edit the other side's folder.
3. Touch only the issue's Allowed paths. If you need another file, stop and ask.
4. Read only the docs the issue needs (`CLAUDE.md` §2 table). Tests first; use the commands in the
   `CLAUDE.md` Commands sections; reference PRD ids in commits and test names.
5. When done: tick every checklist item, show the real test output, close the issue, report in at most
   5 lines, then stop.

## Step 5 — After each phase
Report which acceptance items (AC-xx) now pass and wait for the owner's "start phase N+1".

## Never
Create issues the owner has not approved; edit plan or PRD files without asking; guess an undecided
item (see `docs/prd/60-open-questions.md`); skip an issue that needs the owner.
