# Device Communication

## Observed
- QZ Tray integration endpoints: `pages/qz-get-certificate.php`, `pages/qz-sign-message.php` for certificate/signing flow.
- `storage/keys/` contains certificate/private key files used by QZ signing (sensitive).

## Not evidenced
- Direct serial/USB scanner driver integration in backend; barcode scanning likely via keyboard wedge/browser input.
