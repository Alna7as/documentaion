# Third-Party Dependencies

## PHP (composer.json)
- `dompdf/dompdf:^3.1` (VERIFIED)

## PHP code references not declared in composer.json
- `PhpOffice\PhpSpreadsheet` used by product import/export pages. **RISK: dependency mismatch**.

## Frontend/runtime
- Google Fonts CDN.
- Possible chart/barcode JS libraries in assets/pages (NEEDS_MANUAL_REVIEW inventory).

## Node
- `node_modules/` present; package intent not fully documented. **PARTIALLY VERIFIED**.
