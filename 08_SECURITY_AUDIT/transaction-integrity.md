# Transaction Integrity

## Findings
| ID | Severity | Evidence | Description |
|---|---|---|---|
| TX-001 | High | `includes/app_helpers.php::next_table_id()` | MAX+1 ID generation is race-prone under concurrency. |
| TX-002 | High | module pages | Multi-table business operations (invoice + details + stock + accounting) must be atomic; transaction coverage is inconsistent/needs audit. |
| TX-003 | Medium | accounting/stock helpers | Some operations are atomic in helpers but callers may perform additional steps outside same transaction. NEEDS_MANUAL_REVIEW. |
| TX-004 | Medium | no DB FKs | DB cannot enforce referential integrity on failed/partial writes. |

## Positive controls
- Accounting journal source uniqueness constraint prevents duplicate source posting. **VERIFIED**.
