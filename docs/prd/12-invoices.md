# 12 — Delivery invoices (warehouse to shop)

> Part of the Warehouse PRD v1.1. Rules: BR-05, BR-06, BR-08 in `01-business-rules.md`.

There is one fixed destination (the shop); its name, logo, address and phone are stored once in settings and printed in the invoice header.

| ID | Requirement | Priority |
|---|---|---|
| FR-INV-01 | Create an invoice: choose variants by search or from the product list (checkboxes), quantities; save as draft | Must |
| FR-INV-02 | Confirm invoice: atomic exit of all lines; on insufficient stock, list the problem lines | Must |
| FR-INV-03 | Automatic sequential number (format: see `60-open-questions.md`) | Must |
| FR-INV-04 | A4 print template: shop header (name, logo), number, Jalali date, table (row, code, name, size/colour, quantity, unit price, line total), grand total, signature boxes for deliverer and receiver | Must |
| FR-INV-05 | PDF export using the same print template | Must |
| FR-INV-06 | Option to show or hide prices on the slip | Should |
| FR-INV-07 | Cancel a confirmed invoice with a reason; stock is restored through reversals | Must |
| FR-INV-08 | Invoice history with search, filters, re-print and re-download | Must |
| FR-INV-09 | Create a new invoice from a previous one | Could |

Statuses: draft, confirmed, cancelled. Confirmed invoices store snapshots of name, variant label and prices, so old printouts never change.
