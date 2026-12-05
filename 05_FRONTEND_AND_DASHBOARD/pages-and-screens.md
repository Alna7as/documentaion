# Pages and Screens (Inventory)

## Root screens
- `index.php` — public landing/marketing (large).
- `login.php` — login.
- `logout.php` — logout.
- `dashboard.php` — authenticated dashboard.
- `404.php` — not found.

## Module pages (`pages/`, 74 files)
- Accounting: `accounting-journal.php`, `accounting-journal-book.php`, `accounting-journal-ledger.php`, `accounting-source.php`
- Products/Inventory: `product-add.php`, `product-export.php`, `product-groups.php`, `product-import.php`, `products-expiry-management.php`, `products-list.php`, `units.php`, `barcode-print.php`, `batches-report.php`, `warehouses.php`, `warehouse-add.php`, `warehouse-inventory.php`, `warehouse-transfer.php`, `warehouse-transfer-report.php`, `warehouse-damaged-out.php`, `warehouse-damaged-report.php`, `warehouse-low-stock.php`
- Sales: `sales.php`, `sales-manage.php`, `sales-report.php`, `sales-profit-report.php`, `sales-product-lookup.php`, `sales-invoice-data.php`, `sales-invoice-print.php`
- Purchases: `purchases.php`, `purchases-manage.php`, `purchases-report.php`, `purchases-product-lookup.php`
- Returns: `returns.php`, `returns-manage-sales.php`, `returns-manage-purchases.php`, `returns-invoice-load.php`, `returns-report-sales.php`, `returns-report-purchases.php`
- Customers: `customers.php`, `customers-data.php`, `customers-credit.php`, `customers-report.php`
- Suppliers: `suppliers.php`, `suppliers-data.php`, `suppliers-credit.php`, `suppliers-report.php`
- Treasury: `treasury.php`, `treasury-vault-add.php`, `treasury-balances.php`, `treasury-deposit.php`, `treasury-withdraw.php`, `treasury-transfer.php`, `treasury-reports.php`
- Expenses: `expenses.php`, `expenses-manage.php`, `expenses-types.php`, `expenses-vouchers.php`, `expenses-vouchers-report.php`, `expenses-tax-declaration.php`
- HR: `employees.php`, `employees-new.php`, `employees-advances.php`, `employees-withdrawals.php`, `employees-withdraw-products.php`, `employees-salary.php`, `employees-reports.php`
- Settings/Users: `settings.php`, `site-settings.php`, `user-permissions.php`, `profile.php`
- QZ/Printing: `qz-get-certificate.php`, `qz-sign-message.php`
- Misc: `store-logo.php`, `desktop.ini` (non-page artifact)

## Note
Each page should be audited for `require_perm` consistency (manual follow-up).
