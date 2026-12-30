# CLAUDE.md — Warehouse Management System (root)

Loaded every session. Rules and pointers only; details live in `docs/prd/`.
Sub-projects have their own file: `server/CLAUDE.md`, `client/CLAUDE.md`.

## 1. What this is
Offline-first warehouse (stock) management web app for one sports apparel/equipment shop:
one warehouse, one fixed delivery destination (the shop). Persian UI (RTL, Jalali dates,
toman), English code. Runs on a local computer without internet. Source is public;
real shop data never enters the repo. Working name: `anbar` (placeholder).

## 2. Read the right docs (never read everything)
Start with `docs/prd/README.md` and `docs/prd/00-overview.md`, then only what the task needs:

| Task | Read (in `docs/prd/`) |
|---|---|
| Categories, attributes, products, variants | 10-catalog, 01-business-rules, 31-data-model |
| Stock movements, reversals, alerts | 11-stock-and-alerts, 01-business-rules, 31-data-model |
| Delivery invoices and printing | 12-invoices, 01-business-rules, 20-ux-ui |
| Dashboard and reports | 13-reports, 01-business-rules |
| Import from Word/Excel | 14-import, 11-stock-and-alerts |
| Login, roles, permissions, backup, settings | 15-auth-and-system |
| Suppliers | 16-suppliers |
| Search and filters | 17-search-filters |
| UI/UX, themes, Persian typography | 20-ux-ui |
| Architecture, stack, code standards | 30-architecture |
| Database schema | 31-data-model |
| Writing tests | 40-acceptance |
| Planning or splitting issues | 50-plan-and-risks |
| Anything undecided | 60-open-questions |

Server work: also read `server/CLAUDE.md`. Client work: also read `client/CLAUDE.md`.
Requirement text in `docs/prd/` is English; UI strings are Persian.

## 3. Locked stack (changing it needs my explicit approval)
- Backend: Python, Django (current LTS), Django REST Framework, SQLite in WAL mode.
- Auth: Django session cookie + CSRF. Not JWT.
- Frontend: React, TypeScript, Vite, TanStack Query, TanStack Table, React Hook Form, Zod,
  Tailwind CSS, shadcn/ui, Recharts.
- Frontend is built once and served by Django (one process, one port, no Docker on the shop PC).
- Verify exact versions from official sources at project start; then pin them.

## 4. Non-negotiable rules
1. Stock changes only by recording ledger movements through `StockService`. Never edit a stock number.
2. Movements are immutable. A mistake is fixed with a reversal movement, never an edit or delete.
3. Stock is never negative. Invoice confirmation is atomic (all lines or none).
4. Money is integer toman. Database time is UTC; Jalali is display only (Asia/Tehran).
5. No CDN, external font, or network call at runtime. The app must work offline.
6. No secrets, real shop data, or database files in git.
7. Permissions are enforced on the server, not only in the UI (matrix in `15-auth-and-system.md`).
8. Items with history are archived, never deleted.
9. Do not guess requirements. If something is missing or conflicts with the PRD, ask me and
   list it; do not silently decide. Undecided items are in `60-open-questions.md`.
10. Real shop data (the owner's Word/Excel product list, real prices, real stock counts) never
    goes into the repo: not in code, tests, fixtures, seed data, issues, PR text or commit
    messages. The owner keeps those files OUTSIDE the repo and gives you the path; read them
    only when an issue needs it. Tests and seed data use obviously fake data, and only inside
    a `fixtures/` folder.

## 5. Workflow
- Each agent session works on ONE GitHub issue at a time (one session per side, server and
  client, may run in parallel; see section 10). Reference PRD IDs (FR-*, BR-*, AC-*) in the
  issue, the commit message and the test names.
- Take work only from a GitHub issue created from `docs/plan/`; touch only that issue's
  Allowed paths. Before editing, list the files you will touch. Do not edit files outside that list.
- Tests first: a task is not done until its tests pass. Guard tests for BR-01..BR-06 are
  mandatory and must never be weakened or deleted.
- Small commits, one logical change each. Run the checks in section 8 before every commit.
- No new dependency without asking. No refactors unrelated to the issue.
- If a task seems to need a rule change, stop and ask.

## 6. Definition of done
Follow `docs/prd/02-quality-and-nfr.md` (Quality Bar) and the relevant AC items in
`docs/prd/40-acceptance.md`. All states (empty, loading, error) handled; Persian messages
with a remedy; keyboard usable; both themes checked; tests green; lint and typecheck clean.

## 7. Language policy
- Code, comments, commit messages, docs: English.
- UI strings: Persian, kept in one i18n file; never hard-coded inside components or views.
- Persian text always passes through normalisation for search and import (Arabic yeh/kaf,
  half-spaces, digits).

## 8. Commands
TODO: fill in after the phase 0 scaffold exists. Do not invent commands before then.
- Server: test / lint / format / migrate / run: TODO
- Client: test / lint / typecheck / build / dev: TODO
- Start whole app locally: TODO

## 10. Parallel development (server and client at the same time)
Both sides are built simultaneously, contract-first.
1. The API contract is `docs/api/openapi.yaml`, generated by the backend (drf-spectacular)
   and committed. It is the only thing the two sides share.
2. Every feature starts with a small CONTRACT issue: endpoints, request/response shapes and
   errors defined in the spec. Once merged, the server issue and the client issue for that
   feature run in parallel. Label issues `contract`, `server` or `client`; link each pair.
3. The server agent edits only `server/`; the client agent edits only `client/`. Never touch
   the other side's folder. If a side needs a contract change, stop and open a contract issue.
4. Until the real endpoint exists, the client builds against MSW mocks made from the spec.
   Never invent a response shape. Client API types are generated from the spec file.
5. Any API change regenerates `docs/api/openapi.yaml` in the same commit. CI fails if the
   committed spec is stale. The contract is never changed silently.
6. One branch (or git worktree) per side per issue: `server/<issue>-<slug>`,
   `client/<issue>-<slug>`.
7. When both sides of a feature are merged, run the integration check (the matching
   Playwright path from `docs/prd/40-acceptance.md`) against the real server before closing.
8. Dev setup: Django and the Vite dev server run side by side; Vite proxies `/api` to Django
   so the browser sees one origin (cookies and CSRF behave like production). Ports and
   commands: TODO in phase 0. In production Django serves the built client.

## 9. Repo map
```
/                   CLAUDE.md (this file)
docs/prd/           split PRD (source of truth)   docs/adr/  decisions (create in phase 0)
docs/api/           openapi.yaml (the API contract, generated by the backend)
docs/plan/          issue plan (phases, sub-issues); read docs/plan/HOW-TO-USE.md first
docs/archive/       PRD-combined.md (duplicate copy; do NOT read it)
scripts/            start scripts and packaging (phase 0 and 5)
server/             Django backend + CLAUDE.md
client/             React frontend + CLAUDE.md
```
GLOSSARY.md and ADRs (phase 0): read them before any task once they exist.

## Agent skills

### Issue tracker

Issues are tracked as GitHub issues in nokia-kkk/Warehousing (via `gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: root `GLOSSARY.md` + `docs/adr/`, created lazily by `/domain-modeling`. See `docs/agents/domain.md`.
