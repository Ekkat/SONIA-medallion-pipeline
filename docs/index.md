# SONIA Medallion Pipeline

SONIA Rate Daily Ingestion Pipeline

## Overview

| Property | Value |
|---|---|
| Pipeline | SONIA |
| GCP Project | aac-backstage-medallion |
| Region | europe-west2 |
| Owner | group:data-engineering |
| Lifecycle | experimental |

## Architecture

Bronze-Silver-Gold medallion pattern on GCP:

- **Bronze** — raw ingestion via Cloud Run → GCS
- **Silver** — dbt transformation → BigQuery
- **Gold** — aggregation → BigQuery analytics dataset
