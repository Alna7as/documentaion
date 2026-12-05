# AI Workflows

## Chat workflow
User message -> `ajax/ai_chat.php` -> AIGateway -> intent -> SQL/tool/LLM answer -> JSON -> frontend renders.

## Insights workflow
Scheduler/collectors/rules produce `InsightDTO` objects -> repository stores/dedupes in `AI_Insights` -> dashboard/notifications endpoints display -> actions mark read/resolve.

## Insights components (VERIFIED by file inventory)
- Collectors: Sales, Inventory, Finance, Security, Base.
- Rules: LowStock, StagnantStock, NegativeProfit, SalesDrop, LowLiquidity, UnusualOutflow, ExpenseRatio, CustomerDebt, SupplierPayable, DeletedInvoice, BackupMissing, RuleEngine.
- Repository: CRUD/status/count methods for insights.
- Scheduler: `shouldRun()`/`run()`/collectAllData().

## Operational cautions
- AI can read business data and create customers/suppliers/backup via tools. Requires strict permission hardening in rebuild.
- AI config currently contains secrets in file (see security audit).
