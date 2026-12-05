# Database Queries (Observed Patterns)

## Access pattern
- DB access uses PDO via `db()` (`config/database.php`), returning associative arrays.
- Most writes use prepared statements with positional/named params; some pages also build SQL dynamically (risk noted in security audit). **VERIFIED generally**.

## High-impact query areas
| Area | Evidence | Notes |
|---|---|---|
| Auth/login | `login.php` | `SELECT TOP 1 ... FROM Users WHERE Username=?` + plaintext password compare |
| Permissions | `includes/auth.php` | `SELECT * FROM [User_*] WHERE [User_ID]=?` per table |
| Next-ID generation | `includes/app_helpers.php::next_table_id()` | `SELECT ISNULL(MAX([col]),0)+1` (race-condition risk) |
| Accounting posting | `includes/accounting_journal.php` | Reads source rows, inserts Journal_Headers/Lines, uses account code lookup |
| Stock movements | `includes/stock_movements.php` | Inserts/moves inventory quantities and movement logs |
| Batch/expiry | `includes/batch_helpers.php` | Reads/updates batch/expiry stock allocations |
| Sales/Purchases/Returns pages | `pages/sales.php`, `pages/purchases.php`, `pages/returns.php` | Large inline SQL blocks for CRUD/reporting/printing |
| Reports/dashboard | `dashboard.php`, report pages | Aggregation queries over sales/buy/returns/stock/customers/suppliers |
| AI SQL tool | `app/Platform/AI/AIGateway.php` | AI-generated SQL; validated to allow only SELECT and block dangerous keywords |

## Transaction usage
- `accounting_journal.php` and some stock/payment flows use transactions in code paths (PARTIALLY VERIFIED; confirm per function). 
- `next_table_id()` is non-transactional/max-based and can race under concurrency. **RISK**.

## Raw SQL inventory approach
A full query catalog requires line-by-line scan of all 74 page scripts. This pass records the major query hubs and flags inline-SQL pages for manual extraction (see completeness report).
