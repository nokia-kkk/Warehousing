# 17 — Search and filters

> Part of the Warehouse PRD v1.1.

Text search and filters are shared by all lists. Active filters appear as removable chips above the table (single or clear-all). Filters are kept in the URL and survive returning from a detail page; frequently used filters can be saved.

## 8.1 Products and variants list
| Filter | Details |
|---|---|
| Free text | name, internal code, original code, brand; Persian normalisation (Arabic yeh/kaf, half-space, Persian and Latin digits) and highlighted matches |
| Stock status | all, in stock, low stock, out of stock |
| Quantity range | from ... to ... |
| Price range | sale price and purchase price, separately |
| Category | including subcategories |
| Attributes | each variant-axis attribute (size, colour, gender...) multi-select; OR between values of one attribute, AND between attributes |
| Brand | multi-select |
| State | active or archived |
| Image | has image or no image |
| Last movement | date range (find stagnant stock) |
| Created | Jalali date range |
| Sort | name, stock, price, last movement, created (asc and desc) |

## 8.2 Movements and invoices
| List | Filters |
|---|---|
| Movements | Jalali date range, type (entry, exit, adjustment, reversal), reason, user, product or variant, category, supplier, invoice, show or hide reversed movements |
| Invoices | date range, status (draft, confirmed, cancelled), number, search by contained item |
