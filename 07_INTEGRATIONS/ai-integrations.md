# AI Integrations

- AI chat: frontend/AJAX -> AIGateway -> OpenRouterProvider.
- Configured endpoint: OpenRouter chat completions.
- Model routing per task configured in `config/ai.php`.
- Insights system uses internal DB data + rule engine; formatting may also use provider.
- Sensitive API keys are stored in `config/ai.php` (risk).
