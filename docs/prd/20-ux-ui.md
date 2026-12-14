# 20 — UX and visual design

> Part of the Warehouse PRD v1.1.

## 9.1 Visual direction
- **Equal light and dark themes:** each is designed and reviewed separately (dark is not an inverted light); default follows the system.
- **Warm neutral base** (charcoal and stone greys) with **one low-saturation accent**; the exact colour is chosen and approved in the design step.
- **Colour only for meaning:** red = out of stock, amber = low stock, green = success. No other decorative colours.
- **Dashboard-like but calm:** tables are the heart of the app; high information density with orderly spacing, not clutter.
- **Charts:** muted colours, direct labels on data, no exaggerated animation.

## 9.2 What must NOT appear (avoid the generic look)
Purple or blue gradients; large cards with heavy shadows and very round corners; colourful icons or emoji; glassmorphism; welcome or hero pages; filler text; the same "three cards in a row" layout everywhere; the same shadow on everything.

## 9.3 Detail principles
- Hierarchy through weight, size and spacing, not colour and shadow; thin separators.
- Tabular (equal-width) digits in tables with proper alignment; amounts with thousands separators and the word "toman".
- One icon family with constant stroke width.
- Interaction feedback under 150 ms; loading via skeletons, not big spinners.
- Each empty state explains what to do and has an action button.
- Global search and commands with **Ctrl+K**; keyboard shortcuts for entry, exit and invoice.
- Clear focus ring; at least WCAG AA contrast in both themes.

## 9.4 Main pages
| Route | Page | Note |
|---|---|---|
| /login | Login | username, password, "remember me" |
| / | Dashboard | cards, donut, line chart, alerts |
| /products | Products | table with filters, selectable columns, thumbnails |
| /products/new, /products/:id | Create and detail | tabs: info, variants (matrix), movements, invoices |
| /stock/entry | Quick entry and exit | keyboard form |
| /stock/batch | Batch entry and exit | Excel-like grid with paste |
| /movements | Movements | full table and filters |
| /invoices, /invoices/new | Invoices | list, create, print preview |
| /reports | Reports | management summary and printable reports |
| /alerts | Needs purchase | alerts and purchase suggestions |
| /categories, /attributes | Categories and attributes | tree and value management |
| /suppliers | Suppliers | list and edit |
| /import | Import | steps: file, mapping, preview, commit |
| /settings | Settings | shop, threshold, appearance, backup, users |

## 9.5 Reference quick-entry flow
1) focus on search; 2) type part of a name or code; 3) pick with Enter; 4) quantity; 5) Enter to save and start the next. The chosen variant shows its image, current stock and status to reduce mistakes. Errors appear in the same row, in plain Persian.

## 9.6 Localisation
- Vazirmatn font bundled locally (no CDN).
- Persian or Latin digits via one setting; default Persian.
- Jalali calendar everywhere; store Gregorian (UTC), display Jalali in the Asia/Tehran zone.
- Amounts in toman, integer, with thousands separators.
- Persian search normalisation (Arabic yeh/kaf, half-space, digits).

## 9.7 Design process
Before coding, design four key screens in a design tool, in both themes: **1) dashboard, 2) product creation with the variant matrix, 3) batch entry, 4) A4 delivery slip.** What is settled in these four defines the design tokens (colour, spacing, type); all other pages are built from them.
