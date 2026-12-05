# JavaScript Architecture

## Structure
- No SPA framework. JS is mostly inline in PHP pages.
- Dedicated file: `js/product-import.js` for product import flow.
- Service worker: `sw.js` (PWA caching/offline navigation fallback).

## Responsibilities observed
- UI interactivity (modals, dynamic rows, calculations) in transaction pages.
- AJAX calls to `ajax/dashboard_charts.php`, `ajax/ai_chat.php`, notifications/insights endpoints.
- Product import client-side handling.
- PWA registration likely in pages/header (NEEDS_MANUAL_REVIEW for exact snippet).

## Risk/maintainability
Inline scripts mixed with PHP make behavior harder to test and reuse; rebuild should extract domain JS modules.
