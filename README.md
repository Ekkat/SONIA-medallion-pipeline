# SONIA Medallion Pipeline

SONIA Rate Daily Ingestion Pipeline

## Architecture

Bronze → Silver → Gold medallion pattern on Google Cloud Platform.

| Layer | Service | Storage |
|---|---|---|
| Bronze | Ingestion Service (Cloud Run) | GCS Bucket |
| Silver | Transformation Service (Cloud Run + dbt) | BigQuery |
| Gold | Aggregation Service (Cloud Run) | BigQuery |

## GCP Configuration

| Property | Value |
|---|---|
| Project | aac-backstage-medallion |
| Region | europe-west2 |
| Owner | group:data-engineering |

## Getting Started

See [TechDocs](docs/index.md) for full documentation.
