# Data Quality

## Overview

The platform runs automated quality checks against all three datasets. Results are stored in the `quality_checks` table and displayed on the dashboard.

## Quality Checks

| Check | Category | Dataset | Pass Criteria |
|-------|----------|---------|--------------|
| Row count | Completeness | Transactions | > 0 rows |
| Row count | Completeness | Rents | > 0 rows |
| Row count | Completeness | Valuations | > 0 rows |
| Null rate — area_name | Completeness | Transactions | < 5% null |
| Null rate — actual_worth | Completeness | Transactions | < 5% null |
| Null rate — area_name | Completeness | Rents | < 5% null |
| Null rate — annual_amount | Completeness | Rents | < 5% null |
| Value range — actual_worth | Validity | Transactions | Within reasonable bounds |
| Value range — annual_amount | Validity | Rents | Within reasonable bounds |
| Upload freshness | Freshness | All | Recent successful upload exists |
| Area coverage | Consistency | Cross-dataset | Areas in transactions also appear in rents |

## Status Levels

| Status | Meaning | Dashboard Color |
|--------|---------|----------------|
| `pass` | Check passed — within expected bounds | Green |
| `warn` | Marginal — approaching threshold | Amber |
| `fail` | Check failed — action needed | Red |

## How Checks Run

1. The `quality_checks` Airflow DAG is triggered (manually or after processing)
2. A Python function connects to PostgreSQL and runs SQL queries for each check
3. Each result is written to `quality_checks` with a shared `run_id`
4. The `GET /quality` API endpoint returns the latest run's results
5. The dashboard `QualityChecksPanel` displays results in a tabbed interface

## Dashboard Panel

The quality panel on the home dashboard has two tabs:

- **Issues** — Shows `fail` and `warn` checks with color-coded backgrounds and badges
- **Passing** — Shows `pass` checks with green checkmarks

The panel defaults to the Issues tab when problems exist, and the Passing tab when all checks pass. A scrollable container keeps vertical space usage consistent.

## API

```
GET /quality
```

Returns:
```json
{
  "run_id": "abc12345",
  "ran_at": "2026-03-08T14:30:00",
  "summary": {"pass": 8, "fail": 1, "warn": 1},
  "checks": [...]
}
```
