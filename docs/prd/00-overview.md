# 00 — Overview

> Part of the Warehouse PRD v1.1. Index: `README.md`.

## 1. Product summary

### 1.1 Problem
Stock for a sports equipment and apparel shop is kept in a Word file. Finding an item, knowing real stock, preparing delivery slips for the shop, and producing reports for the shop manager are manual, slow and error-prone. Internet access is unreliable, so the tool must run on the shop's own computer without internet.

### 1.2 Goal
A Persian, offline, professional-grade application that shows at any moment exactly how much of each item (with size and colour) is in the warehouse; records every stock change as "who, when, why"; and produces the shop manager's reports in one click, ready to print on A4.

### 1.3 Success metrics
| Metric | Target |
|---|---|
| Record a typical stock entry or exit | under 20 seconds |
| Find an item by search | result under 300 ms |
| Create and print a 5-line delivery slip | under 1 minute |
| Produce the management summary | 1 click |
| Stock accuracy after 2 weeks of parallel use | under 2% of items differ |
| Data loss | zero (automatic backup, restore tested) |

### 1.4 Secondary goal
A portfolio piece: open source, clean, tested, documented. The source is public, but real shop data never enters the repository.

## 2. Product principles
1. **Offline-first.** No part of the app needs internet to work (fonts, libraries, docs are all local).
2. **The movement ledger is the source of truth.** Stock changes only by recording a movement; every movement is traceable.
3. **Fast data entry.** Daily work (entry, exit, search) is done by keyboard, without extra pages.
4. **Simple today, extensible tomorrow.** API-first design and permission-based roles, so adding a warehouse clerk, a Telegram bot or shop management later needs no rewrite.
5. **Professional in the details.** The practical definition is in `02-quality-and-nfr.md`.

## 3. Users and roles
| Role | Status | Access |
|---|---|---|
| Manager (owner) | now | everything |
| Staff (warehouse clerk) | future | records movements and invoices, edits products, adjusts stock; **cannot archive**, cannot change settings; sees purchase price only if allowed |
| Shop manager | report consumer | not a system user; receives printed or PDF reports |
| Telegram bot | future, optional | via the API; needs internet; not part of the core |

Full permission matrix: `15-auth-and-system.md`.

## 4. Scope
**In scope (v1):** custom categories and attributes; products and variants; stock movements (entry, exit, adjustment, reversal); spreadsheet-style batch entry; advanced search and filters; low-stock alerts; suppliers; delivery invoices to the shop; dashboard and printable reports; import from Word/Excel; password login with recovery; backup and restore.

**Out of scope (future):** in-shop inventory and shop management; multiple delivery destinations; Telegram bot and remote access; barcode; purchase orders; accounting; online sales; periodic stocktake (for now only manual adjustment).
