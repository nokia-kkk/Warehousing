# 16 — Suppliers

> Part of the Warehouse PRD v1.1. Suppliers are a separate table (not free text).

| ID | Requirement | Priority |
|---|---|---|
| FR-SUP-01 | Create, edit and archive a supplier: name (unique), phone, note | Must |
| FR-SUP-02 | Choose a supplier on "purchase" entries and on "return to supplier" exits (optional for entries, mandatory for returns) | Must |
| FR-SUP-03 | Quick-create a supplier from inside the movement form | Should |
| FR-SUP-04 | Filter movements by supplier and a "purchases and returns per supplier" report | Should |
| FR-SUP-05 | A supplier with history is never deleted, only archived | Must |

Data-model change: `supplier` table; `stock_movement.supplier_id` (nullable) replaces the free-text counterparty. New page: `/suppliers`. Permissions: see matrix in `15-auth-and-system.md`.
