# CSS and Design System

## Assets
- `assets/css/style.css` (main)
- `assets/css/dark-theme.css` (dark theme)
- `css/main.css` and other css folder assets
- Extensive inline styles in `includes/header.php` and `includes/sidebar.php`.

## Visual system (observed)
- RTL Arabic UI, Tajawal/Inter fonts.
- Card-based dashboard layout, light surfaces, indigo/purple accent (`#4f46e5`, `#6D5DFB`).
- Dark mode via `[data-theme='dark']` overrides.
- Preloader animation, glassmorphism topbar, premium dark sidebar.

## Maintainability note
Styling is fragmented across external CSS and large inline blocks; no documented design token build system.
