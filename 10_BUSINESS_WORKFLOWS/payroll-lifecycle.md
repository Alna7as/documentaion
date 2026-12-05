# Payroll Lifecycle

```mermaid
flowchart TD
A[Employee salary action] --> B[Collect salary, advances, deductions, item withdrawals]
B --> C[Compute net]
C --> D[Save Employee_Salary / related records]
D --> E[Post payroll accounting voucher]
E --> F[Optional reverse payroll voucher]
```
