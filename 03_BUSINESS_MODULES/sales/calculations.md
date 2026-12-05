# Sales — Calculations

KNOWN calculation points (VERIFIED by code areas): totals, tax, due (`Baky`), profit (`Sales_Rb7h`/profit report), customer credit remaining.

Specific formulas are implemented inline in `pages/sales.php` and report pages. **NEEDS_MANUAL_REVIEW** for exact formula extraction (discount order, tax base, rounding).

Accounting posting formulas (VERIFIED in `includes/accounting_journal.php`): sales revenue net, output tax, COGS/inventory decrease, AR/cash settlement based on invoice data.
