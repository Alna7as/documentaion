# Sales — Features

| Feature ID | Name | Entry point | Status | Notes |
|---|---|---|---|---|
| F-SALES-001 | Create/manage sales invoice | `pages/sales.php` | VERIFIED (exists, large inline logic) | Core POS/invoice creation; interacts with stock/batches/customers. |
| F-SALES-002 | Sales invoice data/API-like page | `pages/sales-invoice-data.php` | VERIFIED | Data/print support. |
| F-SALES-003 | Sales invoice print | `pages/sales-invoice-print.php`, `includes/sales_invoice_print_block.php`, `app/Templates/SalesInvoice.php` | VERIFIED | HTML/PDF print path. |
| F-SALES-004 | Sales management/list | `pages/sales-manage.php` | VERIFIED | Manage existing sales. |
| F-SALES-005 | Sales report | `pages/sales-report.php` | VERIFIED | Reporting/filtering. |
| F-SALES-006 | Sales profit report | `pages/sales-profit-report.php` | VERIFIED | Profit/RB7H. |
| F-SALES-007 | Sales product lookup | `pages/sales-product-lookup.php` | VERIFIED | Product search/lookup. |

## Key tables
`Sales`, `Sales_Detalis`, `Sales_Rb7h`, `Products`, `Products_Qty`, `Customers`, `Stock_Movements`, `OrderPrintData` (usage PARTIALLY VERIFIED).
