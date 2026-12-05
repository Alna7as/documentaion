# Routing System

## Model
- **File-based routing (no framework router).** Each URL maps directly to a PHP script. **VERIFIED**.
- Base URL configured as `BASE_URL` constant (empty string by default) in `config/config.php`. **VERIFIED**.
- `.htaccess` exists at root (Apache); `web.config` exists (IIS). **PARTIALLY VERIFIED** (presence confirmed; full rewrite rules not deeply analyzed here).

## Entry route groups
| Group | Pattern | Examples |
|---|---|---|
| Public/marketing | root PHP files | `index.php`, `accounting-system.php`, `sales-management-system.php`, `inventory-management-system.php`, `blog.php`, `article-*.php`, `404.php` |
| Auth | root | `login.php`, `logout.php` |
| App dashboard | root | `dashboard.php` |
| Business modules | `pages/*.php` | `pages/sales.php`, `pages/purchases.php`, ... (74 files) |
| AJAX/JSON | `ajax/*.php` | `ajax/ai_chat.php`, `ajax/dashboard_charts.php`, `ajax/get_notifications.php`, `ajax/insight_actions.php`, `ajax/get_system_status.php` |
| PWA assets | root | `manifest.json`, `sw.js`, `offline.html` |

## Navigation
- Sidebar links are hardcoded in `includes/sidebar.php` with permission-based disable (`nav_disabled`). **VERIFIED**.
- Hub nav includes exist per module (`includes/*_hub_nav.php`) for sub-navigation. **VERIFIED**.

## Route protection pattern
- Most app pages include `bootstrap.php` then call `require_login()` / `require_perm(...)`. **VERIFIED**.
- AJAX endpoints also call `require_login()` and return JSON 401 on auth failure (`ajax/ai_chat.php`). **VERIFIED**.

## Observations / risks
- No centralized middleware pipeline; each page is responsible for auth checks (risk of omission). **RISK**.
- No CSRF token middleware observed globally (see security audit). **RISK**.
