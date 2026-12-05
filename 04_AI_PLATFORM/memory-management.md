# Memory Management

## MemoryManager (VERIFIED)
- Stores conversation in PHP session (`$_SESSION` key for AI history).
- `append(text, sender)` adds user/model messages.
- `getHistory()` returns recent history.
- `clear()` resets history.

Implication: memory is per-session, server-side session storage; no long-term vector DB.
