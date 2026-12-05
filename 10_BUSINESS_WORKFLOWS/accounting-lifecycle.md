# Accounting Lifecycle

```mermaid
flowchart TD
A[Business event: sale/purchase/return/payment/payroll] --> B[accounting_post_* function]
B --> C[Load source document data]
C --> D[Resolve ChartOfAccounts IDs]
D --> E[Build debit/credit lines]
E --> F[Insert Journal_Headers/Journal_Lines]
F --> G[Journal/Ledger/Source screens display]
```

Uniqueness: Journal_Headers unique by Source_Type+Source_ID.
