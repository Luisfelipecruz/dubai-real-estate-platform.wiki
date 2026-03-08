# Getting Started

## Prerequisites

- **Docker** and **Docker Compose** (v2+)
- ~4 GB free RAM (Spark + Airflow + Postgres)
- DLD CSV files downloaded from the [Dubai Land Department open data portal](https://dubailand.gov.ae/en/open-data/real-estate-data/)

## Setup

```bash
# Clone the repository
git clone https://github.com/lfcruz2/dubai-real-estate-platform.git
cd dubai-real-estate-platform

# Copy environment variables
cp .env.example .env

# Start all services
make up
# or: docker compose up -d
```

## Loading Data

1. Place DLD CSV files in the `raw_source/` directory
2. Run the seed command:

```bash
make seed
```

The ingestion script:
- Auto-detects the dataset type from CSV column headers
- Normalizes `"null"` strings to actual NULLs
- Deduplicates using each dataset's unique key
- Logs results to the `upload_log` table

Re-uploading the same file inserts 0 new rows (safe to re-run).

Alternatively, upload files via the web interface at `http://localhost:3002/upload`.

## Accessing the Platform

| Service | URL |
|---------|-----|
| Frontend (Dashboard) | http://localhost:3002 |
| API Docs (Swagger) | http://localhost:8000/docs |
| Airflow UI | http://localhost:8080 (admin/admin) |
| Spark Master UI | http://localhost:8081 |

## Running Tests

```bash
# API tests (pytest)
make test

# Or directly:
docker compose --profile tools run --rm test
```

## Stopping & Cleanup

```bash
make down       # Stop all services (data preserved)
make clean      # Stop everything and wipe all volumes
```
