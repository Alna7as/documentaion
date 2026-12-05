# Sales — Edge Cases

- Concurrent invoice creation may collide on manual IDs.
- Stock may go negative if checks are missing/raced.
- Batch expiry and FEFO selection require runtime confirmation.
- Partial payments create due balances (`Baky`) impacting customer credit.
- Post-sale edits/deletes (if supported) must reverse stock/accounting — NEEDS_MANUAL_REVIEW.
