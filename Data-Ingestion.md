# Data Ingestion

## Overview

The platform ingests CSV files from the Dubai Land Department (DLD). There are two ingestion paths:

1. **Web Upload** — Drag-and-drop via the Next.js upload page (`/upload`)
2. **CLI Seed** — Batch import via `make seed` from the `raw_source/` directory

Both paths use the same ingestion logic.

## Auto-Detection

The system identifies the dataset type from CSV column headers:

| If columns contain | Detected as |
|---------------------|-------------|
| `transaction_id` + `trans_group_en` | **Transactions** |
| `contract_id` + `ejari_property_type_en` | **Rent Contracts** |
| `procedure_number` + `property_total_value` | **Valuations** |

Unrecognized CSVs return HTTP 422 with "Unrecognized CSV format".

## Normalization Pipeline

```mermaid
flowchart TD
    CSV[/"CSV File"/] --> DETECT{"Auto-detect\ndataset type"}
    DETECT -->|transaction_id + trans_group_en| TX[Transactions]
    DETECT -->|contract_id + ejari_property_type_en| RC[Rent Contracts]
    DETECT -->|procedure_number + property_total_value| VL[Valuations]
    DETECT -->|Unrecognized| ERR[/"HTTP 422\nUnrecognized CSV"/]

    TX & RC & VL --> NULL["① Null normalization\n'null' strings → NULL"]
    NULL --> EMPTY["② Empty string normalization\n'' → NULL"]
    EMPTY --> DATE["③ Date parsing\nYYYY-MM-DD / HH:MM:SS"]
    DATE --> BOOL["④ Boolean conversion\n'0'/'1' → false/true"]
    BOOL --> TYPE["⑤ Type coercion\nstrings → NUMERIC"]
    TYPE --> DEDUP["INSERT ... ON CONFLICT\nDO NOTHING"]
    DEDUP --> DB[("PostgreSQL")]
    DEDUP --> LOG["Log to upload_log"]

    style CSV fill:#3b82f6,color:#fff
    style DB fill:#f59e0b,color:#fff
    style ERR fill:#ef4444,color:#fff
    style DEDUP fill:#10b981,color:#fff
```

Each row passes through these transformations before insertion:

1. **Null normalization** — `"null"` strings → actual `NULL` (thousands of occurrences in DLD data)
2. **Empty string normalization** — Empty strings → `NULL`
3. **Date parsing** — Handles both `YYYY-MM-DD` and `YYYY-MM-DD HH:MM:SS` formats
4. **Boolean conversion** — `"0"`/`"1"` → `false`/`true` for `has_parking`, `is_free_hold`
5. **Type coercion** — Numeric strings → proper NUMERIC types

## Deduplication

Each dataset has a unique key:

| Dataset | Unique Key |
|---------|-----------|
| Transactions | `transaction_id` |
| Rent Contracts | `(contract_id, line_number)` |
| Valuations | `(procedure_number, instance_date)` |

Insertion uses `INSERT ... ON CONFLICT DO NOTHING`. Duplicate rows are counted but not inserted. This makes the ingestion **idempotent** — uploading the same file twice inserts 0 new rows.

## Upload Tracking

Every upload is logged to the `upload_log` table:

```json
{
  "dataset_type": "transactions",
  "filename": "Transactions_2026-03-07.csv",
  "rows_received": 4999,
  "rows_inserted": 4999,
  "rows_duplicate": 0,
  "rows_rejected": 0,
  "status": "success"
}
```

Status values: `success` (all rows inserted), `partial` (some rejected), `failed` (ingestion error).

## Web Upload Interface

The upload page (`/upload`) provides:
- Drag-and-drop file zone (or click to browse)
- Real-time progress indicator
- Result card showing detected dataset type, row counts
- Upload history table with past uploads and status badges

## Known Data Quality Issues

The DLD CSVs contain several known issues handled by the ingestion pipeline:

- `"null"` strings instead of actual NULLs (thousands across all files)
- Mixed null representation in Rent Contracts (empty strings + `"null"`)
- Inconsistent date formats between datasets
- Suspicious values (1 AED contracts, 0 AED annual amounts)
- Bilingual columns (English + Arabic) for most categorical fields
