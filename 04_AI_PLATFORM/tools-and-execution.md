# Tools and Execution

## ToolExecutor (VERIFIED)
Supported tools (from code): 
- `search_products` (reads Products)
- `search_customers` (reads Customers)
- `search_suppliers` (reads Suppliers)
- `search_invoices` (reads Sales/Buy)
- `create_customer` (inserts Customers)
- `create_supplier` (inserts Suppliers)
- `backup_database` (backup action)

## Safety/behavior notes
- Tool name is parsed from model JSON; unknown tool returns error.
- SQL path in AIGateway allows SELECT-only and blocks dangerous keywords (`DROP, DELETE, UPDATE, INSERT, ALTER, TRUNCATE, EXEC, XP_`). **VERIFIED**.
- Still risky if SELECT exposes sensitive data or heavy queries; no row-level authorization. **RISK**.
