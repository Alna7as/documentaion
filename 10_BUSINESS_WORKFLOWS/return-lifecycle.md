# Return Lifecycle

```mermaid
flowchart TD
A[Select return type: sales or purchase] --> B[Load original invoice]
B --> C[Select return lines/qty]
C --> D[Validate returnable qty]
D --> E[Save Returns + Returns_Detalis]
E --> F[Reverse stock effect]
F --> G[Update customer/supplier balance]
G --> H[Post return accounting journal]
H --> I[Print/report]
```
