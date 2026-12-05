# Feature Implementation Checklist

## Foundation
- [ ] Session/auth with hashed passwords
- [ ] Permission system + admin UI
- [ ] Audit logging

## Masters
- [ ] Products/groups/units/barcodes/expiry
- [ ] Stores
- [ ] Customers/suppliers/employees

## Transactions
- [ ] Purchase invoice + print + stock-in + accounting
- [ ] Sales invoice + print + stock-out + credit + accounting
- [ ] Sales/purchase returns + reversals
- [ ] Treasury deposits/withdrawals/transfers
- [ ] Expenses/vouchers/tax
- [ ] Payroll/salary settlement

## Reporting
- [ ] Dashboard KPIs/charts
- [ ] Module reports and filters
- [ ] Accounting journal/ledger/source trace

## Integrations
- [ ] PDF/printing
- [ ] Barcode/QR
- [ ] QZ Tray (if required)
- [ ] AI chat with strict RBAC and safe query templates
- [ ] PWA shell

## Quality
- [ ] Migration scripts and reconciliation
- [ ] Concurrency/idempotency tests
- [ ] Security tests (auth, CSRF, XSS, SQLi, IDOR)
