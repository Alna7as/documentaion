# Foreign Keys

## Finding
**No FOREIGN KEY constraints were found in `sql.sql`.**  
Evidence: grep for `FOREIGN KEY|REFERENCES` returned only table header matches and no FK definitions.

## Implication
- Referential integrity is enforced (if at all) in PHP application code.
- Deleting/updating master records may orphan detail rows unless code prevents it.
- Rebuild should define explicit foreign keys (PROPOSED) based on relationships documented in `relationships.md`.

## Application-level reference map (to implement as FKs in rebuild)
- Sales_Detalis.Order_ID -> Sales.Order_ID
- Buy_Detalis.Order_ID -> Buy.Order_ID
- Returns_Detalis.Order_ID -> Returns.Order_ID
- Products_Qty.Pro_ID -> Products.Pro_ID
- Products_Qty.Store_ID -> Store.Store_ID
- Stock_Movements.Pro_ID -> Products.Pro_ID
- Stock_Movements.Store_ID -> Store.Store_ID
- Journal_Lines.Journal_ID -> Journal_Headers.Journal_ID
- Journal_Lines.Account_ID -> ChartOfAccounts.Account_ID
- Customer_Money/PaymentLog customer ref -> Customers
- Supplier_Money/PaymentLog supplier ref -> Suppliers
- Employee_* Emp_ID -> Employee.Emp_ID

Status: PROPOSED mapping (based on observed usage; confirm exact column names before enforcing).
