# Purchases — Workflow
```mermaid
flowchart TD
A[Open purchases.php] --> B[Select supplier/items]
B --> C[POST save]
C --> D[Insert Buy + Buy_Detalis]
D --> E[Increase Products_Qty / Stock_Movements / batches]
E --> F[Update supplier due]
F --> G[Post accounting journal]
G --> H[Print]
```
