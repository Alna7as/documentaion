# Treasury — Workflow
```mermaid
flowchart TD
A[Deposit/Withdraw/Transfer] --> B[Validate account/balance/amount]
B --> C[Insert movement row]
C --> D[Update balances]
D --> E[Report/statement]
```
