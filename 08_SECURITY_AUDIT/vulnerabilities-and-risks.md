# Vulnerabilities and Risks Register

| ID | Severity | Area | Evidence | Issue | Impact | Recommendation (PROPOSED) |
|---|---|---|---|---|---|---|
| V-001 | Critical | Auth | `login.php` | Plaintext password compare/storage | Account takeover/data breach | Use password_hash/password_verify, migrate hashes |
| V-002 | Critical | Secrets | `config/database.php` | Hardcoded DB credentials | DB compromise | Move to env/secret store |
| V-003 | Critical | Secrets | `config/ai.php` | Hardcoded AI keys | Key abuse/cost/data leak | Rotate keys, env storage |
| V-004 | Critical | Secrets | `storage/keys/*` | Private key material in workspace | Signing/identity compromise | Remove from repo, rotate, secure vault |
| V-005 | High | CSRF | app-wide | No global CSRF tokens | State-changing actions exploitable | Add CSRF middleware/tokens |
| V-006 | High | AuthZ | app-wide | Decentralized page guards / possible IDOR | Unauthorized access/data modification | Central policy + object-level checks |
| V-007 | High | Integrity | `next_table_id()` | MAX+1 race condition | Duplicate IDs/data corruption | Use sequences/IDENTITY/transactional allocator |
| V-008 | High | AI | `AIGateway.php` | LLM SQL execution path | Sensitive data exposure/DoS | Strict query templates, RBAC, row limits |
| V-009 | Medium | XSS | pages/ResponseFormatter | Inconsistent sanitization | Script injection | Consistent escaping/sanitizer |
| V-010 | Medium | Transport | `OpenRouterProvider.php` | SSL verify disabled | MITM risk | Enable certificate verification |
| V-011 | Medium | Config | `login.php` verbose error | Throws detailed DB/user errors | Info disclosure | Generic user errors + logs |
| V-012 | Medium | Dependencies | product import/export | PhpSpreadsheet used but not in composer.json | Runtime failure/insecure workaround | Declare/install dependency properly |
| V-013 | Medium | Uploads | import/logo pages | Upload validation needs audit | Malicious file upload | Strict allowlist, size/type checks |
| V-014 | Medium | Logging | storage/logs | Logs may contain sensitive data | Data leakage | Protect logs/rotate/redact |
| V-015 | Low | Maintainability | large page scripts | Mixed concerns/inline SQL/JS | Bugs/security regressions | Modularize in rebuild |
| V-016 | Medium | Availability | AI/DB/network | No robust retry/circuit/rate limit | Failures/abuse | Add limits/timeouts/monitoring |
| V-017 | High | Data integrity | no DB FKs | Orphan/inconsistent records | Financial/inventory drift | Add FK constraints in rebuild |
| V-018 | Medium | Desktop | `SellonaLauncher.cs` | Hardcoded paths and weak anti-capture | Fragile deployment/false security | Configurable launcher, remove DRM claims |
