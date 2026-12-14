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
