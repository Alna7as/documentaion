# DOCUMENTATION COMPLETENESS REPORT

**Generated:** 2026-12-05 (static inspection pass)  
**Method:** repository file inventory + source reading + `sql.sql` parsing by inspection/grep. No live DB connection. No code execution.

## Coverage summary (evidence-based)

| Metric | Value (evidence) | Coverage note |
|---|---:|---|
| Total files in repo (all, incl. node_modules/vendor/.git) | not fully enumerated | Repo is large due to `node_modules/` and `vendor/`. |
| Total files excluding `node_modules/`, `vendor/`, `.git` | **931** (`find` count) | Inventory baseline. |
| PHP files (app code, excl. vendor/node_modules) | ~169 | Count from extension scan. |
| Page scripts (`pages/*.php`) | **74** | All listed in `05_FRONTEND_AND_DASHBOARD/pages-and-screens.md`. |
| Include/helper files (`includes/*.php`) | **29** | All listed in catalogs. |
| AJAX endpoints (`ajax/*.php`) | **5** | All documented. |
| App-layer PHP classes (`app/`) | **43** files | All enumerated in methods/class catalogs. |
| JS source files (project, excl. node_modules) | **1** (`js/product-import.js`) + inline scripts in pages | Inline JS documented at page level. |
| CSS source files (project) | 7 (under `assets/css/`, `css/`) | Cataloged. |
| SQL schema file | `sql.sql` (1286 lines) | Primary schema source. |
| DB tables in `sql.sql` (`CREATE TABLE`) | **49** | All listed in `02_DATABASE_DOCUMENTATION/tables-catalog.md`. |
| DB views/procedures/functions/triggers in `sql.sql` | **0** detected by header scan | VERIFIED by grep. |
| Named PHP functions (`function name(`) in `includes/` | **99** | Enumerated in `FUNCTIONS_CATALOG.md`. |
| Named PHP methods in `app/` | **86** | Enumerated in `CLASSES_CATALOG.md` / `METHODS_MASTER_INDEX.md`. |
| Routes/pages (PHP entry scripts) | 1 (login) + 1 (logout) + 1 (dashboard) + 1 (index) + 4 marketing/articles misc + 74 pages + 5 ajax = **86** routable PHP endpoints | See `ROUTES_CATALOG.md` / `API_ENDPOINTS_CATALOG.md`. |
| Modules documented | **14** (sales, purchases, returns, inventory, products, warehouses, accounting, treasury, expenses, customers, suppliers, hr, payroll, users-and-permissions) + AI/PWA cross-cutting | DRAFT. |
| Security findings documented | **18** (see `08_SECURITY_AUDIT/vulnerabilities-and-risks.md`) | Static evidence. |

## Coverage percentages (honest)
- **File inventory coverage:** 100% for non-vendor/non-node_modules file enumeration (list captured conceptually via `find` count). 
- **Schema table coverage:** 100% of tables declared in `sql.sql` are cataloged (49/49). Column-level detail: DRAFT (extracted by inspection for key tables; full per-column verbatim catalog should be cross-checked against `sql.sql` for every table — see `columns-catalog.md`).
- **Named function/method coverage:** 100% of named PHP functions/methods in `app/` and `includes/` enumerated (185 items). 
- **Inline page-script business logic coverage:** PARTIAL. 74 page files were inventoried and module-mapped; not every inline SQL block was individually assigned a synthetic method ID. Marked NEEDS_MANUAL_REVIEW for line-by-line extraction.
- **JS function coverage:** PARTIAL. `js/product-import.js` + inline page JS identified; full per-function catalog is DRAFT.
- **Route coverage:** 100% of PHP endpoints enumerated.
- **Runtime behavior coverage:** PARTIAL (static only; no live DB / no execution).

## Files / areas not fully inspected (explicit)
- `node_modules/` (third-party JS packages) — not audited.
- `vendor/` (composer deps, e.g. dompdf) — not audited.
- `assets/` binary images/fonts (except where referenced) — not content-audited.
- `SellonaDesktop/` build outputs (`bin/`, `obj/`, `*.dll`, `*.exe`, `*.pdb`) — not decompiled; only `SellonaLauncher.cs` source inspected.
- `storage/logs/php_errors.log`, `storage/logs/ai_debug.txt` — may contain sensitive runtime data; not reproduced.
- `temp.py` (root, 100KB) — purpose unclear; inventoried, not executed.
- `.git` history — not analyzed.

## Areas requiring manual investigation
1. Confirm live DB schema matches `sql.sql` (drift possible via `migrate_db.php` / manual changes).
2. Confirm which tables/columns are actually used at runtime vs legacy (some SQL tables appear unused in code, e.g. `Random_Barcode`, `Products_Unit`).
3. Line-by-line extraction for the largest page scripts: `pages/sales.php`, `pages/purchases.php`, `pages/returns.php`, `pages/warehouse-*.php`, `pages/accounting-*.php`, `dashboard.php`, `index.php`.
4. Verify QZ Tray signing flow end-to-end on Windows with configured cert/key.
5. Verify AI tool execution SQL safety against real payloads.
6. Confirm `phpoffice/phpspreadsheet` availability in runtime (code references it; not in composer.json).
7. Review `storage/keys/` and `config/ai.php` for secret rotation (values not reproduced here).

## Evidence integrity statement
- No 100% runtime coverage is claimed.
- All counts above are derived from repository inspection commands recorded during this session.
- Items marked VERIFIED are backed by cited source files; items marked INFERRED/UNKNOWN are labeled in-place.
