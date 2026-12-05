# Warehouse Transfer Lifecycle

```mermaid
flowchart TD
A[warehouse-transfer.php] --> B[Select from-store, to-store, product, qty]
B --> C[Validate availability]
C --> D[Decrease source Products_Qty]
D --> E[Increase destination Products_Qty]
E --> F[Insert Products_Transfire record]
F --> G[Insert Stock_Movements]
```
