# 01 — Business rules

> Part of the Warehouse PRD v1.1. Index: `README.md`.

## 5.1 Glossary
| Term | Meaning |
|---|---|
| Product | General item model, e.g. "Nike Air running shoe" |
| Variant | A concrete combination of a product, e.g. "black, size 42". Stock and price live on the variant |
| Variant-axis attribute | A list attribute that creates variants (size, colour) |
| Movement | One record of a stock change; immutable |
| Reversal | A counter-movement that corrects a wrong movement |

## 5.2 Movement types
| Type | Reasons | Price recorded? |
|---|---|---|
| Entry | purchase / new arrival, opening stock, return from shop (suggested) | purchase price snapshot recorded |
| Exit | delivery to shop (only through an invoice), direct sale (quick), return to supplier | only in the invoice; direct sale has no price |
| Adjustment | increase or decrease with a reason (wrong entry, damage or loss, discrepancy) | no |
| Reversal | undo one movement or one invoice | n/a |

## 5.3 Rules
| ID | Rule |
|---|---|
| BR-01 | A variant's stock changes only by recording a movement. There is no direct edit of the stock number. |
| BR-02 | Every movement has: variant, type, reason, quantity, user, recorded-at, occurred-on (past allowed, future forbidden), optional note. |
| BR-03 | Movements are never edited or deleted. A mistake is corrected with a "reversal" (counter-movement + reason). |
| BR-04 | Stock never goes negative. An exit larger than stock is rejected with a clear message. |
| BR-05 | Delivery to the shop happens only through an invoice. Stock leaves on "confirm", atomically (all lines or none). |
| BR-06 | A confirmed invoice is not editable. Cancelling it reverses all lines. |
| BR-07 | Every variant has an automatic, unique, immutable internal code. The "original code" (the item's own code) is optional and unique when present. |
| BR-08 | Each variant has one purchase price and one sale price (toman, integer). A product-level default is defined and copied to variants. Invoice prices are snapshotted at confirmation and never change afterwards. |
| BR-09 | The alert threshold has a global default and can be overridden per variant. Status: Out of stock (تمام‌شده) = 0; Low stock (کم‌موجود) = 1..threshold; In stock (موجود) otherwise. |
| BR-10 | A product, category or supplier with history is never deleted, only archived. |
| BR-11 | Stock value = quantity x purchase price. Potential profit = (sale price - purchase price) x quantity. Because direct sales are recorded without price, "realised sales profit" is not calculated. |
| BR-12 | Opening stock (from import) is shown separately from purchases in the monthly movement report. |
