# Context Management

## ContextManager (VERIFIED)
`getSystemContext($currentModule)` returns:
- user: current username
- date/day
- recent_sales (last 5 from Sales)
- low_stock (top 5 from Products/Products_Qty where low)
- balances summary (customer/supplier due aggregates)
- current_module

Used to ground AI responses in live ERP data.
