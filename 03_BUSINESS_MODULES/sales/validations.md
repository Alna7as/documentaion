# Sales — Validations / Edge Cases

Observed/expected validations (PARTIALLY VERIFIED):
- Login/permission required.
- Product/qty/price required for lines.
- Stock availability checks (inventory-dependent).
- Customer credit limit validation helper exists (`customer_validate_credit_limit`). 
- Batch/expiry selection/FEFO-related constraints may apply.
- Prevent negative/invalid totals (needs line-level confirmation).

Edge cases to confirm:
- Selling more than available qty.
- Expired batch selection.
- Concurrent invoice numbering (`next_table_id` race).
- Partial payment / due (`Baky`) handling.
- Return after sale impacts.
