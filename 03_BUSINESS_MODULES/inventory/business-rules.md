# Inventory — Business Rules
- Stock is tracked per product per store (`Products_Qty`). **VERIFIED**.
- Movements should be logged in `Stock_Movements`. **VERIFIED**.
- Transfers move qty between stores; damaged-out removes qty with reason/log. **PARTIALLY VERIFIED**.
- Batch/expiry helpers support expiry-aware allocation. **VERIFIED by helper file presence**.
