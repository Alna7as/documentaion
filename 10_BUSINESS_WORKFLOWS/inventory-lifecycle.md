# Inventory Lifecycle

```mermaid
flowchart TD
A[Product exists in Products] --> B[Stock enters via purchase/adjustment]
B --> C[Products_Qty per store updated]
C --> D[Movements logged in Stock_Movements]
D --> E[Transfers/damaged-out adjust store qty]
E --> F[Sales/returns consume or restore qty]
F --> G[Low-stock/expiry reports and AI insights]
```
