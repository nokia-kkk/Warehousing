# 11 — Stock movements and alerts

> Part of the Warehouse PRD v1.1. Rules: `01-business-rules.md` (BR-01..BR-06, BR-09).

## 7.3 Stock movements
| ID | Requirement | Priority |
|---|---|---|
| FR-STK-01 | Quick entry: search variant, quantity, reason, save; fully by keyboard | Must |
| FR-STK-02 | Quick exit (direct sale, return to supplier) without price; supplier per FR-SUP-02; optional free-text note | Must |
| FR-STK-03 | Batch entry and exit: spreadsheet-like grid, add rows by search, paste from Excel, per-row validation, preview, atomic save | Must |
| FR-STK-04 | Manual adjustment (increase or decrease) with a mandatory reason | Must |
| FR-STK-05 | Reverse a movement (manager only) with a reason; a counter-movement is created | Must |
| FR-STK-06 | Movement history per variant on the product page | Must |
| FR-STK-07 | Movements page: full table, filters, Excel export | Must |
| FR-STK-08 | Prevent duplicate recording (double click or form resubmit) | Must |
| FR-STK-09 | Each batch save gets a group id so the whole batch can be reversed at once | Should |
| FR-STK-10 | 10-second "undo" after saving | Should |

## 7.5 Low-stock alerts
| ID | Requirement | Priority |
|---|---|---|
| FR-NTF-01 | Compute each variant's status: Out of stock, Low stock, In stock (rule BR-09) | Must |
| FR-NTF-02 | Bell icon in the header and a dashboard card; "Out of stock" ranks above "Low stock" | Must |
| FR-NTF-03 | Global threshold in settings, per-variant override (also in bulk edit) | Must |
| FR-NTF-04 | "Needs purchase" page with filters and printable export | Must |
| FR-NTF-05 | "Seen" button to temporarily hide an alert until the next status change | Should |
| FR-NTF-06 | Optional "target stock" field; suggested purchase quantity = target - current | Should |
