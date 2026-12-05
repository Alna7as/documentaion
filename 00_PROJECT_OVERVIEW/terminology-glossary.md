# Terminology Glossary (Observed)

| Term (UI/Code) | Meaning (evidence-based) | Evidence |
|---|---|---|
| Sellona / سيلونا | Product/brand name | header/sidebar/manifest |
| Order_ID (Sales/Buy) | Invoice/order identifier (manual/next-id in code for some tables) | `Sales`, `Buy`, `next_table_id()` |
| Baky / باقي | Remaining due amount (accounts receivable/payable remainder) | `Sales`, `Buy`, customer/supplier logic |
| Madfou3 / مدفوع | Paid amount | `Returns` schema etc. |
| Sanad Kabd / سند قبض | Receipt voucher | `Sanad_Kabd`, expenses pages |
| Sanad Sarf / سند صرف | Disbursement voucher | `Sanad_Sarf` |
| Deserved / مستحقات | Expense/deserved entry | `Deserved`, `Deserved_Type` |
| Stock / خزنة | Cash vault (not inventory stock) | `Stock_Data`, `Stock_*` treasury tables |
| Bank / بنك | Bank account | `Bank` tables |
| Store / مخزن | Warehouse/store | `Store` table, warehouse pages |
| Products_Qty | Per-store product quantity record | schema |
| Stock_Movements | Inventory movement log | schema, `includes/stock_movements.php` |
| Transfire | Transfer (transliteration used in code) | table/page names |
| Gard / جرد | Inventory count/audit | sidebar permission/name |
| RB7H / ربح | Profit | `sales-profit-report.php`, `SaleRb7h` perm |
| FEFO | First-Expire-First-Out (investigation lead) | batch helpers/expiry fields; enforcement PARTIALLY VERIFIED |
| QZ Tray | Local printing service integration | `qz-*.php` |
| Insights | AI-generated proactive notifications | `AI_Insights` table, Insights classes |
