# API Reference

Base URL: `http://localhost:8000`
Interactive docs: `http://localhost:8000/docs` (Swagger UI)

## Health & Stats

### `GET /health`
Database connectivity check.

**Response:** `{"status": "ok"}`

### `GET /stats`
Row counts for all datasets.

**Response:**
```json
{
  "transactions": 4999,
  "rents": 4999,
  "valuations": 4999,
  "uploads": 6
}
```

---

## Upload

### `POST /upload`
Upload a DLD CSV file. Auto-detects dataset type and deduplicates.

**Body:** `multipart/form-data` with `file` field

**Response:**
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

### `GET /uploads`
Upload history.

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `limit` | int | 50 | Max results |
| `offset` | int | 0 | Pagination offset |

---

## Transactions

### `GET /transactions`
Paginated, filterable, sortable list of property transactions.

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `area_name` | string | — | Filter by area name (partial match) |
| `trans_group` | string | — | Sales, Mortgages, or Gifts |
| `property_type` | string | — | Unit, Villa, Land, Building |
| `rooms` | string | — | Room configuration |
| `min_amount` | float | — | Minimum transaction value (AED) |
| `max_amount` | float | — | Maximum transaction value (AED) |
| `date_from` | date | — | Start date (YYYY-MM-DD) |
| `date_to` | date | — | End date (YYYY-MM-DD) |
| `sort_by` | string | `instance_date` | Sort column |
| `sort_order` | string | `desc` | `asc` or `desc` |
| `limit` | int | 20 | Results per page (1-100) |
| `offset` | int | 0 | Pagination offset |

**Response:** `{"data": [...], "total": 4999, "limit": 20, "offset": 0}`

---

## Rent Contracts

### `GET /rents`
Paginated, filterable, sortable list of rent contracts.

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `area_name` | string | — | Filter by area name |
| `property_type` | string | — | Flat, Villa, Office, etc. |
| `contract_reg_type` | string | — | New or Renew |
| `min_amount` | float | — | Minimum annual amount (AED) |
| `max_amount` | float | — | Maximum annual amount (AED) |
| `date_from` | date | — | Contract start from |
| `date_to` | date | — | Contract start to |
| `sort_by` | string | `contract_start_date` | Sort column |
| `sort_order` | string | `desc` | `asc` or `desc` |
| `limit` | int | 20 | Results per page (1-100) |
| `offset` | int | 0 | Pagination offset |

---

## Valuations

### `GET /valuations`
Paginated, filterable, sortable list of property valuations.

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `area_name` | string | — | Filter by area name |
| `property_type` | string | — | Land, Unit, Building |
| `procedure_year` | int | — | Year of procedure |
| `min_worth` | float | — | Minimum assessed value (AED) |
| `max_worth` | float | — | Maximum assessed value (AED) |
| `sort_by` | string | `instance_date` | Sort column |
| `sort_order` | string | `desc` | `asc` or `desc` |
| `limit` | int | 20 | Results per page (1-100) |
| `offset` | int | 0 | Pagination offset |

---

## Areas

### `GET /areas`
All unique areas across all datasets with activity counts.

**Response:**
```json
[
  {
    "area_id": 123,
    "area_name_en": "Marsa Dubai",
    "transaction_count": 407,
    "rent_count": 110,
    "valuation_count": 275,
    "avg_transaction_price": 8164996.01,
    "avg_rent_amount": 122075.30
  }
]
```

### `GET /areas/{area_name}/summary`
Cross-dataset statistics for a single area.

**Response:**
```json
{
  "area_name_en": "Marsa Dubai",
  "transactions": {
    "count": 407,
    "avg_price": 8164996.01,
    "min_price": 269000.00,
    "max_price": 2000000000.00,
    "avg_area_sqm": 158.08
  },
  "rents": {
    "count": 110,
    "avg_price": 122075.30,
    "min_price": 10000.00,
    "max_price": 400000.00,
    "avg_area_sqm": 139.84
  },
  "valuations": {
    "count": 275,
    "avg_price": 25613903.10,
    "min_price": 568500.00,
    "max_price": 1280208213.00,
    "avg_area_sqm": 1566.95
  }
}
```

---

## Map Data

### `GET /map/transactions`
Area-aggregated transaction data with coordinates for map visualization.

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `trans_group` | string | — | Filter by transaction group |
| `property_type` | string | — | Filter by property type |
| `year_from` | int | — | Start year |
| `year_to` | int | — | End year |

**Response:**
```json
{
  "features": [
    {
      "area_name": "Marsa Dubai",
      "area_id": 123,
      "trans_group": "Sales",
      "transaction_count": 350,
      "avg_amount": 5200000.00,
      "total_volume": 1820000000.00,
      "avg_price_sqm": 28500.00,
      "earliest_date": "2020-01-15",
      "latest_date": "2026-02-28",
      "latitude": 25.0800,
      "longitude": 55.1400
    }
  ],
  "total": 43
}
```

### `GET /map/filters`
Available filter options for the map.

**Response:**
```json
{
  "trans_groups": ["Gifts", "Mortgages", "Sales"],
  "property_types": ["Building", "Land", "Unit", "Villa"],
  "year_min": 1994,
  "year_max": 2026
}
```

---

## Quality

### `GET /quality`
Latest data quality check results.

**Response:**
```json
{
  "run_id": "abc12345",
  "ran_at": "2026-03-08T14:30:00",
  "summary": {"pass": 8, "fail": 1, "warn": 1},
  "checks": [
    {
      "check_name": "row_count_transactions",
      "category": "completeness",
      "dataset": "transactions",
      "status": "pass",
      "message": "4999 rows (threshold: > 0)",
      "value": 4999.0,
      "threshold": 0.0
    }
  ]
}
```
