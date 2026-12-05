# File Upload Audit

## Observed candidates
- Product import (`pages/product-import.php`, `js/product-import.js`) likely handles file upload/parsing. **PARTIALLY VERIFIED**.
- `store-logo.php` may handle logo/image upload. **NEEDS_MANUAL_REVIEW**.

## Risks to verify
- File type/extension/MIME validation.
- Storage outside web root or protected access.
- Filename sanitization/path traversal.
- Size limits.
- Spreadsheet formula/macro injection considerations.
