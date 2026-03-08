# Data Model

## Database: PostgreSQL 16

### Raw Data Tables

These tables mirror the DLD CSV exports. Data is inserted via the ingestion pipeline with deduplication.

#### `raw_transactions`
Sales, mortgages, and gift transactions.

| Column | Type | Description |
|--------|------|-------------|
| `id` | SERIAL PK | Auto-increment |
| `transaction_id` | VARCHAR(50) UNIQUE | **Dedup key** |
| `instance_date` | DATE | Transaction date |
| `procedure_name_en` | VARCHAR(100) | Sell, Mortgage Registration, etc. |
| `trans_group_en` | VARCHAR(50) | Sales, Mortgages, Gifts |
| `property_type_en` | VARCHAR(50) | Unit, Villa, Land, Building |
| `property_sub_type_en` | VARCHAR(100) | Flat, Office, Villa, etc. |
| `property_usage_en` | VARCHAR(50) | Residential, Commercial, etc. |
| `reg_type_en` | VARCHAR(50) | Existing Properties, Off-Plan |
| `area_id` | INT | Area identifier (join key) |
| `area_name_en` | VARCHAR(100) | Area name in English (join key) |
| `building_name_en` | VARCHAR(200) | Building name |
| `project_name_en` | VARCHAR(200) | Project name |
| `master_project_en` | VARCHAR(200) | Master project name |
| `rooms_en` | VARCHAR(50) | Room configuration |
| `procedure_area` | NUMERIC(14,2) | Size in sqm |
| `actual_worth` | NUMERIC(18,2) | Transaction value in AED |
| `meter_sale_price` | NUMERIC(12,2) | Price per sqm |
| `has_parking` | BOOLEAN | Parking availability |
| `nearest_metro_en` | VARCHAR(200) | Nearest metro station |
| `nearest_mall_en` | VARCHAR(200) | Nearest mall |
| `nearest_landmark_en` | VARCHAR(200) | Nearest landmark |
| `ingested_at` | TIMESTAMP | Insertion timestamp |

**Indexes:** `area_name_en`, `instance_date`, `trans_group_en`, `area_id`

#### `raw_rent_contracts`
Ejari rental registrations.

| Column | Type | Description |
|--------|------|-------------|
| `id` | SERIAL PK | Auto-increment |
| `contract_id` | VARCHAR(50) | **Dedup key (composite)** |
| `line_number` | INT | **Dedup key (composite)** |
| `contract_start_date` | DATE | Contract start |
| `contract_end_date` | DATE | Contract end |
| `contract_reg_type_en` | VARCHAR(50) | New, Renew |
| `contract_amount` | NUMERIC(18,2) | Total contract amount |
| `annual_amount` | NUMERIC(18,2) | Annual rent in AED |
| `ejari_property_type_en` | VARCHAR(100) | Flat, Office, Villa, etc. |
| `property_usage_en` | VARCHAR(50) | Residential, Commercial |
| `tenant_type_en` | VARCHAR(50) | Authority, Person |
| `is_free_hold` | BOOLEAN | Freehold status |
| `area_id` | INT | Area identifier (join key) |
| `area_name_en` | VARCHAR(100) | Area name (join key) |
| `actual_area` | NUMERIC(14,2) | Size in sqm |
| `ingested_at` | TIMESTAMP | Insertion timestamp |

**Unique constraint:** `(contract_id, line_number)`
**Indexes:** `area_name_en`, `contract_start_date`, `area_id`

#### `raw_valuations`
Property evaluations.

| Column | Type | Description |
|--------|------|-------------|
| `id` | SERIAL PK | Auto-increment |
| `procedure_number` | INT | **Dedup key (composite)** |
| `instance_date` | TIMESTAMP | **Dedup key (composite)** |
| `procedure_name_en` | VARCHAR(100) | Procedure description |
| `procedure_year` | INT | Year of procedure |
| `property_type_en` | VARCHAR(50) | Land, Unit, Building |
| `area_id` | INT | Area identifier (join key) |
| `area_name_en` | VARCHAR(100) | Area name (join key) |
| `procedure_area` | NUMERIC(14,2) | Procedure area in sqm |
| `actual_area` | NUMERIC(14,2) | Actual area in sqm |
| `actual_worth` | NUMERIC(18,2) | Assessed value in AED |
| `property_total_value` | NUMERIC(18,2) | Total property value |
| `row_status_code` | VARCHAR(20) | COMPLETED, COMMITTED, ENTERED |
| `ingested_at` | TIMESTAMP | Insertion timestamp |

