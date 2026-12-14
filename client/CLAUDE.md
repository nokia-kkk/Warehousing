# client/CLAUDE.md — React frontend

Read the root `CLAUDE.md` first. This file adds frontend-only rules.

## Read first (in `docs/prd/`)
`20-ux-ui`, `30-architecture` (frontend standards), `17-search-filters`, plus the PRD file
of the feature you are touching.

## Stack
React, TypeScript (`strict`), Vite, TanStack Query, TanStack Table, React Hook Form, Zod,
Tailwind CSS, shadcn/ui, Recharts, a Jalali date library, Vitest, Testing Library, MSW,
Playwright. Pin exact versions once chosen. No other UI or state libraries without asking.

## Structure
- `features/<name>/{api,hooks,components,lib}`; `pages/` only composes features, no logic.
- One HTTP client (CSRF, standard errors, redirect to login on 401).
- API types are generated from the backend OpenAPI spec. Never hand-write API types.
- Path aliases for imports; no deep relative imports across features.

## Data fetching (TanStack Query)
- Until the backend endpoint exists, build against MSW handlers made from
  `docs/api/openapi.yaml`. Never invent a response shape; if the contract is missing
  something, stop and ask for a contract issue.
- Query keys are built only in `queryKeys.ts`; never inline in components.
- One custom hook per query and per mutation (`useProducts`, `useCreateMovement`).
- Every mutation declares its cache invalidation (movement -> products, dashboard, alerts).
- NEVER update stock optimistically. The server is the only authority for quantities.
- Do not compute stock, totals or statuses on the client; display what the API returns.

## Tables (TanStack Table)
- Server-side pagination, sorting and filtering. Columns defined in their own files.
- Virtualise the batch-entry grid. Column chooser and row density toggle.
- Filters, sort and page live in the URL (shareable, refresh-safe, correct back button).
  Active filters show as removable chips.

## Forms (React Hook Form + Zod)
- One Zod schema per form, Persian messages. Server errors map onto the matching field.
- Server validation is authoritative; the client only improves UX.
- Each submit carries an idempotency key; disable the button while submitting.
- Keyboard-first: quick entry and batch grid work without a mouse (see `20-ux-ui` 9.5).

## UI and design
- Use design tokens only. No ad-hoc colours, spacing, shadows or radii.
- Light and dark themes are designed separately; both must be checked. Default follows system.
- Colour only for meaning: red out of stock, amber low stock, green success.
- Follow the "must NOT appear" list in `20-ux-ui` 9.2 (no gradients, glassmorphism, emoji
  icons, hero pages). One icon family. Interaction feedback under 150 ms.
- Every list and page has designed empty, loading (skeleton), error and success states.
- Global ErrorBoundary, 403 and 404 pages, one standard toast component.
- Persian only via the i18n file. No hard-coded user strings in components.

## Persian and RTL
- RTL layout; use logical CSS properties (start/end), not left/right.
- Vazirmatn font bundled locally. NEVER load fonts or assets from a CDN.
- Persian or Latin digits via one setting (default Persian). Tabular digits in tables.
- Jalali dates in the UI; the API speaks UTC ISO. Convert only at the display edge.
- Money: integer toman with thousands separators and the word "toman".
- Search input is normalised the same way as the server (Arabic yeh/kaf, half-space, digits).

## Printing
- A4 print CSS for invoices and reports with safe margins; the PDF uses the same template.
- Check Persian shaping and RTL in print preview.

## Accessibility
- `jsx-a11y` lint on; visible focus ring; AA contrast in both themes; labels on all controls.

## Testing
- Vitest + Testing Library for hooks and pages; MSW to mock the API.
- Playwright for login, recording a stock movement, and confirming an invoice.
- Name tests with the AC or FR IDs they cover. Automated accessibility check on main pages.

## Commands
TODO: fill in after the scaffold exists (dev, build, test, lint, typecheck, e2e,
generate API types). Do not invent them.

## Do not
- Use Redux, optimistic stock updates, `any`, or inline query keys.
- Import fonts, scripts or images from the internet.
- Duplicate filter state outside the URL.
- Edit anything under `server/`.
