# Application Structure

## Root-level files
| Path | Role | Evidence |
|---|---|---|
| `bootstrap.php` | Central bootstrap; loads config/helpers/auth/autoload | VERIFIED |
| `config/config.php` | Session start, BASE_PATH/BASE_URL, loads DB config | VERIFIED |
| `config/database.php` | `db()` PDO sqlsrv connection singleton | VERIFIED |
| `config/ai.php` | AI provider/model config (contains secrets) | VERIFIED |
| `config/migrate_db.php` | DB migration script (schema adjustments) | VERIFIED (file present) |
| `config/create_insights_table.php` | Creates AI_Insights table | VERIFIED |
| `login.php` | Login screen/handler | VERIFIED |
| `logout.php` | Logout | VERIFIED |
| `dashboard.php` | Main dashboard | VERIFIED |
| `index.php` | Public landing page | VERIFIED |
| `404.php` | Error page | VERIFIED |
| `sql.sql` | SQL Server schema/data dump | VERIFIED |
| `manifest.json`, `sw.js`, `offline.html` | PWA assets | VERIFIED |
| `SellonaLauncher.cs` | Windows desktop launcher source | VERIFIED |
| `.htaccess`, `web.config` | Web server config | VERIFIED |
| `composer.json` / `vendor/` | PHP deps (dompdf) | VERIFIED |
| `temp.py` | Misc script (purpose unclear) | NEEDS_MANUAL_REVIEW |

## Directories
| Dir | Purpose | Notes |
|---|---|---|
| `pages/` | 74 business-module pages | Main app surface |
| `includes/` | shared layout + domain helpers | 29 files |
| `ajax/` | 5 JSON endpoints | AI, dashboard charts, notifications, insights actions, system status |
| `app/Platform/AI/` | AI gateway/providers/routing/prompts/tools/insights | most structured code |
| `app/Services/` | `PdfService` | dompdf wrapper |
| `app/Templates/` | invoice templates (Sales/Purchases/Return) | HTML+stream |
| `assets/` | css/fonts/images/js libs | frontend |
| `css/`, `js/` | additional frontend assets | small |
| `storage/keys/` | QZ Tray cert/private key material | SENSITIVE |
| `storage/logs/` | logs (php_errors, ai_debug) | may contain sensitive data |
| `SellonaDesktop/` | desktop build artifacts/source project | binaries present |
| `node_modules/` | JS dependencies | third-party, not audited |
| `vendor/` | PHP dependencies | third-party |

## Module-to-file mapping (high level)
- Sales: `pages/sales*.php`, `includes/sales_*`, `app/Templates/SalesInvoice.php`
- Purchases: `pages/purchases*.php`, `includes/purchases_*`, `app/Templates/PurchasesInvoice.php`
- Returns: `pages/returns*.php`, `includes/returns_*`, `app/Templates/ReturnInvoice.php`
- Inventory/Warehouses: `pages/warehouse*.php`, `pages/warehouses.php`, `includes/stock_movements.php`, `includes/batch_helpers.php`
- Products: `pages/product*.php`, `pages/products-*.php`, `pages/units.php`, `pages/barcode-print.php`
- Customers: `pages/customers*.php`, `includes/customer_money_payment_log.php`
- Suppliers: `pages/suppliers*.php`, `includes/supplier_money_payment_log.php`
- Treasury: `pages/treasury*.php`, `includes/treasury_helpers.php`
- Expenses: `pages/expenses*.php`, `includes/expenses_hub_nav.php`
- HR/Payroll: `pages/employees*.php`, `includes/employee_settlement_helper.php`
- Accounting: `pages/accounting-*.php`, `includes/accounting_journal.php`
- Auth/Users: `login.php`, `logout.php`, `includes/auth.php`, `pages/user-permissions.php`, `pages/profile.php`
- AI: `ajax/ai_chat.php`, `app/Platform/AI/*`, `config/ai.php`
