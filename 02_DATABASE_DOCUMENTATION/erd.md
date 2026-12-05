# ERD

> Logical ERD based on verified table names and application-level relationships. No DB foreign keys exist in `sql.sql` (relationships inferred from code usage).

```mermaid
erDiagram
    USERS ||--o{ USER_SETTING : has
    USERS ||--o{ USER_SALE : has
    USERS ||--o{ USER_BUY : has
    USERS ||--o{ USER_RETURN : has
    USERS ||--o{ USER_STOCKBANK : has
    USERS ||--o{ USER_CUSTOMER : has
    USERS ||--o{ USER_SUPPLIER : has
    USERS ||--o{ USER_EMP : has
    USERS ||--o{ USER_DESERVED : has
    USERS ||--o{ USER_REPORT : has
    USERS ||--o{ USER_BACKUP : has

    PRODUCTS_GROUP ||--o{ PRODUCTS : categorizes
    UNIT ||--o{ PRODUCTS : measures
    PRODUCTS ||--o{ PRODUCTS_QTY : stocked_as
    STORE ||--o{ PRODUCTS_QTY : holds
    PRODUCTS ||--o{ STOCK_MOVEMENTS : moves
    STORE ||--o{ STOCK_MOVEMENTS : at

    CUSTOMERS ||--o{ SALES : places
    SALES ||--o{ SALES_DETALIS : contains
    PRODUCTS ||--o{ SALES_DETALIS : sold
    SALES ||--o{ SALES_RB7H : profit

    SUPPLIERS ||--o{ BUY : supplies
    BUY ||--o{ BUY_DETALIS : contains
    PRODUCTS ||--o{ BUY_DETALIS : purchased

    SALES ||--o{ RETURNS : source
    BUY ||--o{ RETURNS : source
    RETURNS ||--o{ RETURNS_DETALIS : contains

    CUSTOMERS ||--o{ CUSTOMER_MONEY : balance
    CUSTOMERS ||--o{ CUSTOMER_MONEY_PAYMENTLOG : pays
    SUPPLIERS ||--o{ SUPPLIER_MONEY : balance
    SUPPLIERS ||--o{ SUPPLIER_MONEY_PAYMENTLOG : pays

    CHARTOFACCOUNTS ||--o{ JOURNAL_LINES : posted_to
    JOURNAL_HEADERS ||--o{ JOURNAL_LINES : has

    EMPLOYEE ||--o{ EMPLOYEE_SALARY : paid
    EMPLOYEE ||--o{ EMPLOYEE_BORROWMONEY : borrows
    EMPLOYEE ||--o{ EMPLOYEE_BORROWITEMS : withdraws
    EMPLOYEE ||--o{ EMPLOYEE_SALARYMINUS : deducted

    STOCK_DATA ||--o{ STOCK_INSERT : deposit
    STOCK_DATA ||--o{ STOCK_PULL : withdraw
    BANK ||--o{ BANK_INSERT : deposit
    BANK ||--o{ BANK_PULL : withdraw
```
