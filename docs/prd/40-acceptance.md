# 40 — Acceptance criteria

> Part of the Warehouse PRD v1.1. AC-23 to AC-25 were added in v1.1.

| ID | Scenario | Success criterion |
|---|---|---|
| AC-01 | First run | create the manager account, log in, and stay logged in after closing the browser with "remember me" |
| AC-02 | Shoe with sizes 39-45 and 3 colours | 21 variants with automatic internal codes; default price copied to all |
| AC-03 | Shorts with colour only | no size column is shown |
| AC-04 | Create a new category and attribute ("season") | no code change; the attribute appears in the product form of that category |
| AC-05 | Enter 10 units of a variant | an entry movement is recorded and stock becomes 10 |
| AC-06 | Direct sale of 3 units | exit movement without price; stock 7 |
| AC-07 | Exit of 8 from stock 7 | rejected with the message "stock is 7" |
| AC-08 | Double click on save | only one movement is recorded |
| AC-09 | Stock reaches the threshold or below | "low stock" in the bell and dashboard; at zero, red "out of stock" with top priority |
| AC-10 | Paste 50 rows from Excel with 2 bad rows | errors shown in preview; save only after fixing, atomically |
| AC-11 | 5-line invoice | on confirm, 5 exit movements referencing the invoice; A4 slip with correct Persian; identical PDF |
| AC-12 | Cancel a confirmed invoice | 5 reversals and stock restored; status "cancelled" |
| AC-13 | Reverse one wrong movement | counter-movement with a reason; both visible in history |
| AC-14 | Search "Nike shoe 42" (including Arabic yeh/kaf variants) | result under 300 ms with highlighting |
| AC-15 | Combined filter: category, size, low stock, price range | correct result with active chips |
| AC-16 | Dashboard | donut (quantity/value) and 30-day line chart with Jalali dates; totals equal the sum of movements |
| AC-17 | Management summary | one A4 page with values, potential profit, out-of-stock and low-stock, month movement |
| AC-18 | Backup and restore | closing the app writes a backup into the chosen folder; restoring on a clean machine returns the same data |
| AC-19 | No internet | everything works and no external request is made |
| AC-20 | Power cut during batch save | either all rows are saved or none |
| AC-21 | Import a sample Word file | preview, commit as "opening stock", and whole-import reversal |
| AC-22 | Switch theme | no flash or jump; persists after reopening |
| AC-23 | Lost password | a recovery code sets a new password; the code cannot be used twice; all old sessions are revoked; the event is logged |
| AC-24 | Staff user tries to archive a product (direct API call) | server returns 403; the UI hides the action |
| AC-25 | Return to supplier | supplier is mandatory; exit is recorded with the supplier; appears in the supplier filter |
