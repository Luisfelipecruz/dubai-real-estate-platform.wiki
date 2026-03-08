# Architecture

## System Overview

```mermaid
graph LR
    subgraph Docker Compose
        FE["Next.js<br/>:3002"]
        API["FastAPI<br/>:8000"]
        DB[("PostgreSQL<br/>:5432")]
        AF["Airflow<br/>:8080"]
        SP["Spark Master<br/>+ Workers"]

        FE -- "uploads CSV" --> API
        API -- "reads/writes" --> DB
        FE -- "fetches data" --> API
        AF -- "triggers" --> SP
        SP -- "reads/writes" --> DB
    end

    style FE fill:#3b82f6,color:#fff
    style API fill:#10b981,color:#fff
    style DB fill:#f59e0b,color:#fff
    style AF fill:#8b5cf6,color:#fff
    style SP fill:#ef4444,color:#fff
```

## Services

| Service | Port | Role | Health Check |
|---------|------|------|-------------|
| **PostgreSQL** | 5432 | Primary data store — raw tables, analytics, quality checks, upload log | `pg_isready` |
| **FastAPI** | 8000 | REST API — ingestion, queries, map data, quality results | `GET /health` |
| **Next.js** | 3002 | Frontend — dashboard, data tables, map, upload interface | HTTP ready |
| **Airflow** | 8080 | DAG scheduler — triggers Spark jobs and quality checks | Webserver health |
| **Spark Master** | 7077 (+ UI 8081) | Distributed processing coordinator | Master UI |
| **Spark Worker** | — | Executes Spark jobs submitted by Airflow | Registered with master |

## Data Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Next.js
    participant API as FastAPI
    participant DB as PostgreSQL
    participant AF as Airflow
    participant SP as Spark

    rect rgb(59, 130, 246, 0.1)
    Note over User,DB: 1. Ingestion
    User->>FE: Upload CSV
    FE->>API: POST /upload
    API->>API: Auto-detect dataset type
    API->>API: Normalize nulls & coerce types
    API->>DB: INSERT ... ON CONFLICT DO NOTHING
    API->>DB: Log to upload_log
    API-->>FE: Result (inserted/duplicates)
    end

    rect rgb(139, 92, 246, 0.1)
    Note over AF,DB: 2. Processing
    User->>AF: Trigger processing_pipeline DAG
    AF->>SP: Submit Spark jobs
    SP->>DB: Read raw tables (JDBC)
    SP->>SP: Compute quarterly aggregations
    SP->>DB: Write to area_trends
    end

    rect rgb(245, 158, 11, 0.1)
    Note over AF,DB: 3. Quality Checks
    AF->>DB: Run 10+ quality checks
    AF->>DB: Write to quality_checks table
    end

    rect rgb(16, 185, 129, 0.1)
    Note over User,DB: 4. Querying & Visualization
    FE->>API: GET /transactions, /rents, etc.
    API->>DB: Paginated queries
    API-->>FE: JSON responses
    FE->>User: Data tables, map, dashboard
    end
```

1. **Ingestion**: User uploads a CSV via the Next.js upload page → FastAPI `/upload` endpoint → auto-detects dataset type → normalizes nulls → deduplicates via `ON CONFLICT DO NOTHING` → inserts into raw tables → logs to `upload_log`
2. **Processing**: User triggers the Airflow `processing_pipeline` DAG → Spark jobs read raw tables via JDBC → compute quarterly aggregations → write to `area_trends` table
3. **Quality**: Airflow `quality_checks` DAG → runs 10+ checks (row counts, null rates, value ranges, freshness, cross-dataset coverage) → writes results to `quality_checks` table
4. **Querying**: Next.js pages fetch from FastAPI endpoints → paginated, filtered, sorted results → rendered in data tables, map, dashboard
5. **Visualization**: Map page fetches aggregated area data → deck.gl renders ScatterplotLayer, HeatmapLayer, or HexagonLayer on a MapLibre dark basemap

## Network

All services communicate through the `platform` Docker network. The frontend accesses the API via the `NEXT_PUBLIC_API_URL` environment variable (defaults to `http://localhost:8000` for client-side requests).
