# Models and Routing

## ModelRouter (VERIFIED)
- Loads `config/ai.php`.
- `getModelForTask(task)` returns configured task model or default.
- Task map includes: chat, analysis, sql, reasoning, coding, general.

## AIGateway usage
- Classifies intent then selects task:
  - database_query -> sql model
  - function_call -> coding model
  - analysis/report -> analysis model
  - chat/general -> chat model
- Passes selected model to provider `call()`.
