# Users-and-permissions Module — Overview

**Status:** DRAFT (static evidence)  
**Source areas:** pages/includes/app related to `users-and-permissions` (see `features.md`).

## Purpose
This document describes the observed implementation of the **users-and-permissions** module in Sellona. It is based on file names, SQL usage, and code inspection; where runtime behavior is unclear, items are marked PARTIALLY VERIFIED / NEEDS_MANUAL_REVIEW.

## Related source files (primary)
- Pages: see `features.md` table.
- Helpers: see module dependencies.
- DB tables: see `database-relations.md`.

## Responsibilities (observed)
- Provide UI screens for users-and-permissions operations.
- Read/write related SQL Server tables through `db()`.
- Enforce auth via `require_login()/require_perm()` where present.
- Participate in cross-module side effects (inventory/accounting/treasury) where applicable.
