# XSS and CSRF Audit

## XSS
- Output helper `e()` exists and uses `htmlspecialchars`. VERIFIED (`includes/app_helpers.php`).
- Many pages output dynamic data; consistent use of escaping must be audited per page. PARTIALLY VERIFIED.
- `app/Platform/AI/ResponseFormatter.php` formats markdown-like responses to HTML (needs sanitization review). RISK.

## CSRF
- No global CSRF token generation/validation middleware found. VERIFIED by absence in bootstrap/includes.
- State-changing POST forms across modules likely vulnerable unless individually protected. HIGH RISK / NEEDS_MANUAL_REVIEW.

## Findings
| ID | Severity | Description |
|---|---|---|
| CSRF-001 | High | No centralized CSRF protection for POST actions. |
| XSS-001 | Medium | Inconsistent escaping/sanitization risk in large inline pages and AI formatted output. |
