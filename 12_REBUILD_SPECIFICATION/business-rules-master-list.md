# Business Rules Master List (Extracted)

| Rule ID | Domain | Rule | Status |
|---|---|---|---|
| BR-AUTH-001 | Auth | Login requires valid username and password | VERIFIED |
| BR-AUTH-002 | Auth | Unauthenticated users redirected to login | VERIFIED |
| BR-PERM-001 | Permissions | Page/action access requires specific permission column value 1 | VERIFIED |
| BR-SALES-001 | Sales | Sales invoice creates header/detail records | VERIFIED |
| BR-SALES-002 | Sales | Sales affect stock and movement logs | VERIFIED |
| BR-SALES-003 | Sales | Sales post accounting journal entry | VERIFIED |
| BR-PUR-001 | Purchases | Purchase invoice creates header/detail records | VERIFIED |
| BR-PUR-002 | Purchases | Purchases increase stock | PARTIALLY VERIFIED |
| BR-PUR-003 | Purchases | Purchases post accounting journal entry | VERIFIED |
| BR-RET-001 | Returns | Returns reference source sales/purchase invoices | VERIFIED |
| BR-RET-002 | Returns | Returns reverse stock/financial effects | PARTIALLY VERIFIED |
| BR-CUST-001 | Customers | Customer credit can be limited by Credit_Enabled/Credit_Limit | VERIFIED |
| BR-INV-001 | Inventory | Stock is tracked per store/product | VERIFIED |
| BR-ACC-001 | Accounting | Journal source doc must be unique by Source_Type+Source_ID | VERIFIED |
| BR-PAY-001 | Payroll | Salary minus `Pay=yes` is deducted; `Pay=no` not auto-deducted | VERIFIED |
| BR-AI-001 | AI | AI SQL execution path allows SELECT only | VERIFIED |

> This is a seed list; module docs contain additional rule candidates requiring line-level extraction.
