# Authentication Audit

## Findings
| ID | Severity | Evidence | Description | Impact |
|---|---|---|---|---|
| AUTH-001 | Critical | `login.php` (password compare), `Users` schema | Passwords compared in plaintext (`$pass !== $user['Password']`), implying plaintext storage. | Credential compromise if DB leaked; no password hardening. |
| AUTH-002 | High | `login.php` | No rate limiting/lockout/CAPTCHA on login POST. | Brute force risk. |
| AUTH-003 | Medium | `login.php` | No session ID regeneration observed after successful login. | Session fixation risk (needs runtime confirm). |
| AUTH-004 | Medium | `config/config.php` | Session cookie secure flag depends on HTTPS; local HTTP allowed. | Token interception on non-HTTPS deployments. |

## Positive controls
- Session `httponly` and `samesite=Lax` configured. **VERIFIED**.
- `require_login()` guard exists. **VERIFIED**.
