# AI Providers

## Config (`config/ai.php`) — VERIFIED
- `provider`: openrouter
- `endpoint`: `https://openrouter.ai/api/v1/chat/completions`
- `model`: `meta-llama/llama-3.3-70b-instruct`
- `fallback_model`: `google/gemini-2.5-flash`
- task models configured for chat/analysis/sql/reasoning/coding/general.
- contains `api_key` and `api_key_secondary` values in file (**sensitive; not reproduced here**).

## OpenRouterProvider
- Uses OpenAI-compatible chat completions payload.
- Adds headers: Authorization Bearer, Content-Type, HTTP-Referer (`http://sellona.test`), X-Title `Sellona ERP`.
- 30s timeout, SSL verify disabled (`CURLOPT_SSL_VERIFYPEER false`). **RISK**.
- Throws on missing key/curl error/non-200/invalid response.

## Provider (Groq-style)
- Also implements `AIProviderInterface`.
- Default model/endpoint point to Groq (`llama-3.3-70b-versatile`, `api.groq.com`).
- Has fallback key/model behavior and SSL verify disabled. **VERIFIED by code inspection summary**.

## Note
Config naming is mixed (OpenRouter endpoint but key naming/values may correspond to Groq-style key format) — NEEDS_MANUAL_REVIEW.
