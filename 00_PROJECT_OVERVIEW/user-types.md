# User Types & Access Model

## Observed user model
- Users are stored in `Users` table (see schema). Login uses `Username`/`Password` fields. **VERIFIED** (`login.php`, `sql.sql` table `Users`).
- Single session identity: `$_SESSION['user_id']`, `$_SESSION['username']`. **VERIFIED** (`includes/auth.php`).
- No explicit role/role-name table observed; access is controlled by per-user permission columns across `User_*` tables. **VERIFIED** (`includes/auth.php::load_user_permissions`).

## Permission tables (loaded into session)
`load_user_permissions()` reads these tables by `User_ID`: **VERIFIED** (`includes/auth.php`)
- `User_Setting`
- `User_BackUp`
- `User_Customer`
- `User_Report`
- `User_Supplier`
- `User_Buy`
- `User_Sale`
- `User_Return`
- `User_StockBank`
- `User_Emp`
- `User_Deserved`

All columns (except `User_ID`) from these rows are flattened into `$_SESSION['user_perms'][$column] = (int)$v`.

## Permission semantics
- `has_perm($table, $column)` returns true only when `$_SESSION['user_perms'][$column] === 1`. (The `$table` argument is not used in the check.) **VERIFIED**.
- `require_perm()` enforces login + permission, redirects to `dashboard.php?error=no_permission` on failure. **VERIFIED**.
- `has_any_perm()` grants if any listed column is permitted; used for sidebar visibility/disable. **VERIFIED**.
- Sidebar uses `nav_disabled([...perm columns...])` to gray/disable links and show JS alert. **VERIFIED** (`includes/sidebar.php`).

## User types (inferred from permission domains)
| User type (inferred) | Evidence | Status |
|---|---|---|
| Administrator / full-access user | Presence of all permission tables/columns incl. settings/backup/user permissions | INFERRED |
| Sales user | `User_Sale` permissions (`Sale`, `SaleReport`, `SaleRb7h`, etc.) | INFERRED |
| Purchasing user | `User_Buy` | INFERRED |
| Inventory/Warehouse user | `User_StockBank` / Store-related perms (`Store_*`) | INFERRED |
| Accounting/Treasury/Expenses user | `User_Deserved`, `User_StockBank` | INFERRED |
| HR user | `User_Emp` | INFERRED |
| Customer/Supplier manager | `User_Customer`, `User_Supplier` | INFERRED |
| Report viewer | `User_Report` | INFERRED |

> Exact role names are not defined in code; the above are functional groupings inferred from permission table names and sidebar mappings.

## User/permission management screens
- `pages/user-permissions.php` exists (permission administration). **VERIFIED** (file present).
- `pages/settings.php`, `pages/site-settings.php` exist for settings. **VERIFIED**.
