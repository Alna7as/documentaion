# Dependency Map (High-Level)

## Runtime dependencies
```mermaid
flowchart LR
    Browser[Browser RTL UI] --> PHP[PHP App - page scripts]
    PHP --> DB[(SQL Server)]
    PHP --> FS[Local FS: storage/logs/keys/assets]
    PHP --> Dompdf[Dompdf]
    PHP --> OR[OpenRouter/Groq API]
    Browser --> QZ[QZ Tray local]
    Launcher[SellonaLauncher.cs] --> Browser
```

## Internal module dependencies (observed)
- Sales -> Products/Products_Qty, Customers, Stock_Movements, Batch helpers, Accounting posting, Sales invoice template/print.
- Purchases -> Products/Products_Qty, Suppliers, Stock_Movements, Batch helpers, Accounting posting.
- Returns -> Sales/Buy details, Products_Qty, Stock_Movements, Accounting reversal/posting.
- Inventory/Warehouses -> Store, Products_Qty, Stock_Movements, Batch helpers.
- Treasury -> Stock_Data/Bank/Stock_* tables, Treasury helpers, sometimes accounting (manual review needed).
- Expenses -> Deserved/Sanad/Taxes tables.
- HR/Payroll -> Employee* tables, Employee settlement helper, Accounting payroll posting.
- Customers/Suppliers money logs -> accounting journal posting.
- Dashboard/Reports -> reads across most tables.
- AI -> reads context from DB; ToolExecutor can write Customers/Suppliers and run backup; AIGateway can execute SELECT SQL.

## Code dependency hubs
- `bootstrap.php` is the universal entry dependency.
- `includes/auth.php` + `includes/app_helpers.php` are universal helpers.
- `includes/accounting_journal.php` is a critical integration hub for financial side effects.
- `includes/stock_movements.php` and `includes/batch_helpers.php` are critical for inventory integrity.
