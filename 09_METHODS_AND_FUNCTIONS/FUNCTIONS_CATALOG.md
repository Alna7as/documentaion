# Functions Catalog (includes/*.php)

Evidence: `grep -n "^function " includes/*.php` (99 named functions). Status = VERIFIED for existence/signature/location.

| ID | Function signature | File | Line |
|---|---|---|---:|
| FNC-1 | `accounting_round_money(float $v): float` | `includes/accounting_journal.php` | 21 |
| FNC-2 | `accounting_get_account_id(PDO $pdo, string $accountCode): int` | `includes/accounting_journal.php` | 27 |
| FNC-3 | `accounting_create_journal(array $header, array $lines, PDO $pdo): int` | `includes/accounting_journal.php` | 51 |
| FNC-4 | `accounting_pick_sales_invoice_accounts(PDO $pdo): array` | `includes/accounting_journal.php` | 150 |
| FNC-5 | `accounting_pick_purchase_invoice_accounts(PDO $pdo): array` | `includes/accounting_journal.php` | 163 |
| FNC-6 | `accounting_post_sales_invoice(PDO $pdo, int $orderId, string $journalDate, string $createdBy): int` | `includes/accounting_journal.php` | 177 |
| FNC-7 | `accounting_post_purchase_invoice(PDO $pdo, int $orderId, string $journalDate, string $createdBy): int` | `includes/accounting_journal.php` | 251 |
| FNC-8 | `accounting_post_customer_payment_log(PDO $pdo, int $paymentLogId, string $journalDate, string $createdBy): int` | `includes/accounting_journal.php` | 306 |
| FNC-9 | `accounting_post_supplier_payment_log(PDO $pdo, int $paymentLogId, string $journalDate, string $createdBy): int` | `includes/accounting_journal.php` | 355 |
| FNC-10 | `accounting_post_sales_return(PDO $pdo, int $returnId, string $journalDate, string $createdBy): int` | `includes/accounting_journal.php` | 406 |
| FNC-11 | `accounting_post_purchase_return(PDO $pdo, int $returnId, string $journalDate, string $createdBy): int` | `includes/accounting_journal.php` | 581 |
| FNC-12 | `accounting_ensure_payroll_accounts(PDO $pdo): void` | `includes/accounting_journal.php` | 696 |
| FNC-13 | `accounting_post_payroll_voucher(` | `includes/accounting_journal.php` | 719 |
| FNC-14 | `accounting_reverse_payroll_voucher(PDO $pdo, int $orderId): bool` | `includes/accounting_journal.php` | 796 |
| FNC-15 | `e($v): string` | `includes/app_helpers.php` | 7 |
| FNC-16 | `next_table_id(PDO $pdo, string $tableKey): int` | `includes/app_helpers.php` | 15 |
| FNC-17 | `employee_salary_minus_pay_label(?string $raw): string` | `includes/app_helpers.php` | 52 |
| FNC-18 | `acc_source_doc_type_label_ar(string $code): string` | `includes/app_helpers.php` | 70 |
| FNC-19 | `acc_journal_line_ref_ar(string $ref): string` | `includes/app_helpers.php` | 87 |
| FNC-20 | `acc_journal_statement_display_ar(?string $lineRef, ?string $memo): string` | `includes/app_helpers.php` | 129 |
| FNC-21 | `acc_account_display_ar(string $code, string $name): string` | `includes/app_helpers.php` | 148 |
| FNC-22 | `acc_source_column_label_ar(string $col): string` | `includes/app_helpers.php` | 167 |
| FNC-23 | `get_days_until_expiry(?string $expiryDate, ?string $today = null): ?int` | `includes/app_helpers.php` | 197 |
| FNC-24 | `get_product_expiry_status(?string $expiryDate, ?string $today = null): array` | `includes/app_helpers.php` | 223 |
| FNC-25 | `get_product_expiry_status_bar_data(PDO $pdo, ?string $today = null): array` | `includes/app_helpers.php` | 273 |
| FNC-26 | `get_product_expiry_dashboard_stats(PDO $pdo, ?string $today = null): array` | `includes/app_helpers.php` | 316 |
| FNC-27 | `get_app_status_bar_items(PDO $pdo): array` | `includes/app_helpers.php` | 331 |
| FNC-28 | `render_app_status_bar(PDO $pdo): void` | `includes/app_helpers.php` | 415 |
| FNC-29 | `customer_get_credit_summary(PDO $pdo, string $custIdOrName, ?int $excludeOrderId = null, bool $useLock = false): array` | `includes/app_helpers.php` | 513 |
| FNC-30 | `customer_validate_credit_limit(` | `includes/app_helpers.php` | 627 |
| FNC-31 | `require_login(): void` | `includes/auth.php` | 4 |
| FNC-32 | `current_user(): ?array` | `includes/auth.php` | 12 |
| FNC-33 | `load_user_permissions(PDO $pdo, int $userId): void` | `includes/auth.php` | 26 |
| FNC-34 | `has_perm(string $table, string $column): bool` | `includes/auth.php` | 55 |
| FNC-35 | `has_any_perm(array $columns): bool` | `includes/auth.php` | 77 |
| FNC-36 | `require_perm(string $table, string $column): void` | `includes/auth.php` | 90 |
| FNC-37 | `card_disabled(string $column): string` | `includes/auth.php` | 102 |
| FNC-38 | `clear_permissions_cache(): void` | `includes/auth.php` | 110 |
| FNC-39 | `batch_get_settings(PDO $pdo): array` | `includes/batch_helpers.php` | 18 |
| FNC-40 | `batch_calculate_dynamic_status(` | `includes/batch_helpers.php` | 60 |
| FNC-41 | `batch_create(PDO $pdo, array $data): int` | `includes/batch_helpers.php` | 186 |
| FNC-42 | `batch_allocate_fefo(PDO $pdo, int $proId, int $storeId, float $requiredQty, bool $useLock = true): array` | `includes/batch_helpers.php` | 264 |
| FNC-43 | `batch_apply_sales_allocations(PDO $pdo, int $salesOrderId, array $allocations): void` | `includes/batch_helpers.php` | 362 |
| FNC-44 | `batch_reverse_sales_allocations(PDO $pdo, int $salesOrderId): int` | `includes/batch_helpers.php` | 401 |
| FNC-45 | `batch_reverse_purchase_invoice(PDO $pdo, int $buyOrderId): void` | `includes/batch_helpers.php` | 437 |
| FNC-46 | `batch_log_manual_override(PDO $pdo, array $data): int` | `includes/batch_helpers.php` | 471 |
| FNC-47 | `batch_dispose_expired(` | `includes/batch_helpers.php` | 497 |
| FNC-48 | `customer_money_payment_log_ensure(PDO $pdo): bool` | `includes/customer_money_payment_log.php` | 7 |
| FNC-49 | `customer_money_payment_log_fetch(PDO $pdo, int $orderId, string $custName): array` | `includes/customer_money_payment_log.php` | 40 |
| FNC-50 | `customer_money_payment_log_insert(` | `includes/customer_money_payment_log.php` | 56 |
| FNC-51 | `run_batches_database_migration(PDO $pdo): array` | `includes/migrations_batches.php` | 7 |
| FNC-52 | `returns_db_has_column(PDO $pdo, string $table, string $column): bool` | `includes/returns_helpers.php` | 12 |
| FNC-53 | `returns_sale_is_taxable(?string $isTax): bool` | `includes/returns_helpers.php` | 28 |
| FNC-54 | `returns_sale_line_totals(float $qty, float $priceBefore, float $lineDiscount, ?float $taxPercent, bool $taxable): array` | `includes/returns_helpers.php` | 44 |
| FNC-55 | `returns_purchase_line_totals(float $qty, float $priceBefore, float $lineDiscount, ?float $taxPercent, bool $taxable): array` | `includes/returns_helpers.php` | 66 |
| FNC-56 | `returns_sum_returned_qty_sales(PDO $pdo, int $sourceOrderId): array` | `includes/returns_helpers.php` | 76 |
| FNC-57 | `returns_sum_returned_qty_purchases(PDO $pdo, int $sourceOrderId): array` | `includes/returns_helpers.php` | 104 |
| FNC-58 | `returns_load_sales_invoice(PDO $pdo, int $orderId): ?array` | `includes/returns_helpers.php` | 132 |
| FNC-59 | `returns_load_purchase_invoice(PDO $pdo, int $orderId): ?array` | `includes/returns_helpers.php` | 223 |
| FNC-60 | `returns_insert_header(PDO $pdo, string $orderDate, string $orderType, ?int $sourceInvoiceId): int` | `includes/returns_helpers.php` | 317 |
| FNC-61 | `returns_insert_detail_row(PDO $pdo, array $d): void` | `includes/returns_helpers.php` | 346 |
| FNC-62 | `returns_adjust_customer_credit(PDO $pdo, int $sourceSalesOrderId, float $returnAmount): float` | `includes/returns_helpers.php` | 403 |
| FNC-63 | `returns_adjust_supplier_credit(PDO $pdo, int $sourceBuyOrderId, float $returnAmount): float` | `includes/returns_helpers.php` | 432 |
| FNC-64 | `returns_adjust_supplier_credit(PDO $pdo, int $sourceBuyOrderId, float $returnAmount): void` | `includes/returns_helpers.php` | 461 |
| FNC-65 | `returns_products_qty_add(PDO $pdo, int $storeId, int $proId, float $qty): void` | `includes/returns_helpers.php` | 489 |
| FNC-66 | `returns_products_qty_subtract(PDO $pdo, int $storeId, int $proId, float $qty): void` | `includes/returns_helpers.php` | 518 |
| FNC-67 | `returns_products_sync_total_qty(PDO $pdo, int $proId): void` | `includes/returns_helpers.php` | 538 |
| FNC-68 | `returns_aggregate_totals(array $computedLines, bool $isCredit): array` | `includes/returns_helpers.php` | 553 |
| FNC-69 | `returns_compute_line_for_qty(array $line, float $returnQty, bool $forPurchase): array` | `includes/returns_helpers.php` | 569 |
| FNC-70 | `returns_execute_sales_return(` | `includes/returns_helpers.php` | 596 |
| FNC-71 | `returns_execute_purchase_return(` | `includes/returns_helpers.php` | 812 |
| FNC-72 | `sidebar_icon(string $name): string` | `includes/sidebar-icons.php` | 7 |
| FNC-73 | `dashboard_quick_icon(string $name): string` | `includes/sidebar-icons.php` | 34 |
| FNC-74 | `dashboard_kpi_icon(string $name): string` | `includes/sidebar-icons.php` | 57 |
| FNC-75 | `dashboard_alert_icon(string $name): string` | `includes/sidebar-icons.php` | 78 |
| FNC-76 | `dashboard_cash_icon(string $name): string` | `includes/sidebar-icons.php` | 99 |
| FNC-77 | `dashboard_activity_icon(string $name): string` | `includes/sidebar-icons.php` | 117 |
| FNC-78 | `stock_movement_balance(PDO $pdo, int $proId, int $storeId): float` | `includes/stock_movements.php` | 7 |
| FNC-79 | `stock_movement_add(PDO $pdo, array $row, bool $preventNegative = true): int` | `includes/stock_movements.php` | 26 |
| FNC-80 | `stock_movement_has_reference(PDO $pdo, string $referenceType, string $referenceId): bool` | `includes/stock_movements.php` | 91 |
| FNC-81 | `stock_movement_next_edit_revision(PDO $pdo, string $referenceType, string $referenceId): int` | `includes/stock_movements.php` | 102 |
| FNC-82 | `stock_movement_reverse_reference(PDO $pdo, string $referenceType, string $referenceId, string $movementDate, string $createdBy): int` | `includes/stock_movements.php` | 115 |
| FNC-83 | `supplier_money_payment_log_ensure(PDO $pdo): bool` | `includes/supplier_money_payment_log.php` | 7 |
| FNC-84 | `supplier_money_payment_log_fetch(PDO $pdo, int $orderId, int $supId): array` | `includes/supplier_money_payment_log.php` | 41 |
| FNC-85 | `supplier_money_payment_log_insert(` | `includes/supplier_money_payment_log.php` | 57 |
| FNC-86 | `treasury_list_vaults(PDO $pdo): array` | `includes/treasury_helpers.php` | 10 |
| FNC-87 | `treasury_vault_exists(PDO $pdo, int $stockId): bool` | `includes/treasury_helpers.php` | 31 |
| FNC-88 | `treasury_bank_balance(PDO $pdo): float` | `includes/treasury_helpers.php` | 39 |
| FNC-89 | `treasury_bank_adjust(PDO $pdo, float $delta): void` | `includes/treasury_helpers.php` | 49 |
| FNC-90 | `treasury_vault_balance(PDO $pdo, int $stockId): float` | `includes/treasury_helpers.php` | 79 |
| FNC-91 | `treasury_vault_adjust(PDO $pdo, int $stockId, float $delta): void` | `includes/treasury_helpers.php` | 90 |
| FNC-92 | `treasury_side_label(PDO $pdo, string $side): string` | `includes/treasury_helpers.php` | 112 |
| FNC-93 | `treasury_money_fmt(float $v): string` | `includes/treasury_helpers.php` | 133 |
| FNC-94 | `treasury_sum_money_rows(array $rows): float` | `includes/treasury_helpers.php` | 143 |
| FNC-95 | `treasury_vault_insert(` | `includes/treasury_helpers.php` | 156 |
| FNC-96 | `treasury_vault_pull(` | `includes/treasury_helpers.php` | 184 |
| FNC-97 | `treasury_vault_reverse_by_reason(PDO $pdo, string $reasonMarker): void` | `includes/treasury_helpers.php` | 215 |
| FNC-98 | `treasury_find_last_stock_id_from_insert_reason_prefix(PDO $pdo, string $reasonPrefix): ?int` | `includes/treasury_helpers.php` | 263 |
| FNC-99 | `treasury_find_last_stock_id_from_pull_reason_prefix(PDO $pdo, string $reasonPrefix): ?int` | `includes/treasury_helpers.php` | 284 |

## Notes
- Function behavior details are documented in module docs and source comments where available.
- `next_table_id()` uses MAX+1 (race risk). `accounting_*` functions are core financial side-effect hub.
