# Tables Catalog (from sql.sql)

> Source: `sql.sql` CREATE TABLE statements. Status: VERIFIED for existence/names; column details summarized (see `complete-schema.md` for key tables and full SQL reference).

| Table | Purpose (inferred/verified) | PK (from schema) | Identity? | Key columns (high level) |
|---|---|---|---:|---|
| AI_Insights | AI insight notifications | ID | Yes | Fingerprint, Type, Severity, Status, Dates, Action_URL |
| App_GeneralProgramSettings | General app settings | (PK named) | No | settings fields |
| Bank | Bank accounts | (not explicit in snippet) | No | bank identity/balance data |
| Bank_Insert | Bank deposit transactions | Order_ID | Yes | Date, Amount, Bank/Stock refs |
| Bank_Pull | Bank withdrawal transactions | Order_ID | Yes | Date, Amount |
| Barcode_Print | Barcode print queue/data | (not explicit) | No | product/barcode fields |
| Buy | Purchase invoices header | Order_ID | No | Date, Supplier, totals, paid/due |
| Buy_Detalis | Purchase invoice lines | (composite/none explicit) | No | Order_ID, Pro_ID, Qty, Price, Tax |
| ChartOfAccounts | Chart of accounts | Account_ID | Yes | Account_Code unique, Name, Type |
| Customer_Money | Customer balance movements | (not explicit) | No | customer, amount, date |
| Customer_Money_PaymentLog | Customer payment log | Log_ID | Yes | customer, amount, date, notes |
| Customer_Report | Customer report snapshot | (not explicit) | No | report fields |
| Customers | Customer master | Cust_ID? (PK) | No | name, phone, address, Credit_Enabled, Credit_Limit |
| Deserved | Expense entries | Des_ID | No | type, amount, date, notes |
| Deserved_Type | Expense types | Des_ID | No | name |
| Employee | Employee master | Emp_ID | No | name, phone, salary, address |
| Employee_BorrowItems | Employee product withdrawals | Order_ID | No | Emp_ID, Pro_ID, Qty, Date |
| Employee_BorrowMoney | Employee cash advances | Order_ID | No | Emp_ID, amount, date |
| Employee_Salary | Salary payments | Order_ID | No | Emp_ID, salary, date, net |
| Employee_SalaryMinus | Salary deductions | Order_ID | Yes | Emp_ID, amount, Pay(yes/no) |
| Journal_Headers | Accounting journal header | Journal_ID | Yes | Journal_Date, Source_Type, Source_ID, Memo |
| Journal_Lines | Accounting journal lines | Journal_Line_ID | Yes | Journal_ID, Account_ID, Debit, Credit |
| OrderPrintData | Print payload/snapshot | (not explicit) | No | order print data |
| Products | Product master | Pro_ID | No | name, barcode, group, unit, prices, tax, expiry/batch fields |
| Products_Group | Product groups/categories | Group_ID | No | group name |
| Products_OutStore | Damaged/out-of-store records | Order_ID | Yes | product, qty, store, date |
| Products_Qty | Stock quantity per store/product | (not explicit) | No | Pro_ID, Store_ID, Qty |
| Products_Transfire | Warehouse transfer records | Order_ID | Yes | from/to store, product, qty, date |
| Products_Unit | Product-unit mapping | (not explicit) | No | product/unit relation |
| Random_Barcode | Random barcode storage | (not explicit) | No | barcode value |
| Returns | Returns header | Order_ID | Yes | return type/date/total refs |
| Returns_Detalis | Return lines | (not explicit) | No | return/order/product/qty/price |
| Sales | Sales invoices header | Order_ID | No | Date, Customer, totals, paid/due |
| Sales_Detalis | Sales invoice lines | (not explicit) | No | Order_ID, Pro_ID, Qty, Price, Tax |
| Sales_Rb7h | Sales profit snapshot | (not explicit) | No | profit values |
| Sanad_Kabd | Receipt voucher | Order_ID | No | amount/date/source |
| Sanad_Sarf | Payment voucher | Order_ID | No | amount/date/source |
| Stock | Stock movement legacy/table | (not explicit) | No | stock fields |
| Stock_Data | Cash vault accounts | Stock_ID | No | name/balance |
| Stock_Insert | Vault deposit | Order_ID | Yes | stock, amount, date |
| Stock_Movements | Inventory movement log | Movement_ID | Yes | Pro_ID, Store_ID, Qty, type, ref |
| Stock_Pull | Vault withdrawal | Order_ID | Yes | stock, amount, date |
| Stock_Transfire | Vault transfer | Order_ID | Yes | from/to stock, amount |
| StockBank_Transfire | Bank<->stock transfer | Order_ID | Yes | amount/date/refs |
| Store | Warehouses/stores | Store_ID | No | store name |
| Supplier_Money | Supplier balance movements | (not explicit) | No | supplier, amount, date |
| Supplier_Money_PaymentLog | Supplier payment log | Log_ID | Yes | supplier, amount, date |
| Supplier_Report | Supplier report snapshot | (not explicit) | No | report fields |
| Suppliers | Supplier master | Sup_ID | No | name, phone, address |
| Taxes_Report | Tax report records | Order_ID | Yes | tax fields |
| Unit | Units of measure | Unit_ID | No | unit name |
| User_BackUp | Backup permissions | (User_ID) | No | permission columns |
| User_Buy | Purchase permissions | (User_ID) | No | permission columns |
| User_Customer | Customer permissions | (User_ID) | No | permission columns |
| User_Deserved | Expense permissions | (User_ID) | No | permission columns |
| User_Emp | HR permissions | (User_ID) | No | permission columns |
| User_Report | Report permissions | (User_ID) | No | permission columns |
| User_Return | Return permissions | (User_ID) | No | permission columns |
| User_Sale | Sales permissions | (User_ID) | No | permission columns |
| User_Setting | Settings permissions | (User_ID) | No | permission columns |
| User_StockBank | Treasury/bank/stock permissions | (User_ID) | No | permission columns |
| User_Supplier | Supplier permissions | (User_ID) | No | permission columns |
| Users | Application users | (User_ID, inferred) | No | Username, Password, etc. |

## Notes
- "Not explicit" means PK/identity not fully confirmed from the truncated grep view; confirm in `sql.sql` for exact column. All tables exist per CREATE TABLE list.
- Several report/log tables may be denormalized snapshots.
