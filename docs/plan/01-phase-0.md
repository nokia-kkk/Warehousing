# Plan 01 — Phase 0: Skeleton (DRAFT)

> Milestone `phase-0`. Goal per `50-plan-and-risks.md` §14: repo, CI, Django + Vite, Django
> serves the frontend, start script, local font, login, Persian PDF sample on the shop computer,
> design of the 4 key screens, GLOSSARY + ADRs, guard-test rig, dev proxy, OpenAPI export and
> type generation, MSW setup, one walking-skeleton endpoint end to end.
> Every sub-issue is self-contained per the template in `00-overview.md` §3: max 5 checklist
> items, one side, Allowed paths.

---

## P0-1 — Repo & CI scaffold
- PRD: `30-architecture.md` (stack, standards, CI), root `CLAUDE.md` §8.
- Goal: both toolchains runnable with pinned versions; CI runs lint + tests; docs seeded.
- Blocked by: —

### P0-1/a — Server rig
- PRD: `30-architecture.md` backend standards.
- Side: infra
- Allowed paths: `server/`, `server/CLAUDE.md`
- Blocked by: —
- Size: S
- Acceptance checklist:
  - [ ] Versions verified from official sources and pinned in the server manifest.
  - [ ] `pytest` and `ruff` (lint + format) run and pass on an empty suite.
  - [ ] `server/CLAUDE.md` Commands: add test, lint, format.

### P0-1/b — Client rig (+ Playwright, axe)
- PRD: `30-architecture.md` frontend standards; `02-quality-and-nfr.md` accessibility row.
- Side: infra
- Allowed paths: `client/`, `client/CLAUDE.md`
- Blocked by: —
- Size: S
- Acceptance checklist:
  - [ ] Versions pinned; `vitest`, `eslint` (incl. `jsx-a11y`), `tsc`, `prettier` pass.
  - [ ] Playwright rig installed; E2E folder `client/e2e/` decided and recorded in ADR-0001.
  - [ ] axe accessibility checks wired to run on main pages as they appear.
  - [ ] `client/CLAUDE.md` Commands: add test, lint, typecheck, e2e.

### P0-1/c — GitHub Actions
- PRD: `30-architecture.md` (CI row); guard-test rule in backend standards.
- Side: infra
- Allowed paths: `.github/`
- Blocked by: P0-1/a, P0-1/b
- Size: S
- Acceptance checklist:
  - [ ] Workflow runs both rigs on push/PR; red build on any failure.
  - [ ] Placeholder job for the stale-spec check (activated in P0-3).
  - [ ] Mandatory job for guard tests BR-01..BR-06: it passes while none exist yet (pytest no-tests-collected case handled); P1-4/a adds them as `xfail(strict=True)` markers (Q1 answered).

### P0-1/d — Docs seed
- PRD: `30-architecture.md` (GLOSSARY, ADR rules).
- Side: docs
- Allowed paths: `docs/adr/`, `GLOSSARY.md`
- Blocked by: P0-1/a, P0-1/b (records the E2E folder decision)
- Size: S
- Acceptance checklist:
  - [ ] `GLOSSARY.md` seeded from `01-business-rules.md` §5.1.
  - [ ] `docs/adr/ADR-0001`: stack confirmation + E2E folder (`client/e2e/`) decision.

## P0-2 — App skeleton: Django + Vite, one process
- PRD: `30-architecture.md` (architecture rules 4–5), `20-ux-ui.md` §9.6, FR-SYS-06 (v0; final in P5-2).
- Goal: built client served by Django from one port; Vite dev proxy so cookies/CSRF behave like production; start script v0.
- Blocked by: P0-1

### P0-2/server — Django project skeleton
- PRD: FR-SYS-06 (v0); `31-data-model.md` integrity rule 2 (WAL).
- Side: server
- Allowed paths: `server/`, `server/CLAUDE.md`, `scripts/`
- Blocked by: P0-1/a
- Size: M
- Acceptance checklist:
  - [ ] Django project, SQLite in WAL mode (exact Django option verified), no business models.
  - [ ] Built client served by Django (single port); `/api/*` reserved for DRF.
  - [ ] Start script v0 (in `scripts/`) runs the app and opens the browser.
  - [ ] `CLAUDE.md` Commands: add start; server lint/type/test green.

