# Non-Functional Requirements

## Security (PROPOSED rebuild targets)
- Hash passwords (modern adaptive hash), MFA option, lockout/rate limiting.
- Server-side RBAC/ABAC with object-level authorization.
- CSRF protection on all state-changing actions.
- Strict input validation and output encoding.
- Secrets in env/secret manager; no keys in source.

## Data integrity
- DB foreign keys, constraints, transactions, idempotency keys.
- Replace MAX+1 IDs with DB-generated identities/sequences.
- Immutable audit log for financial/inventory documents.

## Reliability & performance
- Transactional posting for multi-table operations.
- Pagination/indexing for reports.
- Background jobs for insights/backups.

## Usability
- Arabic-first RTL UI, responsive layout, accessible forms.
- Fast POS workflow with keyboard/barcode support.

## Observability
- Structured logs, audit trails, error monitoring.

## Compatibility
- Support SQL Server-compatible migration path or documented mapping to target DB.
