# Global Helpers

## Bootstrap/global
- `bootstrap.php`: loads config, helpers, composer autoload, registers PSR-4 autoloader for `App\`, loads auth.
- `config/config.php`: starts session, defines BASE_PATH/BASE_URL, loads DB config.
- `config/database.php`: `db()` returns singleton PDO SQLSRV connection.

## Shared helper groups
- `includes/auth.php`: authentication/authorization/session permission helpers.
- `includes/app_helpers.php`: escaping, ID generation, accounting display labels, expiry helpers, status bar, customer credit helpers.
- `includes/accounting_journal.php`: accounting posting engine.
- `includes/stock_movements.php`: inventory movement operations.
- `includes/batch_helpers.php`: batch/expiry stock operations.
- `includes/treasury_helpers.php`: treasury operations.
- `includes/returns_helpers.php`: return logic.
- `includes/employee_settlement_helper.php`: payroll settlement logic.
- `includes/*_hub_nav.php`: UI sub-navigation partials.
- `includes/*_invoice_print_block.php`: printable invoice HTML blocks.
