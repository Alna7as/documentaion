# Complete Schema (Evidence-Based)

Primary source: `sql.sql` (SQL Server dump). This document captures verified structural highlights and table-level schema notes. For exact DDL, consult `sql.sql` at cited line ranges.

## Verification status
- Table existence/PK/identity highlights: **VERIFIED** from `sql.sql` grep/read.
- Full column-by-column null/default for every table: **PARTIALLY VERIFIED** (key tables inspected; complete extraction requires parsing full `sql.sql`).
- Foreign keys: **VERIFIED NONE** in dump.
- Views/procedures/functions/triggers: **VERIFIED NONE** in dump.

## Key table DDL notes (verified)

### AI_Insights (`sql.sql` ~8-35)
- `ID int IDENTITY(1,1) NOT NULL` PK clustered.
- `Fingerprint nvarchar(64) NOT NULL` UNIQUE.
- Fields: Insight_Type, Category, Severity, Title, Description, Recommended_Action, Action_URL, Impact_Score, Status, Is_Read, Created_At, Updated_At, Last_Seen_At, Source_Module, Meta_JSON.

### Customers (`sql.sql` ~237-255)
- PK on customer ID (see schema).
- Includes `Credit_Enabled bit NOT NULL DEFAULT 1`, `Credit_Limit decimal(18,2) NOT NULL DEFAULT 0.00`. **VERIFIED**.

### Products (`sql.sql` ~444+)
- PK `Pro_ID`. Includes pricing, barcode, group, unit references and expiry/batch-related fields (used by batch/expiry helpers and pages). **VERIFIED by usage + schema presence**.

### Sales / Sales_Detalis (`~611, ~627`)
- `Sales` PK `Order_ID` (manual). Stores customer, date, totals, payment/due (`Baky`).
- `Sales_Detalis` stores line items (product, qty, unit, price, tax, totals).

### Buy / Buy_Detalis (`~116, ~132`)
- Purchase header/lines; manual Order_ID.

### Returns / Returns_Detalis (`~571, ~587`)
- Returns header is IDENTITY Order_ID. Lines link return to source order/product.

### Stock_Movements (`~755-779`)
- `Movement_ID bigint IDENTITY` PK. Tracks product/store qty movement with type/reference/date metadata. **VERIFIED**.

### Accounting (`~156-175, ~384-429`)
- `ChartOfAccounts`: `Account_ID IDENTITY`, `Account_Code` UNIQUE.
- `Journal_Headers`: `Journal_ID IDENTITY`, UNIQUE (`Source_Type`, `Source_ID`) constraint (`UQ_Journal_Headers_SourceDoc`) to prevent duplicate posting per source doc. **VERIFIED**.
- `Journal_Lines`: `Journal_Line_ID IDENTITY`, links to Journal_ID/Account_ID, Debit/Credit.

### Treasury
- Vault: `Stock_Data`, `Stock_Insert` (IDENTITY), `Stock_Pull` (IDENTITY), `Stock_Transfire` (IDENTITY).
- Bank: `Bank`, `Bank_Insert` (IDENTITY), `Bank_Pull` (IDENTITY), `StockBank_Transfire` (IDENTITY).

### HR/Payroll
- `Employee` PK `Emp_ID`.
- `Employee_Salary` PK `Order_ID` manual.
- `Employee_SalaryMinus` IDENTITY with `Pay` yes/no semantics (see helper `employee_salary_minus_pay_label`).
- `Employee_BorrowMoney`, `Employee_BorrowItems` manual Order_ID.

### Permissions
- `User_*` tables store per-user permission columns (many bit/int flags). `Users` stores credentials.

## Data dictionary process note
A complete per-column dictionary for all 49 tables should be generated mechanically from `sql.sql` in a follow-up pass (recommended). Current catalog covers all table names and key constraints observed.
