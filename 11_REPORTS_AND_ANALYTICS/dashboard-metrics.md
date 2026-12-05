# Dashboard Metrics

Source: `dashboard.php`, `ajax/dashboard_charts.php`, `includes/app_helpers.php`.

## Observed metric categories
- Sales totals/counts and recent sales.
- Purchase totals/counts.
- Customer/supplier balances.
- Product/stock counts and low-stock/expiry alerts.
- Treasury balances (where surfaced).
- AI insights counts (unread/critical/today).

## Expiry metrics (VERIFIED helpers)
- `get_product_expiry_dashboard_stats()`
- `get_product_expiry_status_bar_data()`
- `get_app_status_bar_items()`

## Notes
Exact KPI formulas and chart series require line-level extraction from `dashboard.php` (large). PARTIALLY VERIFIED.
