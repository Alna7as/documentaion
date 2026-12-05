# AI Platform — Architecture

## Components (VERIFIED)
- Endpoint: `ajax/ai_chat.php` (POST JSON `{message, module}`; requires login).
- Orchestrator: `App\Platform\AI\AIGateway`.
- Intent classification: `IntentClassifier` (LLM-based, with keyword fallback).
- Provider abstraction: `AIProviderInterface`, `OpenRouterProvider`, `Provider` (Groq-like implementation).
- Routing: `ModelRouter` picks model per task.
- Context: `ContextManager` builds DB/business context.
- Prompts: `PromptManager`.
- Memory: `MemoryManager` (session conversation history).
- Tool execution: `ToolExecutor`.
- Response formatting: `ResponseFormatter`.
- Insights subsystem: `app/Platform/AI/Insights/*` (collectors, rules, repository, scheduler, formatter, widgets).

## Flow
```mermaid
flowchart TD
A[ajax/ai_chat.php] --> B[AIGateway::ask]
B --> C[MemoryManager append/get]
B --> D[IntentClassifier::classify]
D --> E{intent}
E -->|database_query| F[LLM generates SQL]
F --> G[isSafeSql + PDO SELECT]
E -->|function_call| H[LLM JSON tool call]
H --> I[ToolExecutor::execute]
E -->|analysis/report/general| J[ContextManager + PromptManager + Provider]
G --> K[ResponseFormatter]
I --> K
J --> K
K --> L[JSON response]
```