### P0-2/client-a — React core wiring
- PRD: `30-architecture.md` frontend standards (structure, API layer, query keys).
- Side: client
- Allowed paths: `client/src/`, `client/vite.config.*`
- Blocked by: P0-1/b
- Size: S
- Acceptance checklist:
  - [ ] Vite + React + strict TypeScript (no `any`), Tailwind, shadcn/ui, TanStack Query, React Hook Form + Zod.
  - [ ] Feature-folder structure, `queryKeys.ts`, one HTTP client (CSRF + 401-redirect stubs).
  - [ ] Vite `/api` dev proxy to Django configured: the browser sees one origin and the session cookie + CSRF work through it, like production.

### P0-2/client-b — RTL, font, shell, routes
- PRD: `20-ux-ui.md` §9.4, §9.6; AC-19 (precondition: no CDN).
- Side: client
- Allowed paths: `client/src/`, `client/public/fonts/`
- Blocked by: P0-2/client-a
- Size: S
- Acceptance checklist:
  - [ ] RTL layout; Vazirmatn bundled locally (no CDN); i18n file, no hard-coded Persian strings.
  - [ ] Route skeleton of `20-ux-ui.md` §9.4 (empty states), ErrorBoundary, 404 page.
  - [ ] Client lint/typecheck/test green.

### P0-2/integration — one process, one port, offline guard
- PRD: AC-19 (enforcement from phase 0); `30-architecture.md` rule 5.
- Side: integration
- Allowed paths: `client/e2e/`, `CLAUDE.md`
- Blocked by: P0-2/server, P0-2/client-b, P0-1/b
- Size: S
- Acceptance checklist:
  - [ ] Playwright: start script serves the app at one port; SPA deep link works.
  - [ ] Playwright offline guard in CI from phase 0: test FAILS on any request to a non-localhost host.
  - [ ] `CLAUDE.md` Commands: add e2e command.
  - [ ] Through the dev proxy a public request and the CSRF cookie round-trip correctly (automated, or a documented manual check).

## P0-3 — Contract pipeline & walking skeleton
- PRD: `30-architecture.md` (API-first, parallel development), root `CLAUDE.md` §10.
- Goal: spec committed, types generated, MSW mocks, stale-spec CI, one real endpoint E2E.
- Blocked by: P0-2
- Note: the walking-skeleton endpoint is PUBLIC (health/app-info) — login arrives in P0-4 (F5).

### P0-3/contract — spec + tooling conventions
- PRD: root `CLAUDE.md` §10.1, §10.5.
- Side: contract
- Allowed paths: `docs/api/`, `docs/adr/`
- Blocked by: P0-2/integration
- Size: S
- Acceptance checklist:
  - [ ] `docs/api/openapi.yaml` generated by drf-spectacular and committed; regen documented.
  - [ ] CI stale-spec check activated (fails on an out-of-date committed spec).
  - [ ] Client typegen command documented and run once; MSW convention documented.

### P0-3/server — one public endpoint
- PRD: `30-architecture.md` API-first rule 1.
- Side: server
- Allowed paths: `server/`, `docs/api/`
- Blocked by: P0-3/contract
- Size: S
- Acceptance checklist:
  - [ ] Public health/app-info endpoint (no auth) exposed in the spec; endpoint test green.
  - [ ] Spec regenerated in the same commit.

### P0-3/client — consume the endpoint
- PRD: `30-architecture.md` frontend standards (API layer, all states).
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P0-3/contract, P0-2/client-b
- Size: S
- Acceptance checklist:
  - [ ] Types imported from generated output only; hook + `queryKeys.ts` entry.
  - [ ] MSW mock; page renders loading/error/success from the mock and from the real server.

### P0-3/integration — walking-skeleton E2E
- PRD: `30-architecture.md` (tests row); AC precondition for P0-4/integration.
- Side: integration
- Allowed paths: `client/e2e/`
- Blocked by: P0-3/server, P0-3/client
- Size: S
- Acceptance checklist:
  - [ ] Playwright: public endpoint fetched and rendered on the real server (no auth, matching P0-3/server).
  - [ ] `CLAUDE.md` Commands: confirm e2e command exists.

## P0-4 — First-run setup & login
- PRD: FR-AUT-01, FR-AUT-02; AC-01; cookie details `15-auth-and-system.md` §7.8 (FR-AUT-11 lockout lands in P1-11).
- Goal: manager creates account on first run; login with HttpOnly session cookie, remember me ≈ 30 days; CSRF; logout.
- Blocked by: P0-3

### P0-4/contract
- PRD: FR-AUT-01, FR-AUT-02.
- Side: contract
- Allowed paths: `docs/api/`
- Blocked by: P0-3/integration
- Size: S
- Acceptance checklist:
  - [ ] Spec: first-run setup (valid only while no user exists), login, logout, current-user (session-protected — first authenticated endpoint).
  - [ ] Errors: invalid credentials, already set up, CSRF failure.

