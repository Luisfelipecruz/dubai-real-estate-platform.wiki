# Pipeline and Processing

## Overview

Apache Airflow orchestrates PySpark jobs that compute aggregated analytics from the raw data tables. Results are written to the `area_trends` table for trend analysis.

## Airflow DAGs

### `processing_pipeline`

Runs all 4 Spark aggregation jobs sequentially:

```mermaid
flowchart LR
    A["aggregate\ntransactions"] --> B["aggregate\nrents"]
    B --> C["aggregate\nvaluations"]
    C --> D["cross dataset\nanalysis"]

    style A fill:#3b82f6,color:#fff
    style B fill:#f59e0b,color:#fff
    style C fill:#10b981,color:#fff
    style D fill:#8b5cf6,color:#fff
```

- **Schedule:** Manual trigger (or via API after CSV upload)
- **Tags:** `pipeline`, `spark`

### `quality_checks`

Runs data quality checks against all three datasets. See [Data Quality](Data-Quality).

- **Schedule:** Manual trigger
- **Tags:** `quality`

### `hello_dag`

Simple test DAG to verify Airflow is functioning correctly.

## Spark Jobs

All jobs are in `spark/jobs/` and read from PostgreSQL via JDBC.

### `aggregate_transactions.py`
- Reads `raw_transactions`
- Groups by `area_name_en`, year, quarter
- Computes: avg price/sqm, median price, transaction count, total volume, dominant property type, YoY price change
- Writes to `area_trends` with `dataset='transactions'`

### `aggregate_rents.py`
- Reads `raw_rent_contracts`
- Groups by `area_name_en`, year, quarter
- Computes: avg annual amount, median amount, count, total volume
- Writes to `area_trends` with `dataset='rents'`

### `aggregate_valuations.py`
- Reads `raw_valuations`
- Groups by `area_name_en`, year, quarter
- Computes: avg assessed value, count, total volume
- Writes to `area_trends` with `dataset='valuations'`

### `cross_dataset_analysis.py`
- Joins transaction and rent aggregations by area/quarter
- Computes rental yield: `(avg_annual_rent / avg_sale_price) * 100`

### Helper Modules
- `spark_helpers.py` — JDBC connection setup and common utilities
- `transforms.py` — Shared transformation functions (null handling, type coercion)

## Running Jobs Manually

```bash
# Via Airflow UI
# Navigate to http://localhost:8080 → processing_pipeline → Trigger DAG

# Via Spark directly
docker compose exec spark-master spark-submit \
  --master spark://spark-master:7077 \
  /opt/spark/jobs/aggregate_transactions.py
```

## Tests

Spark job tests are in `spark/tests/` using a local SparkSession:

```bash
# Run via docker compose
docker compose --profile tools run --rm test
```
