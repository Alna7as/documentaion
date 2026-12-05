# Intent Classification

## IntentClassifier (VERIFIED)
- Uses AI provider to classify message into fixed intents.
- Normalizes/validates returned label.
- Fallback heuristic based on Arabic/English keywords (e.g., report/تحليل, how many/كم, create/add/أنشئ).

## Intents
`chat`, `database_query`, `analysis`, `report`, `function_call`.
