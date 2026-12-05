# Module Dependency Order (Rebuild)

1. Foundation: config, auth/users/permissions, audit/logging.
2. Master data: units, groups, stores, products, customers, suppliers, employees.
3. Inventory core: Products_Qty, stock movements, batches/expiry.
4. Purchasing: buy invoices + stock-in + supplier balances.
5. Sales: sales invoices + stock-out + customer balances/credit.
6. Returns: sales/purchase returns + reversals.
7. Treasury & expenses: vault/bank/vouchers/expenses.
8. Accounting: chart of accounts + posting engine + journals/ledger.
9. Payroll: salaries/settlements + accounting postings.
10. Reports/dashboard: aggregates and exports.
11. AI assistant/insights: read models, tools, safeguards.
12. PWA/desktop/printing integrations.
