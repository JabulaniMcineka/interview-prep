# Health Pipeline Project Summary

This project is a strong example to discuss in the Deloitte interview.

## Overview

A SQL-based health insurance pipeline that ingests raw client, product, and lapse data, loads it into staging, builds dimension tables, and performs quality validation.

## Key components

- `solution_in_sql/scripts/load_data.py` — raw ingestion into PostgreSQL staging
- `solution_in_sql/sql/ddl/01_schema.sql` — star schema and fact/dimension tables
- `solution_in_sql/sql/ddl/02_staging_schema.sql` — raw staging table definitions
- `solution_in_sql/sql/ddl/03_populate_dims.sql` — repeatable dimension loads with deduplication
- `solution_in_sql/sql/ddl/04_transformations_quality.sql` — transformations, imputation, and audit checks
- `solution_in_sql/dags/health_pipeline_dag.py` — Airflow orchestration skeleton

## Data sources

- `clients.csv` — client demographics
- `health_products.txt` — product metadata
- `health_lapses.parquet` — lapse records

## Why it matters

- demonstrates a repeatable data engineering pipeline
- shows ingestion, transformation, and quality validation
- highlights a star schema and analytics-ready design

## Interview story

"I built a pipeline that ingests raw health insurance data, stages it, and builds a star schema for analysis. The pipeline includes deduplication, income imputation, and quality checks, which improved trust in the data and made analytics more reliable."