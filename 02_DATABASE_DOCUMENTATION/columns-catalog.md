# Columns Catalog (Key Tables)

> DRAFT/PARTIALLY VERIFIED. This catalog lists key columns for core tables based on `sql.sql` inspection and code usage. For exhaustive per-column null/default metadata for all 49 tables, parse `sql.sql` directly (source of truth).

## AI_Insights
ID (PK, identity), Fingerprint (unique), Insight_Type, Category, Severity, Title, Description, Recommended_Action, Action_URL, Impact_Score, Status, Is_Read, Created_At, Updated_At, Last_Seen_At, Source_Module, Meta_JSON.

## Users
User_ID (key, used by auth/permissions), Username, Password (plaintext compared by login), plus profile fields as per schema. **VERIFIED by login query**.

## User_* permission tables
User_ID + permission flag columns (bit/int). Columns are loaded dynamically into session (`SELECT *` then flatten except User_ID). **VERIFIED**.

## Customers
Cust_ID, Cust_Name, Phone, Address, Notes/other fields, Credit_Enabled (bit, default 1), Credit_Limit (decimal 18,2 default 0). **VERIFIED**.

## Suppliers
Sup_ID, Sup_Name, Phone, Address/contact fields. **VERIFIED by naming/usage**.

## Products
Pro_ID, Pro_Name, Barcode, Group_ID/Group_Name linkage, Unit, Buy_Price/Sale_Price/Tax-related fields, Main_Store/Qty-related fields, Expiry_Date and batch-related columns used by batch helpers and expiry pages. **PARTIALLY VERIFIED** (exact full list in `sql.sql`).

## Products_Qty
Pro_ID, Store_ID, Qty (store-level stock). **VERIFIED by usage**.

## Store
Store_ID, Store_Name. **VERIFIED**.

## Sales
Order_ID (manual), Date, Cust_ID/Cust_Name, Total/Tax/Discount/Net/Madfou3/Baky/User/Store related fields. **PARTIALLY VERIFIED**.

## Sales_Detalis
Order_ID, Pro_ID, Pro_Name, Qty, Unit, Price, Tax_Value/Price_Tax/Total, Store/Batch refs. **PARTIALLY VERIFIED**.

## Buy
Order_ID (manual), Date, Sup_ID/Sup_Name, totals, paid/due. **PARTIALLY VERIFIED**.

## Buy_Detalis
Order_ID, Pro_ID, Qty, Price, Tax/Total, Store/Batch refs. **PARTIALLY VERIFIED**.

## Returns / Returns_Detalis
Returns: Order_ID identity, Date, Type (sales/purchase return context), source invoice refs, totals. Returns_Detalis: line refs to product/qty/price/tax. **PARTIALLY VERIFIED**.

## Stock_Movements
Movement_ID identity, Pro_ID, Store_ID, Qty_Change/Qty, Movement_Type/Ref_Type/Ref_ID/Date/Notes/User. **PARTIALLY VERIFIED** (exact names in sql.sql).

## Accounting
ChartOfAccounts(Account_ID identity, Account_Code unique, Account_Name, Account_Type/Parent/IsActive).
Journal_Headers(Journal_ID identity, Journal_Date, Source_Type, Source_ID, Memo, Created_By, unique Source_Type+Source_ID).
Journal_Lines(Journal_Line_ID identity, Journal_ID, Account_ID, Debit, Credit, Line_Ref/Memo). **VERIFIED**.

## Treasury
Stock_Data(Stock_ID, Stock_Name, Balance). Bank similar. Stock_Insert/Pull/Transfire and Bank_Insert/Pull/Transfire carry Order_ID identity, amount, date, from/to refs. **PARTIALLY VERIFIED**.

## HR/Payroll
Employee(Emp_ID, Emp_Name, Phone, Salary, Address...). Employee_BorrowMoney(Order_ID, Emp_ID, Amount, Date...). Employee_BorrowItems(Order_ID, Emp_ID, Pro_ID, Qty...). Employee_Salary(Order_ID, Emp_ID, Salary/Net/Date...). Employee_SalaryMinus(Order_ID identity, Emp_ID, Amount, Pay yes/no, Date). **PARTIALLY VERIFIED**.

## Expenses
Deserved_Type(Des_ID, Name). Deserved(Des_ID, Type, Amount, Date, Notes). Sanad_Kabd/Sanad_Sarf(Order_ID, Amount, Date, Name/Notes). Taxes_Report(Order_ID identity, tax fields). **PARTIALLY VERIFIED**.

## Notes
- Code uses both English and Arabic/Arabic-transliterated column names; use actual names from `sql.sql` when rebuilding mappings.
- Some pages use dynamic SQL selecting `*`; rebuild spec should pin explicit column contracts.
