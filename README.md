# Vilocore AI — SQL Data Audit & Reconciliation

Server-side SQL data engineering, deduplication, and ledger reconciliation landing page built on top of the Vilocore AI visual system (animations, layout, and section structure preserved).

## What It Covers
- **Deduplication & Quarantine:** Deterministic `ROW_NUMBER()` rules (`tx_code`, `updated_at DESC, row_id DESC`) with `NULL`-safe sorting (`CASE WHEN amount IS NULL THEN 1 ELSE 0 END`).
- **Window Audit & Flags:** Paid-only ranking (`CASE WHEN status = 'paid' THEN ... END`), department totals/counts, and flags (`MISSING_AMOUNT`, `NON_PAID_EXCEPTION`, `TOP_PAID`, `STANDARD_PAID`).
- **3-CTE Architecture:** Clean multi-step T-SQL queries with zero unnecessary `JOIN`s in final `SELECT` outputs.
- **Interactive Hero Globe:** Replaces the legacy workflow card with a lightweight tech globe featuring 4 clickable regional nodes and animated arcs that jump to regional/section views.

## Plans & Pricing (Editable Placeholders)
- **Audit Sprint:** One-time deduplication and reconciliation review on a scoped export or table.
- **Ledger Pipeline:** 3-CTE T-SQL query pack, exception rules, and validation checks for SQL Server / SSMS.
- **Retainer:** Ongoing schema/reconciliation maintenance and monthly audit sign-offs.

## Related Proof
- SQL lab queries and reconciliation notes: `sql-audit-analytics-lab` (`sql/day08_window_functions_1/02_dept_reconciliation_cte.sql`).

## Local / Cloud Usage
- Single-file HTML landing page; open directly in a browser or host on Vercel / GitHub Pages.
- Update the 4 regional anchor IDs (`#region-...`) and pricing/currency placeholders before publishing.
