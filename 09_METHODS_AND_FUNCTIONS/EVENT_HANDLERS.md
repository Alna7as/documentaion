# Event Handlers

## Browser / SW
- `sw.js`: `self.addEventListener('install'| 'activate'| 'fetch')`.
- Page inline JS: click/submit/change handlers for forms, invoice rows, filters, modals (NEEDS_MANUAL_REVIEW for per-page map).

## Server-side "handlers"
- PHP page scripts act as request handlers for GET/POST.
- AJAX handlers: `ajax/ai_chat.php`, `ajax/dashboard_charts.php`, `ajax/get_notifications.php`, `ajax/insight_actions.php`, `ajax/get_system_status.php`.

## Desktop
- `SellonaLauncher.cs` `Main()` and `ProtectAppWindow()` orchestrate local process/window behavior.
