# 14 — Initial import

> Part of the Warehouse PRD v1.1. The shop's current stock is a Word file; import quality decides initial data quality.

| ID | Requirement | Priority |
|---|---|---|
| FR-IMP-01 | Import from Excel or CSV using a downloadable template | Must |
| FR-IMP-02 | Extract data from the existing Word file into an editable intermediate table (final structure decided after seeing the file) | Must |
| FR-IMP-03 | Preview (dry run): valid rows, warnings (possible duplicates), errors; fix before commit | Must |
| FR-IMP-04 | Column mapping; auto-create unknown categories, attributes and values after user confirmation | Must |
| FR-IMP-05 | Record each variant's stock as an "opening stock" movement; the whole import can be reversed at once | Must |
| FR-IMP-06 | Saveable import result report | Should |

Normalise Persian text on import (Arabic yeh/kaf, half-spaces, digits) so duplicates are detected correctly.
