# Authorization

## Model (VERIFIED)
Authorization is **permission-flag based**, not role-name based.

- Permission source: per-user rows in `User_*` tables (see `includes/auth.php::load_user_permissions`).
- Permission storage: flattened into `$_SESSION['user_perms'][column] = int`.
- Check: `has_perm($table, $column)` -> true if column value === 1. (`$table` param unused.)
- Guard: `require_perm($table, $column)` enforces login then permission; redirects to dashboard with `error=no_permission`.
- UI helper: `card_disabled($column)` / `nav_disabled([...])` disable links/cards for unauthorized users.

## Permission domains (by table)
`User_Setting, User_BackUp, User_Customer, User_Report, User_Supplier, User_Buy, User_Sale, User_Return, User_StockBank, User_Emp, User_Deserved` (VERIFIED).

## Examples (from sidebar)
- Warehouses: `Store_Add, Store_Gard, Store_Transfire, Store_Out, Store_TransfireReport, Store_OutReport`
- Purchases: `Buy, BuyReport, Buy_Report`
- Sales: `Sale, SaleReport, SaleRb7h, Sale_Report`
- Returns: `Return_, ReturnReport, Return_Report`
- Treasury: `Add_Stock, Stock_Insert, Bank_Insert, ...`
- Settings: includes `User_Permisson`, backup, items, stores etc.

## Gaps / risks
- AuthZ is decentralized (each page must call `require_perm`). Missing check on any page is an access-control gap. **RISK** (needs page-by-page audit).
- Permission cache stored in session; `clear_permissions_cache()` must be called after permission updates. **VERIFIED** function exists.
- No object-level authorization (IDOR risk) beyond page-level permission; row ownership not modeled. **RISK**.
