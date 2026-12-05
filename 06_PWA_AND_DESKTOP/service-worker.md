# Service Worker

Source: `sw.js`

- Cache: `sellona-v2`.
- Precache: `offline.html`, `imgs/logo.png`.
- Navigation fetch strategy: network-first, fallback to offline cache.
- Asset fetch strategy: cache-first, then network, fallback empty 408 response on failure.
- Cleans old caches on activate.

Risk: empty 408 response for failed asset fetch may hide errors; precache list is minimal.
