# Prompts

## PromptManager (VERIFIED)
- Builds system prompt with Sellona identity (Arabic ERP assistant), business context, and module-specific instructions.
- Supports modules: Sales, Purchases, Inventory, Accounting, Customers, Suppliers, Employees, Reports, General.
- Includes instruction to be data-driven and use Arabic responses.

## IntentClassifier prompt
- Asks LLM to return one of: `chat`, `database_query`, `analysis`, `report`, `function_call`.
- Has keyword fallback if LLM fails.

## AIGateway internal prompts
- SQL generation prompt: generate SQL Server SELECT query only.
- Function-call prompt: return JSON tool call for available tools.
