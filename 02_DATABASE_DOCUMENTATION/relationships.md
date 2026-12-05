# Relationships (Application-Level)

## Important note
`sql.sql` contains **no FOREIGN KEY constraints**. Relationships below are **INFERRED/VERIFIED by code usage** (column naming and joins/queries), not enforced by DB constraints.

## Core relationships

```mermaid
erDiagram
    Users ||--o{ User_Setting : "User_ID"
    Users ||--o{ User_Sale : "User_ID"
    Users ||--o{ User_Buy : "User_ID"

    Customers ||--o{ Sales : "Cust_ID/Name"
    Sales ||--o{ Sales_Detalis : "Order_ID"
    Products ||--o{ Sales_Detalis : "Pro_ID"
    Store ||--o{ Sales_Detalis : "Store_ID"

    Suppliers ||--o{ Buy : "Sup_ID/Name"
    Buy ||--o{ Buy_Detalis : "Order_ID"
    Products ||--o{ Buy_Detalis : "Pro_ID"

    Products ||--o{ Products_Qty : "Pro_ID"
    Store ||--o{ Products_Qty : "Store_ID"
    Products ||--o{ Stock_Movements : "Pro_ID"
    Store ||--o{ Stock_Movements : "Store_ID"

    Sales ||--o{ Returns : "source order (context)"
    Buy ||--o{ Returns : "source order (context)"
    Returns ||--o{ Returns_Detalis : "Order_ID"

    Customers ||--o{ Customer_Money : "Cust"
    Customers ||--o{ Customer_Money_PaymentLog : "Cust"
    Suppliers ||--o{ Supplier_Money : "Sup"
    Suppliers ||--o{ Supplier_Money_PaymentLog : "Sup"

    ChartOfAccounts ||--o{ Journal_Lines : "Account_ID"
    Journal_Headers ||--o{ Journal_Lines : "Journal_ID"

    Employee ||--o{ Employee_Salary : "Emp_ID"
    Employee ||--o{ Employee_BorrowMoney : "Emp_ID"
    Employee ||--o{ Employee_BorrowItems : "Emp_ID"
    Employee ||--o{ Employee_SalaryMinus : "Emp_ID"
```

## Relationship notes
- Sales/Buy to details: one-to-many by `Order_ID` (application-managed). **VERIFIED**.
- Product to store stock: many-to-many resolved by `Products_Qty`. **VERIFIED**.
- Accounting posting uses `Source_Type + Source_ID` uniqueness in `Journal_Headers` to avoid double posting. **VERIFIED**.
- Customer/Supplier money logs post to journal by source IDs. **VERIFIED** (`accounting_journal.php`).
- Treasury transfer tables link logical from/to accounts by ID/name columns (needs per-table confirmation). **PARTIALLY VERIFIED**.

## Integrity risk
Because FKs are not enforced in DB, orphan rows and inconsistent references are possible if application logic fails mid-operation. This is a major rebuild consideration.
