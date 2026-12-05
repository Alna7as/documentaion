# External Services

| Service | Purpose | Evidence | Status |
|---|---|---|---|
| OpenRouter-compatible AI endpoint | AI chat completions | `config/ai.php`, `OpenRouterProvider.php` | VERIFIED |
| Groq endpoint (in Provider class) | Alternate AI provider implementation | `app/Platform/AI/Provider.php` | VERIFIED in code |
| Google Fonts CDN | UI fonts | `includes/header.php` | VERIFIED |
| QZ Tray (local service) | Printing trust/signing | `pages/qz-*.php` | PARTIALLY VERIFIED |

No other external SaaS integrations found.
