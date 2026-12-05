# Inventory — Workflows
```mermaid
flowchart TD
A[Transfer/Damaged action] --> B[Validate store/product/qty]
B --> C[Update Products_Qty]
C --> D[Insert transfer/out record]
D --> E[Insert Stock_Movements]
```
