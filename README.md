# Databricks Investment Reporting Pipeline

An end-to-end educational data engineering project for insurance investment reporting, using Databricks, PySpark, SQL, Delta Lake and Unity Catalog.

[Explore the interactive demo](https://faresnl.github.io/databricks-investment-reporting-pipeline/) (enable GitHub Pages for a public browser experience).

## Business objective

Transform quarterly investment positions from semicolon-delimited CSV files into validated entity-level reporting records, with traceable batch identifiers and execution logs.

## Architecture

```mermaid
flowchart TD
  A[Three source CSV files] --> B[Unity Catalog volume]
  B --> C[Staging ingestion: overwrite Delta tables]
  C --> D[PySpark transformations]
  D --> E[Output: investment_report]
  D --> F[Logging: run_log]
  E --> G[Validation notebook]
  F --> G
  H[Lakeflow Jobs: daily 07:00] -. orchestrates .-> C
```

## Technology stack

Databricks • Python • PySpark • SQL • Delta Lake • Unity Catalog • Lakeflow Jobs • HTML/JavaScript (public demo).

## Pipeline stages

| Stage | Implementation |
|---|---|
| Setup | `staging`, `output`, `logging` schemas and `staging.csv_files` volume |
| Ingestion | UTF-8 CSV, semicolon delimiter, headers, raw strings, timestamp-based BATCH_ID, overwrite |
| Transformation | European decimal conversion with TRY_CAST and COALESCE; left join ratings (unknown = 99); CIC character 3 classification; entity allocation join |
| Output | Append to `output.investment_report`; YEAR=2025, PERIOD=4; liquid clustering on YEAR, PERIOD, ENTITY_NR |
| Logging | `logging.run_log`: run_id, job_name, run_status, run_timestamp, row_count |
| Validation | Column presence, expected row count, NULL keys, duplicate keys, rating range; optional log reconciliation |
| Orchestration | Ingestion → transformation → validation, success dependencies, daily 07:00 schedule |

## Sample dataset and expected results

| Input | Rows |
|---|---:|
| investments_2025_Q4.csv | 10 |
| rating_mapping.csv | 20 |
| entity_allocation.csv | 6 |

Each investment maps to three reporting entities, producing **30 output records per batch** and 24 columns in the described implementation. Numeric source fields use DECIMAL(18,6). Group Total (entity 290) is a separate reporting level; do not combine it with legal entity totals. Keep currencies separate unless converted with approved rates.

## Reproduce in Databricks

1. Import the four exported source notebooks into a workspace with Unity Catalog and compatible compute.
2. Replace the catalog configuration with your own sandbox catalog.
3. Run `01_setup` and upload the three CSV files from `data/` into the volume.
4. Run `02_staging_ingestion`, `03_transformation`, and `04_validation` in order.
5. Verify the saved table schema, 30 rows in the current batch, clustering keys, SUCCESS log and five validation checks.
6. Configure a Lakeflow Job with these three processing notebooks and success dependencies. Use one concurrent run and configure 07:00 Europe/Amsterdam for local Dutch time (or 06:00 UTC for fixed CET).

The `notebooks/` directory is reserved for the actual exported workspace notebooks; they are not included in this starter package. Add them before presenting the repository as a reproducible Databricks project.

## Public interactive demo

The `docs/index.html` page runs a browser-side implementation of the sample-data transformations and five checks. It is not connected to Databricks and does not execute Spark, Delta writes, liquid clustering or scheduled jobs. No credentials are required. Open it locally or publish `main` / `docs` using GitHub Pages.

## Design decisions and limitations

- Preserve raw strings until conversion; zero fallback follows the assignment but production systems should track malformed values.
- Preserve investments with unmatched credit ratings via a left join; check missing allocation mappings before an inner join.
- Validate business keys within a batch. Reingesting the same source with a new batch ID creates another snapshot; production deduplication needs source tracking.
- Output and log writes are separate transactions; downstream validation failure does not roll back previously committed output.
- Sample-scale clustering demonstrates configuration, not measured performance gains.

## Evidence and demonstration

Add sanitized screenshots of Unity Catalog, the output schema and clustering, successful logging, validation summary, final job run and schedule to `screenshots/`. Only claim a successful automated run when verified in the workspace.

This is an educational project using supplied sample data. Confirm permission to publish the sample files and notebook contents before making the repository public.
