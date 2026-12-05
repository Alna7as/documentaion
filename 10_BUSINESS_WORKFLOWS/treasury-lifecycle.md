# Treasury Lifecycle

```mermaid
flowchart TD
A[Deposit/withdraw/transfer request] --> B[Validate account and amount]
B --> C[Insert movement table row]
C --> D[Update vault/bank balance]
D --> E[Treasury reports/balances reflect change]
```
