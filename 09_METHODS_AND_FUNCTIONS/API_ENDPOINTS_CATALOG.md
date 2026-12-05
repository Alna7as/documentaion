# API Endpoints Catalog (AJAX)

| Endpoint | Method | Auth | Purpose | Evidence |
|---|---|---|---|---|
| `/ajax/ai_chat.php` | POST JSON | `require_login()` | AI chat (message/module) -> AIGateway response JSON | file inspected |
| `/ajax/dashboard_charts.php` | GET/POST (inspect) | likely requires login | Dashboard chart data | file present |
| `/ajax/get_notifications.php` | GET | likely requires login | Fetch AI insights/notifications | file present |
| `/ajax/get_system_status.php` | GET | likely requires login | System status/health | file present |
| `/ajax/insight_actions.php` | POST | likely requires login | Mark insight read/resolve actions | file present |

## Notes
- Endpoints return JSON (AJAX pattern). Exact request/response schemas need per-file extraction. PARTIALLY VERIFIED.
- `ai_chat.php` confirmed: reads `php://input` JSON, validates message, returns `{success, response, intent, action}` or error. VERIFIED.
