# Routes Catalog (PHP Page Scripts)

## Public/root
| Route | Purpose |
|---|---|
| `/index.php` | Marketing landing page |
| `/login.php` | Login |
| `/logout.php` | Logout |
| `/404.php` | Not found |
| `/dashboard.php` | Main app dashboard |
| `/accounting-system.php`, `/inventory-management-system.php`, `/sales-management-system.php` | Marketing/feature pages |
| `/blog.php`, `/article-1.php`..`/article-9.php` | Content/marketing pages |
| `/sitemap.xml`, `/manifest.json`, `/sw.js`, `/offline.html` | PWA/SEO assets |

## Authenticated module pages (`/pages/*.php`)
74 files (full inventory): see `05_FRONTEND_AND_DASHBOARD/pages-and-screens.md`.

## AJAX
See `API_ENDPOINTS_CATALOG.md`.

## Protection status
- Most module pages expected to use `require_login()`/`require_perm()`. PARTIALLY VERIFIED (pattern confirmed in key files; full page-by-page audit needed).
