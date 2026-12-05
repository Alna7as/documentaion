# Sales Methods (Module Map)

## Primary files
- `pages/sales.php`, `pages/sales-manage.php`, `pages/sales-report.php`, `pages/sales-profit-report.php`, `pages/sales-product-lookup.php`, `pages/sales-invoice-data.php`, `pages/sales-invoice-print.php`
- `includes/sales_invoice_print_block.php`, `includes/sales_hub_nav.php`
- `app/Templates/SalesInvoice.php`, `app/Services/PdfService.php`
- Helpers used: `includes/app_helpers.php`, `includes/accounting_journal.php`, `includes/stock_movements.php`, `includes/batch_helpers.php`, `includes/customer_money_payment_log.php`

## Named methods/functions involved
- SalesInvoice: `__construct`, `renderHtml`, `stream`
- PdfService: `__construct`, `createDompdf`, `stream`, `output`
- Accounting: `accounting_post_sales_invoice`, `accounting_pick_sales_invoice_accounts`, `accounting_create_journal`, `accounting_get_account_id`, `accounting_round_money`
- Helpers: `next_table_id`, `customer_get_credit_summary`, `customer_validate_credit_limit`, `get_product_expiry_status*`

## Inline logic
Sales pages contain substantial inline SQL/HTML/JS not wrapped as named functions. NEEDS_MANUAL_REVIEW for line-level catalog.
