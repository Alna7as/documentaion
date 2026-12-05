# Dashboard

## Entry
`dashboard.php` (~2939 lines) — main authenticated landing page.

## Observed capabilities
- KPI/stat cards (sales, purchases, balances, inventory/expiry alerts).
- Charts (via dashboard JS + `ajax/dashboard_charts.php`).
- AI insights widget (`App\Platform\AI\Insights\Widgets\InsightsWidget`).
- Onboarding/status bar elements (`includes/onboarding_widget.php`, `render_app_status_bar`).
- Permission-sensitive quick actions/navigation.

## Data sources
Reads multiple business tables (Sales/Buy/Returns/Products/Customers/Suppliers/Stock etc.) and insight cache/data.
