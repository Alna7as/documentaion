# Security Overview

**Status:** DRAFT (static audit). No fixes applied.

## High-risk summary
- Plaintext password comparison in login. (`login.php`)
- Hardcoded DB credentials in `config/database.php`.
- AI API key(s) hardcoded in `config/ai.php`.
- Private key/cert material present under `storage/keys/` and backup folder.
- No global CSRF middleware; POST forms/pages must be audited individually.
- AI-generated SQL execution endpoint exists (SELECT-only guard, but still sensitive).
- `next_table_id()` uses MAX+1 pattern (race condition / integrity risk).
- Mixed inline SQL and inconsistent validation across many page scripts.

## Trust boundaries
Browser/session, PHP app, SQL Server, local filesystem (`storage/keys`, logs), external AI API, local QZ Tray.
