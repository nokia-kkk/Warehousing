# server/CLAUDE.md — Django backend

Read the root `CLAUDE.md` first. This file adds backend-only rules.

## Read first (in `docs/prd/`)
`31-data-model`, `01-business-rules`, `30-architecture` (backend standards),
`15-auth-and-system` (permissions), plus the PRD file of the feature you are touching.

## Stack
Python, Django (current LTS), Django REST Framework, SQLite (WAL), drf-spectacular
(OpenAPI), pytest, Ruff, Pillow, openpyxl, python-docx. Pin exact versions once chosen.

## Layering
- Thin views/serializers -> services -> models. All business logic lives in services.
- Views never touch stock, prices or invoice state directly; they call a service.
- Proposed apps (confirm in the phase 0 issue before creating): `core`, `accounts`,
  `catalog`, `inventory`, `invoices`, `reports`, `imports`.
- Cross-app access goes through services, not by importing another app's internals.

## Stock rules (BR-01..BR-06) — most important code in the project
- `StockService` is the ONLY code allowed to change a variant's stored quantity, inside
  the same transaction that inserts the movement.
- Use SQLite IMMEDIATE transaction mode for writes (verify the option name in the Django
  docs for the chosen version) so concurrent writes cannot corrupt stock.
- No database trigger may update quantity (it would be counted twice).
- Movements are append-only: block update and delete in the app layer AND with a DB trigger.
- DB constraints: `CHECK (quantity >= 0)` on variant; sign of movement quantity must match
  its type; unique (variant, attribute) in variant_option; unique original code when present.
- Reversal = a new movement pointing to the original (unique), never an edit.
- Quantity sign is derived from the movement type, never trusted from the client.
- Every write endpoint accepts an idempotency key; a repeated key returns the first result.
- Invoice confirm and cancel, batch save and import commit are single atomic transactions.
- Provide a health-check command comparing stored stock with the sum of movements.

## Auth and permissions
- Django session auth, HttpOnly cookie, CSRF on. `Secure` flag only when served over HTTPS.
- No public sign-up. Manager creates users. Roles are permission-based (manager, staff).
- Permission classes enforce the matrix in `15-auth-and-system.md` (e.g. staff cannot
  archive, reverse, cancel invoices, import, or change settings).
- Passwords use Django's strong hashers. Recovery codes are stored hashed and single-use.
  Provide a local `reset-password` management command. Revoke sessions after any reset.
- Rate-limit login and recovery attempts using an in-process cache (no Redis).
- `audit_log` must never store secrets or password hashes.

## API
- Documented via drf-spectacular; `docs/api/openapi.yaml` is the committed contract and feeds
  client types. Regenerate it in the same commit as any API change; do not change the contract
  without a contract issue (the client is being built in parallel against it).
- Money as integers (toman). Datetimes in UTC ISO format. Pagination, sorting and filtering
  are server-side.
- Errors use one standard shape with a Persian user message plus a machine code.

## Data and search
- Soft delete = `archived` flag; never physically delete rows that have history.
- Persian normalisation for search (Arabic yeh/kaf, half-space, Persian and Latin digits);
  keep a normalised search column and use FTS5 for prefix search.
- Day bucketing for charts uses the Asia/Tehran time zone.
- Images: validate type and size, resize, create thumbnails; store on local disk (no S3).

## Testing
- pytest. Guard tests for BR-01..BR-06 exist before any feature work and must stay green.
- Add a test per acceptance item you implement, named with its AC ID.
- Test concurrency for stock (two writes at once), atomic rollback, idempotency, and
  permission denial (403) for staff.

## Commands
TODO: fill in after the scaffold exists (migrate, run, test, lint, format, backup,
health-check, reset-password, seed). Do not invent them.

## Do not
- Add Redis, Celery, Docker requirements, or any external network call.
- Edit migrations by hand or change the database outside Django migrations.
- Put logic in views, serializers, signals or the admin.
