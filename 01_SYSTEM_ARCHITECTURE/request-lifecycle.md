# Request Lifecycle

## Standard page request
1. Browser requests a PHP page (e.g. `/pages/sales.php`).
2. Page requires `bootstrap.php`.
3. `bootstrap.php` loads `config/config.php` (session, BASE_PATH/URL, DB), helper includes, composer autoload, PSR-4 autoloader, auth.
4. Page calls `require_login()` and/or `require_perm(...)`.
5. Page handles POST/GET actions (inline): validates input (varies), runs SQL via `db()`, may call helpers (accounting/stock/batch/treasury).
6. Page includes `header.php`/`sidebar.php`, renders HTML, includes footer/scripts.
7. Browser executes inline JS for UI interactions / AJAX calls.

## AJAX request
1. Browser JS calls `ajax/*.php`.
2. Endpoint bootstraps and checks login.
3. Endpoint parses JSON/form input.
4. Endpoint executes DB/AI logic and returns JSON.

## Error handling (observed)
- DB connection failure throws `RuntimeException`/PDO exception. **VERIFIED** (`config/database.php`).
- Some pages use try/catch and set error messages; pattern is inconsistent across pages. **PARTIALLY VERIFIED**.
- AI endpoint catches `Throwable` and returns JSON 500. **VERIFIED** (`ajax/ai_chat.php`).

## Session/permission lifecycle
- Login loads permissions into `$_SESSION['user_perms']`.
- `has_perm()` lazy-loads if missing and user logged in.
- `clear_permissions_cache()` should be used after permission changes. **VERIFIED**.
