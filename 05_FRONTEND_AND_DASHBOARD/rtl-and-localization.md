# RTL and Localization

## RTL
- HTML root sets `lang="ar" dir="rtl"`. **VERIFIED** (`header.php`).
- Layout and sidebar include RTL-specific styling.

## Localization
- UI text is primarily Arabic hardcoded in PHP/HTML.
- Some internal codes/enums are English (e.g., accounting source types, AI intent names) and translated for display by helper maps.
- No i18n framework/message catalog; localization is manual/static. **VERIFIED**.
