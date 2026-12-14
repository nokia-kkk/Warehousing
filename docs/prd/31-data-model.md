# 31 — Data model (logical)

> Part of the Warehouse PRD v1.1 (includes the supplier change).

| Table | Key fields | Rules |
|---|---|---|
| category | name, parent (optional), order, archived, icon/colour | simple tree via parent; no physical delete |
| attribute | name, type (list/text/number/boolean), unit, is variant-axis | |
| attribute_option | attribute, label, order, colour | for list attributes |
| category_attribute | category, attribute, required?, order | inheritance from parent at application level |
| product | name, category, brand, description, main image, original code, default prices, specs (JSON for non-axis attributes), archived | |
| variant | product, internal code (unique, immutable), original code (unique, optional), purchase price, sale price, stock (stored), alert threshold (optional), target stock (optional), archived | `CHECK (stock >= 0)` |
| variant_option | variant, attribute, option | unique on (variant, attribute); prevent two variants of one product with the same combination |
| supplier | name (unique), phone, note, archived | never physically deleted |
| stock_movement | variant, type, reason, quantity (signed), unit price snapshot, occurred-on, recorded-at, user, note, supplier (optional), invoice (optional), group id, reversed movement (for reversals, unique), submit idempotency key | append-only; `CHECK` that the quantity sign matches the type |
| invoice | number (unique), status, dates, user, cancel reason, total | |
| invoice_item | invoice, variant, quantity, unit price and item name (snapshot), line total | old printouts never change when prices or names change |
| import_batch | source file, user, status, summary | allows whole-import reversal |
| app_setting | key, value | shop name and logo, threshold, digits, invoice number format |
| audit_log | user, action, entity, changes (JSON without secrets), IP, time | |
| alert_ack | variant, status at acknowledgement, time | for "seen" |
| recovery_code | user, code hash, used-at | 8 one-time codes per manager (FR-AUT-07) |

## Stock integrity rules
1. Stored stock is updated only inside `StockService`, in the same transaction that inserts the movement. No database trigger updates it, so it is never counted twice.
2. Write transactions in SQLite run in IMMEDIATE mode so two concurrent writes cannot make stock negative or wrong (verify the exact Django option name for the chosen version).
3. Changing or deleting a movement is forbidden in the application layer and also blocked by a database trigger.
4. A health-check command compares stored stock with the sum of movements and reports mismatches (FR-SYS-05).
5. Required indexes: movement (variant, occurred-on), (occurred-on), (type, occurred-on), (user, occurred-on); variant (product); product (category).
6. Search uses a Persian-normalised text column and FTS5 for fast prefix search.
