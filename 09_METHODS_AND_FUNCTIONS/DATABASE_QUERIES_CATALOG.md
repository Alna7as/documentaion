# Database Queries Catalog (Major Hubs)

Status: DRAFT. This catalogs major query-owning files; exhaustive per-query line catalog for all 74 pages is pending.

| File | Query responsibility | Evidence |
|---|---|---|
| `config/database.php` | PDO connection | VERIFIED |
| `includes/auth.php` | Permission table reads | VERIFIED |
| `includes/app_helpers.php` | next_table_id MAX+1, credit summary/validation, expiry/status queries | VERIFIED |
| `includes/accounting_journal.php` | Chart-of-accounts lookup, journal header/line inserts, source reads for posting | VERIFIED |
| `includes/stock_movements.php` | Stock movement inserts/updates | PARTIALLY VERIFIED |
| `includes/batch_helpers.php` | Batch/expiry selection and qty updates | PARTIALLY VERIFIED |
| `includes/treasury_helpers.php` | Treasury balance/movement queries | PARTIALLY VERIFIED |
| `includes/customer_money_payment_log.php` | Customer payment log insert/read | PARTIALLY VERIFIED |
| `includes/supplier_money_payment_log.php` | Supplier payment log insert/read | PARTIALLY VERIFIED |
| `pages/sales.php` | Sales invoice CRUD + details + stock/customer side effects | NEEDS_MANUAL_REVIEW (large) |
| `pages/purchases.php` | Purchase CRUD + stock/supplier side effects | NEEDS_MANUAL_REVIEW |
| `pages/returns*.php` | Return load/save/report queries | NEEDS_MANUAL_REVIEW |
| `dashboard.php` | KPI/chart aggregate queries | NEEDS_MANUAL_REVIEW |
| `app/Platform/AI/ContextManager.php` | Read-only context queries | VERIFIED |
| `app/Platform/AI/ToolExecutor.php` | Search/create/backup SQL operations | VERIFIED |
| `app/Platform/AI/AIGateway.php` | Executes AI-generated SELECT SQL after safety check | VERIFIED |

## Known query patterns
- Prepared statements with params (common).
- `SELECT TOP 1` / SQL Server syntax.
- MAX+1 ID generation.
- Dynamic table name interpolation only in whitelisted helper (`next_table_id`).
- Potential string-interpolated SQL in large pages: NEEDS_MANUAL_REVIEW.
