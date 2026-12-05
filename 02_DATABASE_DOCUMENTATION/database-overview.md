# Database Overview

## Engine & connection
- **Engine:** Microsoft SQL Server (T-SQL syntax, `GO`, `IDENTITY`, `[dbo]`, `sqlsrv` driver). **VERIFIED** (`sql.sql`, `config/database.php`).
- **Connection:** PDO DSN `sqlsrv:Server=...;Database=...;Encrypt=no;TrustServerCertificate=1`. **VERIFIED**.
- **Configured DB name:** `naseem_sales` (from config). **VERIFIED** (name only; credentials redacted elsewhere).

## Schema source
- Primary snapshot: `sql.sql` (1286 lines). Contains `CREATE TABLE` statements and many `INSERT` rows.
- Migrations: `config/migrate_db.php`, `config/create_insights_table.php`, `includes/migrations_batches.php` (exist; content-based impact needs review).

## Tables (49 in sql.sql)
AI_Insights, App_GeneralProgramSettings, Bank, Bank_Insert, Bank_Pull, Barcode_Print, Buy, Buy_Detalis, ChartOfAccounts, Customer_Money, Customer_Money_PaymentLog, Customer_Report, Customers, Deserved, Deserved_Type, Employee, Employee_BorrowItems, Employee_BorrowMoney, Employee_Salary, Employee_SalaryMinus, Journal_Headers, Journal_Lines, OrderPrintData, Products, Products_Group, Products_OutStore, Products_Qty, Products_Transfire, Products_Unit, Random_Barcode, Returns, Returns_Detalis, Sales, Sales_Detalis, Sales_Rb7h, Sanad_Kabd, Sanad_Sarf, Stock, Stock_Data, Stock_Insert, Stock_Movements, Stock_Pull, Stock_Transfire, StockBank_Transfire, Store, Supplier_Money, Supplier_Money_PaymentLog, Supplier_Report, Suppliers, Taxes_Report, Unit, User_BackUp, User_Buy, User_Customer, User_Deserved, User_Emp, User_Report, User_Return, User_Sale, User_Setting, User_StockBank, User_Supplier, Users.

## Structural observations
- **No FOREIGN KEY constraints** found in `sql.sql`. **VERIFIED** (grep). Referential integrity appears to be application-managed.
- **No stored procedures / triggers / views / DB functions** found in `sql.sql` header scan. **VERIFIED**.
- Many keys are manual (no IDENTITY) and code uses `next_table_id()`; some tables use IDENTITY. **VERIFIED**.
- Mixed naming conventions: some English, some Arabic transliteration (`Baky`, `Madfou3`, `Transfire`, `Rb7h`, `Deserved`).
- Some tables are logs/reports/snapshots (e.g., `*_Report`, `Sales_Rb7h`, `OrderPrintData`) — usage needs confirmation per page.

## Domain grouping
| Domain | Tables |
|---|---|
| Auth/Users/Permissions | Users, User_Setting, User_BackUp, User_Customer, User_Report, User_Supplier, User_Buy, User_Sale, User_Return, User_StockBank, User_Emp, User_Deserved |
| Products/Catalog | Products, Products_Group, Unit, Products_Unit, Barcode_Print, Random_Barcode |
| Inventory/Warehouses | Store, Products_Qty, Products_Transfire, Products_OutStore, Stock_Movements, Stock |
| Sales | Sales, Sales_Detalis, Sales_Rb7h, OrderPrintData |
| Purchases | Buy, Buy_Detalis |
| Returns | Returns, Returns_Detalis |
| Customers | Customers, Customer_Money, Customer_Money_PaymentLog, Customer_Report |
| Suppliers | Suppliers, Supplier_Money, Supplier_Money_PaymentLog, Supplier_Report |
| Treasury/Bank | Stock_Data, Stock_Insert, Stock_Pull, Stock_Transfire, Bank, Bank_Insert, Bank_Pull, StockBank_Transfire |
| Expenses/Taxes | Deserved_Type, Deserved, Sanad_Kabd, Sanad_Sarf, Taxes_Report |
| HR/Payroll | Employee, Employee_BorrowItems, Employee_BorrowMoney, Employee_Salary, Employee_SalaryMinus |
| Accounting | ChartOfAccounts, Journal_Headers, Journal_Lines |
| AI/Settings | AI_Insights, App_GeneralProgramSettings |
