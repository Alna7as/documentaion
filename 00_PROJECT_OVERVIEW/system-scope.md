# System Scope

## In-scope (implemented/observed in code)

### Core business domains
- **Sales / POS:** invoice creation, manage, print/PDF, reports, profit report, product lookup, invoice data. (`pages/sales*.php`)
- **Purchases:** purchase invoice creation, manage, print/PDF, reports, product lookup. (`pages/purchases*.php`)
- **Returns:** sales/purchase returns, manage/report pages, invoice load. (`pages/returns*.php`)
- **Inventory/Warehouses:** store add/list, inventory, transfer, damaged out, low stock, transfer/damaged reports. (`pages/warehouse*.php`, `pages/warehouses.php`)
- **Products/Catalog:** add/list/edit-like flows (product-add, products-list), groups, units, expiry management, barcode printing, import/export. (`pages/product-*.php`, `pages/products-*.php`, `pages/units.php`, `pages/barcode-print.php`)
- **Customers:** master data, credit, reports, money/payment handling. (`pages/customers*.php`, `includes/customer_money_payment_log.php`)
- **Suppliers:** master data, credit, reports, money/payment handling. (`pages/suppliers*.php`, `includes/supplier_money_payment_log.php`)
- **Treasury/Bank/Cash:** vaults, balances, deposit/withdraw/transfer, reports. (`pages/treasury*.php`, `includes/treasury_helpers.php`)
- **Expenses/Taxes/Vouchers:** expense types, manage, vouchers (kabd/sarf), tax declaration, reports. (`pages/expenses*.php`)
- **HR/Payroll:** employees, advances (money), withdrawals/products, salary, reports, settlement helpers. (`pages/employees*.php`, `includes/employee_settlement_helper.php`)
- **Accounting:** chart of accounts (seeded in SQL), auto journal posting from source docs, journal/ledger/source screens. (`includes/accounting_journal.php`, `pages/accounting-*.php`)
- **Users/Permissions:** login/logout, per-column permission matrix in `User_*` tables. (`includes/auth.php`)
- **Dashboard/Reporting:** central dashboard + per-module reports. (`dashboard.php`, report pages)
- **AI assistant & insights:** chat endpoint + rule-based insights/notifications. (`app/Platform/AI/*`, `ajax/ai_chat.php`)
- **PWA/Desktop/Printing:** manifest/SW/offline, QZ Tray signing, desktop launcher. 

### Cross-cutting capabilities
- Session-based auth (`$_SESSION['user_id']`).
- Permission checks via `has_perm`/`require_perm` and sidebar disabling.
- Batch/expiry handling for products (`includes/batch_helpers.php`, `Products` expiry/batch columns).
- Stock movement logging (`includes/stock_movements.php`, `Stock_Movements` table).
- PDF generation for invoices (`dompdf`).
- Arabic RTL UI.

## Out-of-scope / not evidenced
- No public REST API layer with versioning/auth tokens (only internal AJAX endpoints). **VERIFIED by absence**.
- No payment gateway integration found (no Stripe/PayPal/etc. keys or SDK usage). **VERIFIED by search absence**.
- No email/SMS integration found in app code. **PARTIALLY VERIFIED**.
- No multi-tenant SaaS separation; single-company assumption. **INFERRED**.
- No automated test suite detected (no phpunit config/tests). **PARTIALLY VERIFIED**.

## Boundaries
- **System of record:** SQL Server DB `naseem_sales` (per config). 
- **Client boundary:** browser (RTL web UI) + optional Windows desktop launcher + optional QZ Tray local service.
- **External AI boundary:** HTTPS to configured AI endpoint (`openrouter.ai` in config).
