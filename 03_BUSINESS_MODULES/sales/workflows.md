# Sales — Workflows

## Create sales invoice (high level)
1. User opens `pages/sales.php` (authorized).
2. UI loads products/customers/store context.
3. User adds line items, quantities, prices/discount/tax (inline JS/PHP logic).
4. Submit: server validates, computes totals, writes `Sales` + `Sales_Detalis`.
5. Stock decremented / movements recorded; batch/expiry allocation applied where used.
6. Customer due/balance updated where applicable.
7. Accounting journal posted (`accounting_post_sales_invoice`).
8. Print/PDF available via invoice print path.

```mermaid
flowchart TD
A[Open sales.php] --> B[Add items/customer/payment]
B --> C[POST save]
C --> D[Validate + calc totals]
D --> E[Insert Sales + Sales_Detalis]
E --> F[Update Products_Qty / Stock_Movements / Batches]
F --> G[Update customer money/credit]
G --> H[Post accounting journal]
H --> I[Print/PDF]
```
