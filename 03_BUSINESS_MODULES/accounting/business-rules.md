# Accounting — Business Rules
- Journal headers are unique by Source_Type+Source_ID. **VERIFIED**.
- Posting functions exist for sales invoice, purchase invoice, customer payment, supplier payment, sales return, purchase return, payroll voucher/reversal. **VERIFIED**.
- Account lookup by code via `accounting_get_account_id()`. **VERIFIED**.
- Money rounding via `accounting_round_money()`. **VERIFIED**.
