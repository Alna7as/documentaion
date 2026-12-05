# Sales — Business Rules (Observed)

- Access controlled by sale permissions (`Sale`, `SaleReport`, `SaleRb7h`, etc.) via sidebar/guards. **VERIFIED**.
- Invoice uses manual/managed IDs (`next_table_id` for some entities; Sales ID handling in page). **PARTIALLY VERIFIED**.
- Sales affect inventory (stock deduction) and may use batch/expiry allocation. **VERIFIED by module deps** (details in batch/stock helpers).
- Sales can affect customer balances/credit (`Baky`/credit limit helpers). **VERIFIED by helper presence**.
- Sales posting to accounting exists via `accounting_post_sales_invoice()`. **VERIFIED**.
- Invoice printing uses print block/template and Dompdf. **VERIFIED**.

> Line-level pricing/tax/discount formulas require extraction from `pages/sales.php` (large inline script) — NEEDS_MANUAL_REVIEW.
