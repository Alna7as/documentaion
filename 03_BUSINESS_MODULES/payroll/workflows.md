# Payroll — Workflow
```mermaid
flowchart TD
A[Select employee/period] --> B[Collect salary/deductions/advances]
B --> C[Compute net]
C --> D[Save salary record]
D --> E[Post payroll accounting voucher]
E --> F[Optional reversal]
```
