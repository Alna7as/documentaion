# Report Calculations

## Verified calculation helpers
- `get_days_until_expiry()` — day difference between today and expiry date.
- `get_product_expiry_status()` — status/label/badge based on days remaining.
- `accounting_round_money()` — monetary rounding.

## Report-level calculations (NEEDS_MANUAL_REVIEW for exact formulas)
- Sales net/profit = sales totals minus cost/discount/tax adjustments (see sales-profit report).
- Stock on hand = stored qty in `Products_Qty` +/- movements.
- Customer due = sales due minus payments.
- Supplier due = purchase due minus payments.
- Treasury balance = opening + in - out +/- transfers.

All formulas should be extracted line-by-line from report pages during rebuild-spec finalization.
