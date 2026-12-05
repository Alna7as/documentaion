# SELLONA ERP — System Documentation (Reverse Engineering)

## Purpose
This directory contains a **documentation-only** reverse-engineering deliverable for the Sellona ERP repository. It is intended to be the single source of truth for understanding the *existing* system so it can be rebuilt from scratch using any technology stack.

## Scope & Evidence
- **Source of truth (code):** the repository root (`C:\laragon\www\naseem`).
- **Source of truth (schema):** `sql.sql` (SQL Server dump, 1286 lines) and `config/migrate_db.php`/`config/create_insights_table.php` for migrations.
- **No application code was modified** as part of this documentation effort. Only files under `SELLONA_SYSTEM_DOCUMENTATION/` were created/updated.

## How to use this documentation
1. Start with `MASTER_SYSTEM_INDEX.md` for the map of documents and coverage status.
2. Read `00_PROJECT_OVERVIEW/` for system scope and technology.
3. Read `02_DATABASE_DOCUMENTATION/` for the schema and ERD.
4. Read `03_BUSINESS_MODULES/` for per-module business behavior.
5. Read `09_METHODS_AND_FUNCTIONS/` for the executable inventory and dependency notes.
6. Read `12_REBUILD_SPECIFICATION/` for the technology-independent rebuild spec.

## Verification labels
Statements in this repository use these labels:
- **VERIFIED** — directly confirmed by source code or schema.
- **PARTIALLY VERIFIED** — evidence exists but behavior is incomplete/unclear.
- **INFERRED** — derived from multiple evidence points.
- **UNKNOWN** — cannot be established from available evidence.
- **PROPOSED** — future recommendation, not existing behavior.

## Known limitations of this pass
- Documentation was produced by static inspection of the repository and `sql.sql`. No live SQL Server database was connected (DB credentials exist in `config/database.php` but no DB client was executed). Runtime behavior is therefore documented from code + schema evidence.
- The repository contains `node_modules/` and `vendor/` (third-party). Third-party internals are not exhaustively documented; only their integration points are.
- Some large page scripts (`pages/*.php`, `dashboard.php`, `index.php`) contain mixed HTML/PHP/JS with inline SQL; method-level extraction for inline page scripts is documented at the file/feature level where no named function exists.
- `storage/keys/` contains key material in the working tree (see `08_SECURITY_AUDIT/secrets-and-configuration.md`). Secret values are **not reproduced** in this documentation.

## Directory map
See the folder structure in this directory (mirrors the requested structure in the master prompt).
