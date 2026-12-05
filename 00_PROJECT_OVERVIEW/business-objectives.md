# Business Objectives (Inferred from Implementation)

> These objectives are **INFERRED** from implemented modules/screens/schema. They are not taken from a product spec in the repo.

1. **Control sales operations end-to-end** — create invoices, track customers/balances, print invoices, analyze sales/profit. Evidence: `pages/sales*.php`, `Sales*` tables.
2. **Control purchasing and supplier liabilities** — record purchases, manage suppliers, track due amounts. Evidence: `pages/purchases*.php`, `Buy*`, `Suppliers*`.
3. **Maintain accurate inventory across warehouses** — stock quantities per store/product, transfers, damaged goods, low-stock/expiry visibility. Evidence: `Products_Qty`, `Store`, `Stock_Movements`, warehouse pages.
4. **Support batch/expiry-aware product handling (FEFO-oriented capability)** — products carry `Expiry_Date`/batch fields; batch helpers exist. Evidence: `includes/batch_helpers.php`, `Products` columns, expiry pages. (Actual FEFO enforcement level: PARTIALLY VERIFIED.)
5. **Track cash/bank treasury movements** — vaults, deposits/withdrawals/transfers, balances and reports. Evidence: treasury pages/tables.
6. **Track expenses and tax vouchers** — deserved/expense types, vouchers, tax declaration. Evidence: expenses tables/pages.
7. **Manage HR basics and payroll effects** — employee records, borrow money/items, salary, deductions, settlement posting to accounting. Evidence: `Employee*` tables, payroll helpers/accounting posting.
8. **Provide accounting traceability** — auto-post source documents to double-entry journal (Chart of Accounts / Journal Headers/Lines). Evidence: `includes/accounting_journal.php`.
9. **Provide management visibility** — dashboard KPIs/charts/alerts and module reports. Evidence: `dashboard.php`, report pages.
10. **Assist operators with AI** — chat Q&A over business data and rule-based proactive insights. Evidence: `app/Platform/AI/*`.
11. **Support point-of-sale usability** — fast invoice screens, barcode/printing, desktop launcher, PWA shell. Evidence: sales pages, QZ/barcode/manifest/launcher.

## Non-goals / not evidenced
- E-commerce storefront, multi-company SaaS, manufacturing/MRP, CRM marketing automation, or external payment gateway processing — NOT evidenced.
