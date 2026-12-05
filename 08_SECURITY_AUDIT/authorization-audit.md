# Authorization Audit

## Findings
| ID | Severity | Evidence | Description | Impact |
|---|---|---|---|---|
| AUTHZ-001 | High | all pages pattern | Authorization is decentralized; each page must call `require_perm()`. Any missing call creates unauthorized access. | Privilege escalation / data exposure. |
| AUTHZ-002 | Medium | `includes/auth.php` | `has_perm()` ignores `$table` arg and relies on column-name uniqueness only. | Ambiguous API; misuse risk. |
| AUTHZ-003 | High | system-wide | No object-level authorization (IDOR checks) evidenced. | Users may access/modify records by ID if page permits action. |
| AUTHZ-004 | Medium | permission cache | Session-cached permissions may become stale if not cleared after admin changes. | Delayed revocation. |

## Positive controls
- Granular permission matrix by domain (`User_*` tables).
- Sidebar hides/disables unauthorized actions.