### P0-4/server
- PRD: FR-AUT-01, FR-AUT-02, FR-AUT-03 (baseline hashing + rules).
- Side: server
- Allowed paths: `server/`, `docs/api/`
- Blocked by: P0-4/contract
- Size: M
- Acceptance checklist:
  - [ ] First-run setup refuses when an account exists (test).
  - [ ] Session cookie HttpOnly, SameSite=Lax, `Secure` off on plain HTTP; remember me ≈ 30 days (test).
  - [ ] CSRF enforced on writes; logout destroys session (test); passwords hashed, min rules (test).

### P0-4/client
- PRD: AC-01 (UI half); Quality Bar messages.
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P0-4/contract, P0-5/b
- Size: M
- Acceptance checklist:
  - [ ] `/login` (username, password, remember me) with Zod + Persian errors with remedy.
  - [ ] First-run wizard when no account; hidden afterwards.
  - [ ] 401 → `/login` redirect; authed shell → `/`; all states; keyboard-only.

### P0-4/integration
- PRD: AC-01.
- Side: integration
- Allowed paths: `client/e2e/`
- Blocked by: P0-4/server, P0-4/client
- Size: S
- Acceptance checklist:
  - [ ] Playwright AC-01: create account, log in with remember me, session survives browser restart.

## P0-5 — Design foundations
- PRD: `20-ux-ui.md` §9.1–9.7; AC-22; open question 11.
- Goal: 4 key screens designed (owner); provisional tokens unblock client work; final tokens applied later (G7).

### P0-5/a — Design the 4 key screens — NEEDS THE OWNER
- PRD: `20-ux-ui.md` §9.7; open question 11.
- Side: design (owner-only, not an agent task)
- Allowed paths: `docs/design/`
- Blocked by: —
- Size: M
- Acceptance checklist:
  - [ ] Dashboard, product-creation variant matrix, batch entry, A4 slip designed in light AND dark; reviewed against §9.2.
  - [ ] Accent colour picked (open question 11); token list + exported screens delivered.

### P0-5/b — Provisional tokens, themes, formatters
- PRD: AC-22; `20-ux-ui.md` §9.3, §9.6.
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P0-2/client-b (only — design must not block client work, G7)
- Size: M
- Acceptance checklist:
  - [ ] Provisional token set (neutral base, placeholder accent); only tokens used in code; the P0-2 shell and routes restyled with them (P0-4/client uses the tokens from the start).
  - [ ] Light/dark/system themes: no flash on switch; the choice is persisted per browser (localStorage) and survives reopen (AC-22 test); decision recorded in an ADR.
  - [ ] Shared formatters: digit style (Persian/Latin) read from a local provider with a Persian default (wired to the settings store in P5-1/client), toman thousands separators, Jalali dates (Asia/Tehran).
  - [ ] Tabular digits + RTL verified in a table and a form; AA contrast in both themes.

### P0-5/c — Apply final design tokens
- PRD: `20-ux-ui.md` §9.1, §9.7; open question 11.
- Side: client
- Allowed paths: `client/src/`
- Blocked by: P0-5/a, P0-5/b
- Size: S
- Acceptance checklist:
  - [ ] Final token VALUES from the owner's design applied (no structural change); AC-22 re-verified.

## P0-6 — Persian print/PDF spike — NEEDS THE OWNER AT THE SHOP COMPUTER
- PRD: `50-plan-and-risks.md` §15 (PDF risk); `30-architecture.md` (method chosen in phase 0); AC-11 (print part); open questions 2, 3, 4.
- Goal: Persian RTL A4 sample printed + PDF method chosen; ADR-0002.
- Side: spike
- Allowed paths: `spikes/`, `docs/adr/`
- Blocked by: P0-2/client-b
- Size: M
- Acceptance checklist:
  - [ ] Persian RTL sample printed on real A4 from the shop computer (correct shaping, digits, margins).
  - [ ] Chosen PDF method matches the printed template (AC-11 wording); ADR-0002 records it.
  - [ ] Shop computer OS/specs recorded (open question 2).

---

## Phase 0 done when
- One script starts the app; AC-01 green; contract pipeline produced one E2E feature; provisional tokens + themes + formatters in place (P0-5/c pending the owner's design); PDF method decided on the shop computer; CI green with guard-test + offline-guard jobs.
