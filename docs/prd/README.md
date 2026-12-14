# Warehouse PRD v1.1 — index

Persian-UI, offline-first warehouse management app for one shop. Requirements are split so an agent reads only what its task needs. IDs (FR-*, BR-*, AC-*) are stable; reference them in issues and tests.

| File | Contains | Read when |
|---|---|---|
| 00-overview.md | problem, goals, metrics, principles, roles, scope | always (first) |
| 01-business-rules.md | glossary, movement types, BR-01..BR-12 | any stock, price or invoice work |
| 02-quality-and-nfr.md | Quality Bar, performance, security | before finishing any task |
| 10-catalog.md | categories, attributes, products, variants | catalog work |
| 11-stock-and-alerts.md | movements, reversal, batch entry, alerts | stock work |
| 12-invoices.md | delivery invoices and printing | invoice work |
| 13-reports.md | dashboard and reports | reporting work |
| 14-import.md | Word/Excel import | import work |
| 15-auth-and-system.md | login, recovery, permission matrix, backup, settings | auth, roles, system |
| 16-suppliers.md | suppliers | supplier work |
| 17-search-filters.md | search and filters | list screens |
| 20-ux-ui.md | visual direction, pages, localisation | any UI work |
| 30-architecture.md | stack, architecture and code standards | structure, new code |
| 31-data-model.md | tables and integrity rules | schema, migrations |
| 40-acceptance.md | AC-01..AC-25 | writing tests |
| 50-plan-and-risks.md | phases and risks | planning issues |
| 60-open-questions.md | undecided items | before assuming anything |
| CHANGELOG.md | version history | rarely |

Priority labels: Must, Should, Could.
