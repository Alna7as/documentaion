# Middleware

## Observation
There is **no formal middleware pipeline** (no framework). Cross-cutting concerns are implemented as direct function calls/includes.

## Cross-cutting mechanisms
| Concern | Mechanism | Evidence |
|---|---|---|
| Session/auth | `require_login()` / `current_user()` | `includes/auth.php` |
| Authorization | `require_perm()` / `has_perm()` | `includes/auth.php` |
| Bootstrap/config | `bootstrap.php` include | all pages |
| DB connection | `db()` singleton | `config/database.php` |
| Permission UI gating | `nav_disabled()`, `card_disabled()` | sidebar/helpers |
| QZ signing auth | relies on normal page access control? endpoint files exist | `pages/qz-*.php` (NEEDS_MANUAL_REVIEW) |

## Missing middleware (risk)
- No global CSRF validation.
- No centralized input validation/sanitization layer.
- No centralized error/exception handler.
- No request logging/audit middleware.
