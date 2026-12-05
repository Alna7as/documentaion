# Returns — Workflow
```mermaid
flowchart TD
A[Open returns page] --> B[Load original Sales/Buy invoice]
B --> C[Select return items/qty]
C --> D[Insert Returns + Returns_Detalis]
D --> E[Adjust stock/movements]
E --> F[Adjust customer/supplier balances]
F --> G[Post accounting reversal/return journal]
```
