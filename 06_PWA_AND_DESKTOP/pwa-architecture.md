# PWA Architecture

## Components
- `manifest.json`: app name/icons/theme/start_url/display standalone.
- `sw.js`: service worker (cache name `sellona-v2`), pre-caches offline page and logo.
- `offline.html`: Arabic offline fallback page.
- `includes/header.php`: links manifest and sets PWA/mobile meta tags.

## Behavior (VERIFIED)
- Installable metadata present (standalone, theme color, icons).
- On install: caches `offline.html` and `imgs/logo.png`.
- On activate: deletes old caches.
- On fetch: navigation requests try network then fallback to cached offline page; other requests cache-first then network fallback.

## Limitation
PWA is a basic offline shell, not full offline data sync. No IndexedDB sync logic found.
