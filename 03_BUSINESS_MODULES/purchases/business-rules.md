# Purchases — Business Rules
- Access gated by Buy permissions (`Buy`, `BuyReport`, etc.). **VERIFIED**.
- Purchase increases stock and may create/update batches. **PARTIALLY VERIFIED**.
- Supplier balance/due affected. **PARTIALLY VERIFIED**.
- Accounting posting via `accounting_post_purchase_invoice()`. **VERIFIED**.
- Manual ID generation via `next_table_id('Buy')` pattern. **VERIFIED by helper usage pattern**.
