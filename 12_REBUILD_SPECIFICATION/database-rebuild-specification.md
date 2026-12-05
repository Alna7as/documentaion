# Database Rebuild Specification

## Source baseline
Use `sql.sql` + module docs as baseline. Confirm live DB before migration.

## Rebuild requirements
- Preserve all 49 business tables or provide explicit mapping.
- Normalize naming (optional) but maintain data mapping table.
- Add explicit PK/FK/unique/check constraints.
- Make money fields decimal with consistent precision.
- Use DB-generated IDs (identity/sequence) instead of MAX+1.
- Add audit columns (`created_at/by`, `updated_at/by`) consistently.
- Add indexes for lookup/report paths.
- Preserve accounting source-doc uniqueness.
- Model stock movements as immutable append-only ledger.

## Critical tables
Users/User_* permissions, Products/Products_Qty/Store/Stock_Movements, Sales/Sales_Detalis, Buy/Buy_Detalis, Returns/Returns_Detalis, Customers/Suppliers + money/payment logs, Treasury/Bank tables, Employee/Salary tables, ChartOfAccounts/Journal_Headers/Journal_Lines.
