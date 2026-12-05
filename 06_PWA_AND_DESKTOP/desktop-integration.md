# Desktop Integration

## SellonaLauncher.cs (VERIFIED)
Windows C# launcher that:
- Starts Laragon if `laragon.exe` not running (hardcoded path `C:\laragon\laragon.exe`).
- Waits briefly for services.
- Opens app URL `http://sellona.test/` in Chrome or Edge using `--app=... --window-size=1280,800`.
- Falls back to default browser if Chrome/Edge not found.
- Attempts to prevent screen capture by calling `SetWindowDisplayAffinity(WDA_MONITOR)` on windows whose title contains sellona/سيلونا.

## Risks
- Hardcoded local paths/URL.
- Sleep-based startup race.
- Window title heuristic may miss/protect wrong windows.
- Screen-capture prevention is best-effort, not strong DRM.
