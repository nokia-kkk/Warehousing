# 50 — Phasing and risks

> Part of the Warehouse PRD v1.1. Estimates are rough, for one person, and become precise after phase 0. Every phase ends with something runnable.

## 14. Phases
| Phase | Content | Time |
|---|---|---|
| 0 — Skeleton | repo, CI, Django + Vite, serve frontend from Django, run script, local font, login, Persian PDF sample on the shop computer, design of the 4 key screens, **GLOSSARY, initial ADRs, root and sub CLAUDE.md files, guard tests, dev proxy, OpenAPI export and type generation, MSW setup, and one walking-skeleton endpoint working end to end (server + client)** | 1 week |
| 1 — Core | categories, attributes and templates, products and variant matrix, StockService with tests, quick entry and exit, reversal, thresholds and alerts, search and filters, backup, **suppliers, recovery codes, permission matrix** | 3 weeks |
| 2 — Import and batch | Word/Excel import, batch grid. **After this phase, 2 weeks of parallel use in the shop begin.** | 1-2 weeks |
| 3 — Invoice and print | delivery invoice, A4 template, PDF, history, cancellation | 1-2 weeks |
| 4 — Dashboard and reports | cards, donut, line chart, printable reports, management summary | 2 weeks |
| 5 — Polish and release | Quality Bar review, zip package, README, guide, seed data, screenshots, licence | 1-2 weeks |
| Later | staff roles UI refinements, in-shop stock, Telegram bot, barcode, purchase orders | — |

## 15. Risks and mitigation
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Messy Word file | high | medium | see a sample early; extract into an editable intermediate table; dry run |
| Complexity of variant matrix and batch grid | high | high | design early; prototype in phase 0 and 1; test in isolation |
| Persian print and PDF on Windows | medium | high | sample in phase 0 on the shop computer |
| Data loss | medium | high | WAL, backup to a second disk, tested restore, UPS |
| Scope creep | high | medium | only Must in v1; every addition removes an equal item |
| Generic-looking UI | medium | medium | early design of 4 screens, tokens, review against `20-ux-ui.md` section 9.2 |
| Wrong stock from data-entry mistakes | medium | high | validation, undo, reversal, 2 weeks parallel use |
| Data leak in the public repo | low | high | `.gitignore`, secret scan before commit, only fake data in the repo |
| Dependency incompatibility | medium | low | pin versions; zip includes dependencies |
| Single-developer time limit | high | medium | each phase delivers something usable |
