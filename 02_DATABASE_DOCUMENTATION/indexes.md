# Indexes

## Observed in `sql.sql`
- Primary key clustered indexes are created implicitly/explicitly with PK constraints on many tables (e.g., AI_Insights, Bank_Insert, ChartOfAccounts, Journal_Headers, Journal_Lines, Stock_Movements, etc.). **VERIFIED**.
- Unique nonclustered indexes/constraints observed:
  - `AI_Insights.Fingerprint` UNIQUE NONCLUSTERED.
  - `ChartOfAccounts.Account_Code` UNIQUE.
  - `Journal_Headers (Source_Type, Source_ID)` UNIQUE (`UQ_Journal_Headers_SourceDoc`). **VERIFIED**.

## Not observed
- No explicit non-PK performance indexes were identified in the scanned schema sections. **PARTIALLY VERIFIED** (full sql.sql may include more; manual review recommended).

## Rebuild recommendation (PROPOSED)
Add indexes for frequent lookup paths: Sales.Date/Cust_ID, Sales_Detalis.Order_ID/Pro_ID, Buy.Date/Sup_ID, Products.Barcode/Pro_Name, Products_Qty(Pro_ID,Store_ID), Stock_Movements(Pro_ID,Store_ID,Date), Journal_Lines(Journal_ID,Account_ID), Customer/Supplier money logs by entity+date.
