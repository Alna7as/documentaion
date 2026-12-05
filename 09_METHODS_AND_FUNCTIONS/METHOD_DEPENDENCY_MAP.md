# Method Dependency Map

## Core dependencies (VERIFIED)
- `login.php` -> `db()` -> `Users` table -> `load_user_permissions()` -> session.
- `require_perm()` -> `require_login()` + `has_perm()`.
- `has_perm()` -> `load_user_permissions()` lazily.
- `AIGateway::ask()` -> MemoryManager/IntentClassifier/PromptManager/ContextManager/ModelRouter/Provider/ToolExecutor/ResponseFormatter.
- `OpenRouterProvider::call()` -> `executeRequest()` (cURL HTTP).
- `SalesInvoice::stream()` -> `renderHtml()` + `PdfService::stream()`.
- `PdfService::stream()` -> `createDompdf()`.

## Business posting hub
- `accounting_post_*()` -> `accounting_get_account_id()` + `accounting_round_money()` + `accounting_create_journal()` + source table reads.
- Sales/Purchase/Return/Payment flows (pages/helpers) -> accounting_post_* (integration points).

## Risky dependency
- LLM-generated SQL/function JSON -> execution path (AIGateway/ToolExecutor) -> DB/filesystem.
