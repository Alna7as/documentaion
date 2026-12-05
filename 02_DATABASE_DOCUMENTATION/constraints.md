# Constraints

## Verified constraints (sql.sql)
- PRIMARY KEY constraints on many tables (clustered). 
- UNIQUE constraints:
  - `AI_Insights.Fingerprint`
  - `ChartOfAccounts.Account_Code`
  - `Journal_Headers` unique on (`Source_Type`,`Source_ID`) — prevents duplicate journal posting per source document.
- DEFAULT constraints:
  - `Customers.Credit_Enabled` default 1
  - `Customers.Credit_Limit` default 0.00

## Not found
- No CHECK constraints identified in scanned sections. **PARTIALLY VERIFIED**.
- No FOREIGN KEY constraints. **VERIFIED**.

## Application-enforced constraints (observed)
- Permission checks in code (`require_perm`).
- Credit limit validation (`customer_validate_credit_limit` in `includes/app_helpers.php`).
- Journal balancing/duplicate prevention in `includes/accounting_journal.php`.
- Stock/batch validations in `includes/batch_helpers.php` and page logic. (details per module)

## Risk
Relying on application-only constraints is fragile under concurrent access or manual DB edits.
