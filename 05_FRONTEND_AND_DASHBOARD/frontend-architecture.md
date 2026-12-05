# Frontend Architecture

## Stack (VERIFIED)
- Server-rendered PHP pages output HTML.
- Shared layout: `includes/header.php` (topbar + assets), `includes/sidebar.php` (nav), `includes/footer.php`.
- Styling: `assets/css/style.css`, `assets/css/dark-theme.css`, plus large inline `<style>` blocks in header/sidebar/pages.
- JS: `js/product-import.js` plus extensive inline scripts in pages (dashboard/sales/purchases etc.).
- Fonts: Google Fonts (Inter, Tajawal). Icons/images in `imgs/` and assets.

## UI characteristics
- Arabic-first, RTL (`lang="ar" dir="rtl"`).
- Dashboard-style app shell with sidebar and topbar.
- Light/dark theme support via `data-theme` and localStorage (header script).
- PWA meta tags and manifest link in header.

## Rendering pattern
Page PHP computes data then echoes HTML; forms POST back to same page; some actions use AJAX endpoints (`ajax/*.php`).
