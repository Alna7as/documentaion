# Sales Lifecycle

```mermaid
flowchart TD
A[Create/prepare sale in sales.php] --> B[Select customer/products/store/qty/prices]
B --> C[Validate stock/credit/inputs]
C --> D[Save Sales header + Sales_Detalis]
D --> E[Deduct Products_Qty / allocate batches]
E --> F[Log Stock_Movements]
F --> G[Update customer due/credit/payment logs]
G --> H[Post accounting journal]
H --> I[Print/PDF invoice]
I --> J[Reports/dashboard reflect sale]
```

Key effects: inventory down, AR/cash up per payment mode, accounting journal entry, optional customer balance change.
