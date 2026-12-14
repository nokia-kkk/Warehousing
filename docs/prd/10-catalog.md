# 10 — Catalog: categories, attributes, products, variants

> Part of the Warehouse PRD v1.1. Priorities: **Must** required for v1, **Should** important but deferrable, **Could** if time allows.

## 7.1 Categories and attributes
| ID | Requirement | Priority |
|---|---|---|
| FR-CAT-01 | Create, edit and archive a tree of categories (parent/child, unlimited depth, custom order) | Must |
| FR-ATT-01 | Define custom attributes: name, type (list, text, number, yes/no), unit, and whether it is "variant-axis" | Must |
| FR-ATT-02 | List attributes have ordered values (for colour: a swatch) | Must |
| FR-ATT-03 | Attach attributes to categories; subcategories inherit from the parent by default and can add or remove | Must |
| FR-ATT-04 | Ready-made templates on first run: letter sizes, numeric sizes, common colours, gender (men/women/kids). All editable and deletable | Must |
| FR-ATT-05 | Quick-create an attribute or value while creating a product, without leaving the form | Should |
| FR-ATT-06 | Merge two duplicate values (e.g. two spellings of "black") without breaking stock | Could |
| FR-CAT-02 | Icon or colour for a category | Could |

## 7.2 Products and variants
| ID | Requirement | Priority |
|---|---|---|
| FR-PRD-01 | Create a product: name, category, brand, description, main image, original code (optional), default prices | Must |
| FR-PRD-02 | Auto-generate variants from selected values (size x colour matrix) and edit price and opening stock in a grid | Must |
| FR-PRD-03 | A product with no variant-axis attribute automatically gets one default variant | Must |
| FR-PRD-04 | Add or deactivate a variant after creation without losing history | Must |
| FR-PRD-05 | Automatic unique internal code per variant; optional original code; duplicate prevention | Must |
| FR-PRD-06 | Main image: pick a file or drag and drop; server-side resize and thumbnail; default placeholder image when absent | Must |
| FR-PRD-07 | Copy a product to enter similar items quickly | Should |
| FR-PRD-08 | Bulk edit several products (price, category, alert threshold) | Should |
| FR-PRD-09 | Free-form tags (new, discount, ...) | Could |

Non-axis attributes (text, number, yes/no) are stored in the product's `specs`; axis attributes are list type and create variants. Rules: `01-business-rules.md`. Schema: `31-data-model.md`.
