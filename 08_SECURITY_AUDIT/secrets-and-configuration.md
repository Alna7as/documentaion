# Secrets and Configuration

## Findings (sensitive values redacted)
| ID | Severity | Evidence | Description |
|---|---|---|---|
| SEC-001 | Critical | `config/database.php` | Hardcoded SQL Server host/database/username/password in source file. |
| SEC-002 | Critical | `config/ai.php` | Hardcoded AI API key(s) in source file. |
| SEC-003 | Critical | `storage/keys/private-key.pem`, `storage/keys/digital-certificate.txt` (+ backups) | Private key/certificate material stored in repo working tree. |
| SEC-004 | High | `storage/logs/ai_debug.txt`, `storage/logs/php_errors.log` | Logs may contain sensitive runtime info. |
| SEC-005 | Medium | `SellonaLauncher.cs` | Hardcoded local paths/URL. |

## Notes
- Do not commit or publish secrets. Rotate exposed credentials/keys. (PROPOSED)
- This documentation intentionally omits secret values.
