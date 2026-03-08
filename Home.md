# Dubai Real Estate Market Intelligence Platform

End-to-end data platform for processing, analyzing, and visualizing Dubai Land Department (DLD) real estate data — transactions, rent contracts, and property valuations.

## Quick Navigation

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | System architecture, services, and how they connect |
| [Getting Started](Getting-Started) | Prerequisites, setup, and first run |
| [Data Model](Data-Model) | Database schema, tables, and relationships |
| [Data Ingestion](Data-Ingestion) | CSV upload, auto-detection, deduplication, and null normalization |
| [API Reference](API-Reference) | All 14 REST endpoints with parameters and examples |
| [Frontend Guide](Frontend-Guide) | All 8 pages — dashboard, tables, map, upload |
| [Map Visualization](Map-Visualization) | deck.gl integration — circles, heatmap, 3D hexagons |
| [Pipeline & Processing](Pipeline-and-Processing) | Airflow DAGs, Spark jobs, aggregation logic |
| [Data Quality](Data-Quality) | Quality checks, pass/fail/warn logic, dashboard panel |
| [Development](Development) | Makefile commands, Docker tips, port configuration |

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Orchestration | Docker Compose (7 services) |
| Storage | PostgreSQL 16 |
| API | FastAPI + async SQLAlchemy |
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS, shadcn/ui |
| Visualization | deck.gl (ScatterplotLayer, HeatmapLayer, HexagonLayer) + MapLibre GL JS |
| Pipeline | Apache Airflow 2.x + PySpark |
| Ingestion | Python (pandas, psycopg2) with auto-detection and deduplication |

## Data Sources

Three CSV datasets from the [Dubai Land Department](https://dubailand.gov.ae/en/open-data/real-estate-data/) via [data.dubai](https://data.dubai):

- **Transactions** — Sales, mortgages, and gifts with property details, amounts, and area info
- **Rent Contracts** — Ejari rental registrations with annual amounts, contract types, tenant info
- **Valuations** — Property evaluations with assessed values and procedure details

All three share `area_id` / `area_name_en` as a cross-dataset join key (119+ common areas).
