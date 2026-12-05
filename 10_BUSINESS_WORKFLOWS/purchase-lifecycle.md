# Purchase Lifecycle

```mermaid
flowchart TD
A[Create purchase in purchases.php] --> B[Select supplier/items/store]
B --> C[Validate inputs]
C --> D[Save Buy + Buy_Detalis]
D --> E[Increase Products_Qty / batches]
E --> F[Log Stock_Movements]
F --> G[Update supplier due/payment]
G --> H[Post accounting journal]
H --> I[Print/report]
```
