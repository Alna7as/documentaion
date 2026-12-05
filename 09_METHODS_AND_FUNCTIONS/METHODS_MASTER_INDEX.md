# Methods Master Index

## Coverage
- Named PHP functions in `includes/`: **99** (VERIFIED by grep count).
- Named PHP methods in `app/`: **86** (VERIFIED by grep count).
- Total named PHP executable units indexed: **185**.
- PHP page/endpoint scripts (inline logic, no function wrapper): 74 `pages/*.php` + 5 `ajax/*.php` + root entry scripts (`login.php`, `logout.php`, `dashboard.php`, `index.php`, `404.php`, `bootstrap.php`, marketing pages) — inventoried as file-level executable units. **PARTIALLY VERIFIED** for line-level internals.
- JS: `js/product-import.js` + inline scripts in pages.

## Catalog files
- `FUNCTIONS_CATALOG.md` — include/global helper functions.
- `CLASSES_CATALOG.md` — app class methods.
- `API_ENDPOINTS_CATALOG.md` — ajax endpoints.
- `ROUTES_CATALOG.md` — routable PHP scripts.
- `DATABASE_QUERIES_CATALOG.md` — major query hubs.
- `GLOBAL_HELPERS.md` / `JAVASCRIPT_FUNCTIONS.md` / `EVENT_HANDLERS.md`.
- `METHOD_DEPENDENCY_MAP.md`.

## Extraction method
Static source inspection with `grep -n` for function/method signatures and manual reading of key files. No PHP AST/parser execution was performed (PHP runtime not available in shell). Therefore line-level behavior is VERIFIED where read, otherwise PARTIALLY VERIFIED.

## Gaps
- No per-line extraction for inline logic inside 74 page scripts.
- Dynamic/anonymous closures in pages not individually cataloged.
- JS inline handlers not exhaustively enumerated.
