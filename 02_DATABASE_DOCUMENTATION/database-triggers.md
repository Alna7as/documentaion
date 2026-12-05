# Database Triggers

## Finding
No `CREATE TRIGGER` statements were found in `sql.sql`. **VERIFIED** (grep).

## Implication
Business side effects (stock updates, accounting posting, balance changes) are implemented in PHP application code, not DB triggers.
