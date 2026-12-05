# Current Architecture

## Summary (VERIFIED)
Sellona is a **custom monolithic PHP web application** using a **page-script architecture** (no MVC framework). Each routable page is a PHP file that typically:
1. `require_once BASE_PATH . '/bootstrap.php';`
2. Enforces access (`require_login()` / `require_perm(...)`).
3. Reads/writes DB via `db()` (PDO sqlsrv).
4. Renders HTML with shared `includes/header.php` and `includes/sidebar.php`.

## Layers (observed)
| Layer | Components | Evidence |
|---|---|---|
| Entry/UI pages | `index.php`, `login.php`, `dashboard.php`, `pages/*.php` | file structure |
| Shared layout/includes | `includes/header.php`, `sidebar.php`, `footer.php`, nav helpers | includes dir |
| Domain helpers | `includes/*.php` (accounting, stock, batch, treasury, returns, settlements, money logs) | includes dir |
| App services/classes | `app/Services/PdfService.php`, `app/Templates/*Invoice.php`, `app/Platform/AI/*` | app dir |
| AJAX endpoints | `ajax/*.php` returning JSON | ajax dir |
| Configuration/bootstrap | `config/config.php`, `config/database.php`, `bootstrap.php` | config/bootstrap |
| Persistence | SQL Server via PDO sqlsrv; schema `sql.sql` | config/database.php, sql.sql |
| Client assets | `assets/css/*`, `css/*`, `js/*`, inline scripts | assets/js |

## Key architectural characteristics
- **No central router/controller kernel.** URL maps to PHP file. **VERIFIED**.
- **Mixed concerns in pages:** SQL, business rules, HTML, and JS often co-located in page scripts (especially large modules like sales/purchases/returns/dashboard). **VERIFIED** by file sizes/inspection.
- **Reusable logic exists but is partial:** accounting/stock/batch/treasury/returns/settlement helpers centralize some rules; many other rules remain inline in pages. **VERIFIED**.
- **AuthZ model:** column-level permission flags loaded into session. **VERIFIED**.
- **AI subsystem is the most modular part:** namespaced classes under `App\Platform\AI`. **VERIFIED**.

## Request lifecycle (typical authenticated page)
```mermaid
flowchart TD
    A[Browser requests /pages/x.php] --> B[bootstrap.php]
    B --> C[config.php: session_start, BASE_PATH/URL, db.php]
    B --> D[app_helpers/auth/batch/settlement helpers]
    B --> E[Composer autoload if present]
    B --> F[PSR-4 autoload for App\]
    B --> G[auth.php functions available]
    G --> H[require_login / require_perm]
    H --> I[Page business logic + SQL via db()]
    I --> J[Render header/sidebar/page HTML]
    J --> K[Response to browser]
```

## Request lifecycle (AJAX AI chat)
```mermaid
flowchart TD
    A[POST /ajax/ai_chat.php] --> B[bootstrap + require_login]
    B --> C[Read JSON message/module]
    C --> D[AIGateway::ask]
    D --> E[IntentClassifier]
    E --> F{intent}
    F -->|database_query| G[AI generates SQL -> safety check -> PDO SELECT]
    F -->|function_call| H[ToolExecutor executes tool]
    F -->|analysis/report| I[Provider call + context]
    F -->|chat/general| J[Provider call]
    G --> K[JSON response]
    H --> K
    I --> K
    J --> K
```

## Trust boundaries
- Browser <-> PHP app (session cookie).
- PHP app <-> SQL Server (PDO sqlsrv, credentials in config).
- PHP app <-> OpenRouter/Groq-compatible AI API (HTTPS, API key in config).
- Browser <-> QZ Tray local service (signed messages/cert endpoints).
- Windows launcher -> local browser/app URL.
