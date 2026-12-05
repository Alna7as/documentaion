# System Overview

## Identity
- **System name:** Sellona (branded "Sellona" / "سيلونا" in UI; Arabic-first). **VERIFIED** (`includes/sidebar.php`, `includes/header.php`, `manifest.json`, `SellonaLauncher.cs`).
- **Repository:** `C:\laragon\www\naseem` (git repo present). **VERIFIED** (workspace metadata).
- **Primary language/domain:** Arabic (RTL) ERP/POS-style management system for sales, purchases, inventory, accounting, treasury, HR/payroll, and reporting. **VERIFIED** by page names, sidebar labels, schema.

## What the system does (observed)
Sellona is a monolithic PHP web application backed by Microsoft SQL Server (driver `sqlsrv`/PDO). It provides:
- Authentication and per-screen permission gating. (`login.php`, `includes/auth.php`, `User_*` tables)
- A dashboard with KPIs, charts, alerts, and AI insights widget. (`dashboard.php`, `ajax/dashboard_charts.php`, `app/Platform/AI/Insights/*`)
- Sales invoicing (with batch/expiry-aware stock deduction), printing/PDF, reports, profit and product lookup. (`pages/sales*.php`, `includes/sales_invoice_print_block.php`)
- Purchase invoicing (stock-in), printing/PDF, reports, lookup. (`pages/purchases*.php`)
- Sales and purchase returns with stock/accounting side effects. (`pages/returns*.php`, `includes/returns_helpers.php`)
- Product/catalog management (products, groups, units, barcode print, expiry management, import/export). (`pages/product*.php`, `pages/products-*.php`, `pages/units.php`, `pages/barcode-print.php`)
- Warehouse/store management, transfers, damaged-out, inventory/low-stock reports. (`pages/warehouse*.php`, `pages/warehouses.php`)
- Customer/supplier master data, balances/credit, payment logs, reports. (`pages/customers*.php`, `pages/suppliers*.php`)
- Treasury (cash vaults/banks), deposits/withdrawals/transfers, reports. (`pages/treasury*.php`)
- Expenses/vouchers/tax declaration. (`pages/expenses*.php`)
- HR (employees, advances, product withdrawals, salaries) and payroll settlement integration with accounting. (`pages/employees*.php`, `includes/employee_settlement_helper.php`)
- Double-entry accounting journal auto-posting from source documents + journal/ledger/source views. (`includes/accounting_journal.php`, `pages/accounting-*.php`)
- AI assistant chat (intent classification, SQL read, tool execution) using OpenRouter/Groq-configured provider. (`ajax/ai_chat.php`, `app/Platform/AI/*`, `config/ai.php`)
- PWA shell (manifest + service worker + offline page) and a Windows desktop launcher (C#) that opens the app in Edge/Chrome app mode. (`manifest.json`, `sw.js`, `SellonaLauncher.cs`)
- QZ Tray certificate/sign endpoints for silent/trusted printing integration. (`pages/qz-*.php`, `storage/keys/*`)

## Architectural style
- **Style:** custom monolithic PHP (no Laravel/Symfony). Page-script architecture with shared includes. **VERIFIED**.
- **Routing:** file-based (each page is a PHP script). No central router. `.htaccess` present. **VERIFIED**.
- **Rendering:** server-rendered HTML with inline CSS/JS and shared `header.php`/`sidebar.php`/`footer.php`.
- **Data access:** PDO (`sqlsrv`) with prepared statements in many places; also direct query patterns exist in pages (see security audit). **VERIFIED**.
- **Autoloading:** custom PSR-4 autoloader for `App\` -> `app/` in `bootstrap.php`; Composer autoload for vendor (`dompdf`). **VERIFIED**.

## Entry points
| Entry | Purpose | Evidence |
|---|---|---|
| `index.php` | Public/landing marketing page (large, ~2652 lines) | file size/read |
| `login.php` | Authentication form + POST handler | file |
| `logout.php` | Session logout | file |
| `dashboard.php` | Main authenticated app dashboard (~2939 lines) | file |
| `pages/*.php` | Module screens/actions (74 files) | directory |
| `ajax/*.php` | AJAX/JSON endpoints (5 files) | directory |
| `bootstrap.php` | Bootstrap (config, helpers, auth, autoloader) | file |
| `sw.js` | Service worker | file |

## Deployment/runtime assumptions (observed)
- Windows/Laragon-style local deployment (`C:\laragon\www\naseem`, `http://sellona.test/` in launcher). **VERIFIED** (`SellonaLauncher.cs`).
- PHP with `pdo_sqlsrv`/`sqlsrv` extensions required. **VERIFIED** (`config/database.php`).
- SQL Server instance named in config (`dbHost`/`dbName`). **VERIFIED** (value redacted in docs; see security audit).
- Apache/IIS hints: `.htaccess` and `web.config` present. **VERIFIED**.
