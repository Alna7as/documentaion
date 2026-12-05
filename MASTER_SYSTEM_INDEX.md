# MASTER SYSTEM INDEX

**Status legend:** NOT_STARTED | IN_PROGRESS | DRAFT | VERIFIED | NEEDS_MANUAL_REVIEW  
**Last inventory refresh:** 2026-12-05 (static repo inspection)

## Repository inventory (evidence)
- Non-vendor/non-node_modules files (approx, from `find`): **931** files.
- Top-level app areas: `pages/` (74 files), `includes/` (29), `ajax/` (5), `app/` (43 PHP files incl. AI/Insights/Templates/Services), `config/` (9), `js/` (1), `assets/`, `css/`, root entry pages (`index.php`, `dashboard.php`, `login.php`, `logout.php`, `404.php`, marketing/article pages), `sql.sql`.
- Database schema source: `sql.sql` (1286 lines, 49 `CREATE TABLE` statements, 0 views/procedures/functions/triggers detected by header scan). Migrations: `config/migrate_db.php`, `config/create_insights_table.php`, `includes/migrations_batches.php`.
- PHP runtime deps: `composer.json` requires `dompdf/dompdf ^3.1` (vendor present). `phpoffice/phpspreadsheet` referenced by code but not in `composer.json` (see security/quality findings).

## Documentation coverage matrix

| Area | Document(s) | Status | Source evidence (primary) | Notes |
|---|---|---|---|---|
| 00 Project Overview | system-overview, business-objectives, system-scope, user-types, terminology-glossary, existing-technology-stack | DRAFT | `README.md`, root pages, `config/*`, `composer.json`, `sql.sql` | Verified from code; business objectives inferred from implementation. |
| 01 System Architecture | current-architecture, application-structure, routing-system, authentication, authorization, middleware, dependency-map, request-lifecycle, architecture-diagrams | DRAFT | `bootstrap.php`, `config/*`, `includes/auth.php`, `includes/header.php`, `includes/sidebar.php`, pages | No formal router/framework; page-script architecture. |
| 02 Database Documentation | database-overview, complete-schema, tables-catalog, columns-catalog, relationships, foreign-keys, indexes, constraints, database-queries, database-triggers, views-and-procedures, erd | DRAFT | `sql.sql`, `config/migrate_db.php`, `includes/migrations_batches.php`, page SQL usage | Schema extracted from dump; FK/trigger/proc none found in dump. |
| 03 Business Modules | per-module folders (sales,purchases,returns,inventory,products,warehouses,accounting,treasury,expenses,customers,suppliers,hr,payroll,users-and-permissions) | DRAFT | `pages/*`, `includes/*`, `app/*`, `sql.sql` | Module docs created; depth varies by module complexity. |
| 04 AI Platform | ai-architecture, providers, models-and-routing, prompts, context-management, memory-management, intent-classification, tools-and-execution, ai-workflows | DRAFT | `app/Platform/AI/*`, `ajax/ai_chat.php`, `config/ai.php` | Verified; includes Insights subsystem. |
| 05 Frontend & Dashboard | frontend-architecture, pages-and-screens, components, navigation, forms, javascript-architecture, css-and-design-system, rtl-and-localization, dashboard, reports-and-visualizations | DRAFT | `includes/header.php`, `includes/sidebar.php`, `assets/css/*`, `js/*`, `dashboard.php`, pages | Mixed inline CSS/JS in pages. |
| 06 PWA & Desktop | pwa-architecture, service-worker, offline-capabilities, synchronization, desktop-integration, device-communication, printing, barcode-scanning | DRAFT | `manifest.json`, `sw.js`, `offline.html`, `SellonaLauncher.cs`, `pages/qz-*`, `pages/barcode-print.php` | QZ Tray & barcode flows documented from code. |
| 07 Integrations | external-services, payment-integrations, ai-integrations, printer-integrations, barcode-integrations, third-party-dependencies | DRAFT | `config/ai.php`, `app/Platform/AI/*`, `composer.json`, QZ pages, CDN links | No payment gateway found. |
| 08 Security Audit | security-overview, authentication-audit, authorization-audit, sql-injection-audit, xss-and-csrf-audit, secrets-and-configuration, file-upload-audit, transaction-integrity, vulnerabilities-and-risks | DRAFT | repo-wide static inspection | Contains sensitive-location findings; no secrets reproduced. |
| 09 Methods & Functions | METHODS_MASTER_INDEX, CLASSES_CATALOG, FUNCTIONS_CATALOG, API_ENDPOINTS_CATALOG, ROUTES_CATALOG, DATABASE_QUERIES_CATALOG, GLOBAL_HELPERS, JAVASCRIPT_FUNCTIONS, EVENT_HANDLERS, METHOD_DEPENDENCY_MAP, by-module/* | DRAFT | `app/**/*.php`, `includes/*.php`, `ajax/*.php`, `js/*.js` | PHP named functions/methods enumerated; inline page scripts indexed at file level. |
| 10 Business Workflows | sales/purchase/return/inventory/warehouse-transfer/accounting/treasury/payroll/cross-module lifecycles | DRAFT | module pages + includes | Derived from code paths. |
| 11 Reports & Analytics | dashboard-metrics, sales/inventory/accounting/financial reports, report-calculations | DRAFT | `dashboard.php`, `pages/*report*.php`, `pages/*lookup*.php` | |
| 12 Rebuild Specification | complete-functional-specification, non-functional-requirements, business-rules-master-list, database-rebuild-specification, module-dependency-order, feature-implementation-checklist, migration-considerations, technology-independent-architecture | DRAFT | consolidated | Technology-independent. |

## Known gaps / manual review needed
- Live DB verification not performed (no SQL Server client used). Column nullability/defaults/actual FK enforcement in live DB may differ from `sql.sql` dump snapshot.
- Inline page scripts (large PHP pages) contain business logic not wrapped in named functions; per-line method cataloging is partial for those files (file-level inventory provided).
- `node_modules/` and `vendor/` contents not audited (third-party).
- `storage/keys/` and `config/ai.php` contain sensitive material in working tree — documented as findings, values redacted.
- Some Arabic-named/encoded UI strings and legacy comments may have minor translation ambiguity in docs; source paths cited.
- Runtime behavior of QZ Tray signing/certificates and desktop launcher requires Windows environment to fully validate.

## Change log
- 2026-12-05: Initial documentation skeleton created; Stage 0 discovery completed; core architecture/DB/security/AI/method catalogs drafted.
