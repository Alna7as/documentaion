# Accounting — Workflow
```mermaid
flowchart TD
A[Source document saved] --> B[Call accounting_post_*]
B --> C[Resolve account IDs from ChartOfAccounts]
C --> D[Build balanced debit/credit lines]
D --> E[Insert Journal_Header + Journal_Lines]
E --> F[Visible in journal/ledger/source screens]
```
