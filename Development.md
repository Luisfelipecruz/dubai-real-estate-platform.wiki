# Development

## Makefile Commands

```bash
make up        # Start all services (docker compose up -d)
make down      # Stop all services
make logs      # Tail all service logs
make seed      # Ingest CSVs from raw_source/ into Postgres
make test      # Run API test suite in container
make clean     # Stop everything and wipe all volumes
```

## Service Ports

| Service | Port | Notes |
|---------|------|-------|
| Frontend | 3002 | Maps to container port 3000 |
| API | 8000 | FastAPI with auto-reload |
| PostgreSQL | 5432 | Exposed for direct access |
| Airflow | 8080 | Login: admin/admin |
| Spark Master UI | 8081 | Read-only monitoring |
| Spark Master | 7077 | Internal — job submission |

## Docker Compose Profiles

| Profile | Service | Purpose |
|---------|---------|---------|
| (default) | postgres, api, frontend, airflow, spark-master, spark-worker | Core platform |
| `tools` | seed | Batch CSV ingestion |
| `tools` | test | API test runner |

```bash
# Run only core services
docker compose up -d

# Run seed (tools profile)
docker compose --profile tools run --rm seed

# Run tests
docker compose --profile tools run --rm test
```

## Frontend Development

The frontend runs in a Docker container with hot reload (volume-mounted `./frontend`).

**Installing npm packages:**
```bash
# Must be done inside Docker (Alpine Linux, not macOS)
docker run --rm -v "$(pwd)/frontend:/app" -w /app node:20-alpine npm install <package>
```

**Building for validation:**
```bash
docker run --rm -v "$(pwd)/frontend:/app" -w /app node:20-alpine npm run build
```

## API Development

The API auto-reloads on file changes (volume-mounted `./api`).

**Running tests locally:**
```bash
docker compose --profile tools run --rm test
```

**API docs:** http://localhost:8000/docs (Swagger UI)

## Environment Variables

Copy `.env.example` to `.env`:

```bash
DB_USER=dubai_user
DB_PASSWORD=dubai_pass
DB_NAME=dubai_re
```

The API uses `DATABASE_URL` constructed from these variables. The frontend uses `NEXT_PUBLIC_API_URL` to reach the API (defaults to `http://localhost:8000` for client-side requests, `http://api:8000` for server-side).

## Project Structure

```
dubai-real-estate-platform/
├── api/                    # FastAPI application
│   ├── main.py            # App entry + CORS + router registration
│   ├── database.py        # Async SQLAlchemy engine
│   ├── routers/           # Endpoint handlers
│   │   ├── transactions.py
│   │   ├── rents.py
│   │   ├── valuations.py
│   │   ├── areas.py
│   │   ├── upload.py
│   │   ├── quality.py
│   │   └── map_data.py
│   ├── models/            # Pydantic response models
│   └── tests/             # pytest + httpx tests
├── frontend/              # Next.js 15 application
│   └── src/
│       ├── app/           # Pages (App Router)
│       │   ├── page.tsx          # Dashboard
│       │   ├── transactions/
│       │   ├── rents/
│       │   ├── valuations/
│       │   ├── areas/
│       │   ├── map/
│       │   └── upload/
│       ├── components/    # Reusable components
│       │   ├── ui/               # shadcn/ui primitives
│       │   ├── data/             # DataTable, FilterPanel
│       │   ├── map/              # DeckMap, TimeSlider, MapDetailPanel
│       │   ├── dashboard/        # QualityChecksPanel
│       │   ├── layout/           # Sidebar
│       │   └── upload/           # FileDropzone, UploadResult, UploadHistory
│       └── lib/           # API client, types, utilities
├── dags/                  # Airflow DAGs
│   ├── processing_dag.py
│   ├── quality_dag.py
│   └── hello_dag.py
├── spark/                 # PySpark jobs
│   ├── jobs/
│   │   ├── aggregate_transactions.py
│   │   ├── aggregate_rents.py
│   │   ├── aggregate_valuations.py
│   │   ├── cross_dataset_analysis.py
│   │   ├── transforms.py
│   │   └── spark_helpers.py
│   └── tests/
├── infra/                 # Dockerfiles
│   ├── api/
│   ├── frontend/
│   ├── airflow/
│   ├── spark/
│   └── postgres/init.sql
├── scripts/ingest.py      # CLI ingestion script
├── raw_source/            # Place DLD CSVs here
├── docker-compose.yml
├── Makefile
└── .env.example
```
