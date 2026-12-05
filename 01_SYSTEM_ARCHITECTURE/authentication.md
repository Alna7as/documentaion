# Authentication

## Mechanism (VERIFIED)
- **Session-based authentication** using PHP sessions.
- Session started in `config/config.php` with `cookie_httponly=true`, `cookie_secure` when HTTPS, `cookie_samesite=Lax`.
- Login handler: `login.php` (POST `username`, `password`).
- User lookup: `SELECT TOP 1 User_ID, Username, Password FROM Users WHERE Username = ?`.
- Password check: **direct plaintext string comparison** (`$pass !== $user['Password']`). **VERIFIED** (`login.php`).
- On success: sets `$_SESSION['user_id']`, `$_SESSION['username']`, calls `load_user_permissions()`, redirects to `dashboard.php`.
- Logout: `logout.php` clears session/cookie and redirects to login.
- Auth guard: `require_login()` redirects to `BASE_URL/login.php` when no `$_SESSION['user_id']`.

## Session payload
- `user_id` (int)
- `username` (string)
- `user_perms` (flattened permission map: column => 0/1)

## Security observations
- Passwords appear stored/compared in plaintext (no `password_hash`/`password_verify`). **HIGH RISK**.
- No rate limiting / lockout / CAPTCHA on login. **RISK**.
- No MFA. **RISK**.
- Session regeneration on login not observed in inspected snippet. **NEEDS_MANUAL_REVIEW**.

## Evidence
- `config/config.php`
- `login.php`
- `includes/auth.php`
- `logout.php`
