# SQL Injection Audit

## Observations
- Many queries use PDO prepared statements (good practice observed in auth and helpers). **VERIFIED examples**.
- Some modules/pages contain large inline SQL; full line-by-line taint review is required. **PARTIALLY VERIFIED**.
- Dynamic identifier composition exists in `next_table_id()` (table/column chosen from whitelist map, then interpolated) — safe due to whitelist. **VERIFIED**.
- AI gateway constructs SQL from LLM output but restricts to SELECT and blocks keywords; still risky for data exposure and untrusted SQL shapes. **VERIFIED**.

## Findings
| ID | Severity | Evidence | Description |
|---|---|---|---|
| SQL-001 | High | `app/Platform/AI/AIGateway.php` | LLM-generated SQL executed after basic keyword/SELECT checks; bypass/abuse possible (e.g., heavy queries, sensitive SELECT). |
| SQL-002 | Medium | page scripts generally | Mixed coding styles in inline pages require manual audit for concatenated user input. |

## Recommendation (PROPOSED)
Use parameterized queries everywhere, centralized query layer, strict allowlisted query templates for AI, and DB least privilege.