**Unique constraint:** `(procedure_number, instance_date)`
**Indexes:** `area_name_en`, `instance_date`, `area_id`

### Analytics Tables

#### `area_trends`
Populated by Spark aggregation jobs. Stores quarterly metrics per area per dataset.

| Column | Type | Description |
|--------|------|-------------|
| `area_name_en` | VARCHAR(100) | Area name |
| `year` | INT | Year |
| `quarter` | INT | Quarter (1-4) |
| `dataset` | VARCHAR(20) | transactions, rents, valuations |
| `avg_price_sqm` | NUMERIC(12,2) | Average price per sqm |
| `median_price` | NUMERIC(18,2) | Median price |
| `transaction_count` | INT | Number of records |
| `total_volume` | NUMERIC(20,2) | Sum of amounts |
| `dominant_property_type` | VARCHAR(50) | Most common property type |
| `yoy_price_change` | NUMERIC(6,2) | Year-over-year % change |

**Unique constraint:** `(area_name_en, year, quarter, dataset)`

### Tracking Tables

#### `upload_log`
Tracks every CSV upload with counts and status.

| Column | Type | Description |
|--------|------|-------------|
| `dataset_type` | VARCHAR(20) | transactions, rents, valuations |
| `filename` | VARCHAR(255) | Original filename |
| `uploaded_at` | TIMESTAMP | Upload timestamp |
| `rows_received` | INT | Rows in CSV |
| `rows_inserted` | INT | New rows inserted |
| `rows_duplicate` | INT | Duplicate rows skipped |
| `rows_rejected` | INT | Invalid rows rejected |
| `status` | VARCHAR(20) | success, partial, failed |

#### `quality_checks`
Stores results of data quality check runs.

| Column | Type | Description |
|--------|------|-------------|
| `check_name` | VARCHAR | Name of the check |
| `category` | VARCHAR | completeness, validity, freshness, consistency |
| `dataset` | VARCHAR | Which dataset was checked |
| `status` | VARCHAR | pass, fail, warn |
| `message` | TEXT | Human-readable result |
| `value` | NUMERIC | Measured value |
| `threshold` | NUMERIC | Expected threshold |
| `run_id` | VARCHAR | Groups checks from the same run |

## Cross-Dataset Join

All three raw tables share `area_id` and `area_name_en`. The `/areas/{area_name}/summary` endpoint joins across all three to provide a unified view per area:

```mermaid
erDiagram
    raw_transactions {
        serial id PK
        varchar transaction_id UK
        date instance_date
        varchar area_name_en FK
        int area_id FK
        numeric actual_worth
        numeric procedure_area
        varchar trans_group_en
        varchar property_type_en
    }

    raw_rent_contracts {
        serial id PK
        varchar contract_id
        int line_number
        date contract_start_date
        varchar area_name_en FK
        int area_id FK
        numeric annual_amount
        varchar ejari_property_type_en
    }

    raw_valuations {
        serial id PK
        int procedure_number
        timestamp instance_date
        varchar area_name_en FK
        int area_id FK
        numeric actual_worth
        numeric property_total_value
    }

    area_trends {
        varchar area_name_en FK
        int year
        int quarter
        varchar dataset
        numeric avg_price_sqm
        int transaction_count
        numeric total_volume
    }

    upload_log {
        varchar dataset_type
        varchar filename
        timestamp uploaded_at
        int rows_inserted
        varchar status
    }

    quality_checks {
        varchar check_name
        varchar category
        varchar dataset
        varchar status
        varchar run_id
    }

    raw_transactions ||--o{ area_trends : "aggregated into"
    raw_rent_contracts ||--o{ area_trends : "aggregated into"
    raw_valuations ||--o{ area_trends : "aggregated into"
    raw_transactions }o--o{ raw_rent_contracts : "joined via area_name_en"
    raw_rent_contracts }o--o{ raw_valuations : "joined via area_name_en"
```
