# MLOps & DataOps Pipeline - TP Chapter 2

## Project Overview
This project implements a structured, automated data pipeline using a modern MLOps stack. The goal is to move from a manual data process to an orchestrated, versioned, and validated pipeline.

## Pipeline Architecture
The pipeline follows this flow:
`CSV (Data)` → `dlt/Python (Ingestion)` → `DuckDB (Warehouse)` → `dbt (Transformation)` → `Dagster (Orchestration)`

## Key Components
- **Ingestion**: `pipeline/ingest.py` extracts raw data into DuckDB.
- **Validation**: `pipeline/validate.py` performs schema and quality checks.
- **Transformation**: `dbt` models in `dbt_pipeline/` handle cleaning and aggregation.
- **Orchestration**: `pipeline/orchestrate.py` manages the end-to-end execution flow via Dagster.
- **CI/CD**: `.github/workflows/ci.yml` ensures code quality and syntax validation on every push.

## Setup Instructions
1. **Environment**: Create a virtual environment and install dependencies:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # or .venv\Scripts\activate on Windows
   pip install -r requirements.txt