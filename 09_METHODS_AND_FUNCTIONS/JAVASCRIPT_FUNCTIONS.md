# JavaScript Functions / Scripts

## Project JS files
- `js/product-import.js` — product import client-side logic (VERIFIED file exists; function-level extraction NEEDS_MANUAL_REVIEW).

## Inline JS locations (major)
- `includes/header.php` — theme bootstrap + preloader/UI behaviors.
- `dashboard.php` — charts, dashboard interactions, AI/insights UI.
- `pages/sales.php`, `pages/purchases.php`, `pages/returns*.php` — invoice line-item UI, calculations, AJAX lookups.
- `pages/barcode-print.php` — barcode rendering/printing.
- `sw.js` — service worker install/activate/fetch handlers.

## Service worker handlers
- `install` — precache assets.
- `activate` — cleanup old caches.
- `fetch` — navigation network-first fallback to offline; cache-first for assets.
