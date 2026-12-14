# 02 — Quality bar and non-functional requirements

> Part of the Warehouse PRD v1.1. Index: `README.md`.

## 6. Definition of "professional" (Quality Bar)
Acceptance checklist, not aspiration. Each item must be verifiable before releasing v1.
- **Data:** no path to negative stock, duplicate submit, or a lost movement; service-layer tests for stock rules with at least 90% coverage.
- **All states:** every page has designed empty, loading (skeleton), error and success states.
- **Messages:** errors in plain Persian with a remedy ("stock is 3, 5 requested"), never technical codes.
- **Keyboard:** all daily tasks work without a mouse.
- **Persian typography:** half-spaces, digits and RTL reviewed in tables, forms and print.
- **Print:** every printable template is tested on real A4 paper.
- **Data safety:** backup restore has actually been tested at least once.
- **Performance:** the budget below is measured in CI.
- **Consistency:** only design tokens are used; ad-hoc colours or spacing are forbidden.
- **Security:** hashed passwords, CSRF, lockout after failed attempts, no keys or data in Git.
- **Delivery:** install from a single zip; README, user guide and Changelog.

## 10. Non-functional requirements
| Category | Criterion |
|---|---|
| Offline | All features work without internet; no request to a CDN or external service |
| Performance | lists under 200 ms; search under 300 ms; dashboard under 1 s; 200-row batch save under 3 s |
| Capacity | designed for 20,000 variants and 500,000 movements without visible slowdown |
| Data integrity | all stock operations transactional (atomic); SQLite in WAL mode; survives sudden power loss |
| Backup | automatic, to a separate disk; restore tested; periodic health check |
| Security | hashed passwords, HttpOnly session, CSRF, login rate limit, upload validation (type and size), no secrets in the repo |
| Accessibility | AA contrast, full keyboard navigation, labels on form controls |
| Compatibility | latest Chrome, Edge, Firefox; the shop computer's OS must be confirmed (`60-open-questions.md`) |
| Print | A4 template with safe margins; correct Persian and RTL in print and PDF |
| Maintainability | automated tests, lint, semantic versioning, Changelog |
