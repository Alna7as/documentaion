# Returns — Features
| Feature ID | Name | Entry point | Status |
|---|---|---|---|
| F-RET-001 | Returns hub | `pages/returns.php` | VERIFIED |
| F-RET-002 | Sales return management | `pages/returns-manage-sales.php` | VERIFIED |
| F-RET-003 | Purchase return management | `pages/returns-manage-purchases.php` | VERIFIED |
| F-RET-004 | Load source invoice for return | `pages/returns-invoice-load.php` | VERIFIED |
| F-RET-005 | Sales/purchase return reports | `pages/returns-report-sales.php`, `pages/returns-report-purchases.php` | VERIFIED |
| F-RET-006 | Return printing/template | `includes/returns_invoice_print_block.php` (if present by pattern), `app/Templates/ReturnInvoice.php` | PARTIALLY VERIFIED |

Core helper: `includes/returns_helpers.php`. Accounting: `accounting_post_sales_return`, `accounting_post_purchase_return`.
