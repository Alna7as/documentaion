# Existing Technology Stack (Observed)

| Layer | Technology | Evidence | Status |
|---|---|---|---|
| Language (backend) | PHP (declares `strict_types=1` in many files) | `bootstrap.php`, pages/includes | VERIFIED |
| Web server config | Apache `.htaccess` + IIS `web.config` present | root files | VERIFIED |
| Database | Microsoft SQL Server (database name in config; dump is T-SQL) | `config/database.php`, `sql.sql` | VERIFIED |
| DB access | PDO with `sqlsrv` driver, `ERRMODE_EXCEPTION` | `config/database.php` | VERIFIED |
| Autoloading | Custom PSR-4 for `App\` + Composer autoload | `bootstrap.php`, `composer.json` | VERIFIED |
| PDF | dompdf/dompdf ^3.1 | `composer.json`, `app/Services/PdfService.php` | VERIFIED |
| Spreadsheet import/export | PhpOffice PhpSpreadsheet referenced by code | `pages/product-export.php`, `pages/product-import.php`, `js/product-import.js` | PARTIALLY VERIFIED (not in composer.json) |
| Frontend | Server-rendered HTML, custom CSS (`assets/css/style.css`, `dark-theme.css`), inline JS | `includes/header.php`, pages | VERIFIED |
| Fonts | Google Fonts (Inter, Tajawal) via CDN | `includes/header.php` | VERIFIED |
| Charts/visuals | Chart/visual libs referenced in dashboard (CDN/inline) | `dashboard.php` (large) | PARTIALLY VERIFIED |
| PWA | Web manifest + Service Worker | `manifest.json`, `sw.js`, `offline.html` | VERIFIED |
| AI provider integration | OpenRouter-style chat completions endpoint; config names Groq key/model mix | `config/ai.php`, `app/Platform/AI/OpenRouterProvider.php`, `Provider.php` | VERIFIED (config inconsistent naming) |
| Printing | QZ Tray signing endpoints, browser printing, PDF | `pages/qz-*.php`, `storage/keys/*` | VERIFIED |
| Desktop wrapper | C# launcher (`SellonaLauncher.cs`) opens Edge/Chrome `--app=` | `SellonaLauncher.cs` | VERIFIED (source present) |
| Icons | `sellona.ico`, PNG icons in `imgs/` and assets | root/assets | VERIFIED |
| Version control | Git | `.git/` | VERIFIED |

## Notable dependency observations
- **Composer:** only `dompdf/dompdf` declared; `vendor/` exists. **VERIFIED**.
- **NPM:** `node_modules/` and `package` files exist (contents not audited) — likely for frontend tooling/assets; no build step evidenced in PHP bootstrap. **PARTIALLY VERIFIED**.
- **No framework** (no Laravel/CodeIgniter/Symfony) detected. **VERIFIED**.
