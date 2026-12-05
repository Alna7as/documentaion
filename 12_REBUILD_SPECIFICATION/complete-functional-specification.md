# Complete Functional Specification (Technology-Independent)

## 1. System goal
Rebuild Sellona as an ERP/POS system covering sales, purchases, returns, inventory, products, warehouses, customers, suppliers, treasury, expenses, HR/payroll, accounting, reporting, and AI-assisted operations.

## 2. Core functional domains
1. **Identity & Access**: user login/logout, session, per-permission access control, permission admin.
2. **Catalog**: products, groups, units, barcodes, expiry/batches.
3. **Inventory**: multi-store stock, transfers, damaged-out, movement log, low-stock/expiry monitoring.
4. **Sales**: invoice creation/edit/manage (as implemented), pricing/tax/discount, payment/due, print/PDF, reports, profit.
5. **Purchases**: supplier invoices, stock-in, due/payment, reports, print/PDF.
6. **Returns**: sales/purchase returns linked to source invoices with stock/financial reversals.
7. **Customers/Suppliers**: master data, balances, credit limits (customer), payment logs.
8. **Treasury**: cash vaults/banks, deposit/withdraw/transfer, balances/reports.
9. **Expenses**: expense types, vouchers, tax declaration.
10. **HR/Payroll**: employees, advances, product withdrawals, salary calculation/payment, settlement.
11. **Accounting**: chart of accounts, automatic double-entry journal posting from source docs, ledger/journal/source views.
12. **Dashboard/Reports**: KPIs, charts, operational and financial reports.
13. **AI**: chat assistant over business data; rule-based proactive insights.
14. **PWA/Printing/Desktop**: installable shell, print/PDF, QZ Tray signing, desktop launcher.

## 3. Functional parity rule
Rebuild must preserve observable business outcomes of the current system, except where a documented defect is intentionally corrected (defects must be listed in migration notes).

## 4. Cross-module invariants
- Every stock-affecting document must update store stock and create movement trace.
- Every financial source document must be traceable to accounting journal (where posting exists).
- Customer/supplier balances must reconcile with invoices/payments/returns.
- Permission checks must be enforced server-side for every action.

## 5. Evidence
Specification derived from `pages/`, `includes/`, `app/`, `sql.sql`, and `config/`.
