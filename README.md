# NYC Taxi Big Data Platform

A Databricks lakehouse portfolio project that turns NYC Yellow Taxi trip data into validated analytical tables and an interactive mobility dashboard.

**Status:** operational batch MVP, validated on January 2025. Source acquisition and RAW upload remain manual.

## Validated Results

| Metric | Result |
|---|---:|
| Bronze records | 3,475,226 |
| Accepted Silver records | 3,471,789 |
| Quarantined records | 3,437 |
| Acceptance rate | Approximately 99.901% |
| Silver quality rules | 11 |
| Gold tables | 6: two dimensions, one fact, three aggregates |
| Average accepted trip distance | 3.09 miles |
| Average distance before outlier filtering | 5.86 miles |
| Average accepted trip duration | 14.61 minutes |
| Successful Lakeflow tasks | 3 |
| Observed Serverless workflow duration | Approximately 2.6 minutes |

Record reconciliation passed across all layers. Batch reprocessing did not increase record counts. The interactive AI/BI dashboard was created and published.

The workflow duration describes one validated run; it is not a general performance benchmark.

## Architecture

```mermaid
flowchart TD
    TLC["NYC TLC Parquet"] --> ING["Local Python ingestion<br/>Validation, SHA-256 and manifest"]
    ING --> UP["Manual upload"]
    Z["TLC taxi zone CSV"] --> UP
    UP --> RAW["RAW Unity Catalog Volume"]
    subgraph JOB["Lakeflow Job: manually triggered"]
        B["Bronze: source records and metadata"]
        S["Silver: normalization and 11 quality rules"]
        Q["Quarantine: rejected records and reasons"]
        G["Gold: dimensions, fact and aggregates"]
        B --> S
        S -->|Accepted| G
        S -->|Rejected| Q
    end
    RAW --> B
    RAW -->|Zone reference| G
    G --> SQL["Databricks SQL"]
    SQL --> BI["Published AI/BI dashboard"]
```

## Technology and Data

**Stack:** Python standard library, Apache Spark, PySpark, Spark SQL, Parquet, Delta Lake, Unity Catalog, Lakeflow Jobs, Databricks SQL, AI/BI Dashboards, Git and GitHub.

**Environment:** Databricks Free Edition with Serverless compute.

**Source:** public NYC TLC Yellow Taxi trips, `yellow_tripdata_2025-01.parquet`, plus `taxi_zone_lookup.csv`. Obtain both from the official [NYC TLC Trip Record Data page](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page). Source files and generated manifests are excluded from version control.

## Layers, Quality and Reprocessing

| Layer | Responsibility |
|---|---|
| RAW | Preserve source Parquet, manifest and zone reference CSV |
| Bronze | Preserve source records and add file, ingestion timestamp, batch and period metadata |
| Silver | Normalize types, derive duration and retain records accepted by 11 rules |
| Quarantine | Preserve rejected records with quality status and rejection reasons |
| Gold | Publish six dimensional and analytical Delta tables |

Silver checks timestamps, duration, distance, amount, passenger counts, location identifiers and source-period consistency. Thresholds and all 11 rejection reasons are detailed in the [architecture documentation](docs/architecture/architecture-v1.md).

Timestamps are treated as New York local time using `timestamp_ntz`. Negative monetary amounts within the threshold are retained; recorded amounts are not automatically revenue.

Bronze, Silver and Quarantine replace the processed month with Delta `replaceWhere` on `source_year_month`. Gold uses full refresh with `CREATE OR REPLACE TABLE`.

Bronze and Silver assertions enforce RAW-to-Bronze and Bronze-to-Silver-plus-Quarantine count checks. Gold SQL queries compare Silver, fact and aggregate trip totals as diagnostics; mismatches do not automatically fail the Job.

The source has no unique trip identifier. Potential source duplicates are preserved; validated idempotency concerns batch reprocessing.

## Gold Model

| Tables | Purpose |
|---|---|
| `dim_zone`, `dim_date` | Taxi geography and pickup-date attributes |
| `fact_trips` | Accepted trips, measures, dimension keys and batch metadata |
| `gold_demand_by_hour`, `gold_demand_by_day` | Demand and recorded amounts by pickup zone and time |
| `gold_od_pairs` | Mobility between pickup and dropoff zones |

See the [architecture documentation](docs/architecture/architecture-v1.md) for table grains, keys and measures.

## Orchestration and Dashboard

The [Lakeflow Job](Databricks/Jobs/nyc_taxi_batch_pipeline.json) runs `bronze_ingestion → silver_transformation → gold_analytics`, requiring upstream success. It allows one concurrent run, enables queueing and has no schedule.

The [AI/BI dashboard](Databricks/Dashboards/nyc_taxi_mobility.lvdash.json) includes trip and amount KPIs, daily/hourly/weekday demand, a demand heatmap, pickup geography and origin-destination analysis.

Distance and duration KPIs use trip-weighted averages. Borough and pickup-zone filters cover both datasets; date and weekday filters apply only to demand. Origin-destination aggregates have no date grain.

## Repository Structure

```text
Databricks/
  Notebooks/
    1_bronze_ingestion.ipynb
    2_silver_transformation.ipynb
    3_gold_analytics.ipynb
  Jobs/nyc_taxi_batch_pipeline.json
  Dashboards/nyc_taxi_mobility.lvdash.json
docs/
  architecture/architecture-v1.md
  learning-log.md
src/nyc_taxi/ingest.py
```

## Reproduction

### 1. Download locally

From the repository root, run the [ingestion script](src/nyc_taxi/ingest.py):

```bash
python src/nyc_taxi/ingest.py
```

The script sets `YEAR = 2025` and `MONTH = 1`, checks downloads and Parquet signatures, computes SHA-256, and writes a JSON manifest:

```text
data/raw/yellow_tripdata_2025-01.parquet
data/raw/yellow_tripdata_2025-01.parquet.manifest.json
```

Existing Parquet files are reused and revalidated; the manifest is regenerated. Bronze consumes manifest metadata but does not recalculate the uploaded file checksum.

### 2. Prepare RAW storage

In an accessible `workspace` catalog, create the schema and managed Volume:

```sql
CREATE SCHEMA IF NOT EXISTS workspace.nyc_taxi;
CREATE VOLUME IF NOT EXISTS workspace.nyc_taxi.raw_data;
```

Manually upload the Parquet file, manifest and official `taxi_zone_lookup.csv` to `/Volumes/workspace/nyc_taxi/raw_data/`. The CSV is required by Silver reference diagnostics and the Gold zone dimension.

### 3. Execute the notebooks

Import the notebooks or use a Databricks Git folder. Run [Bronze](Databricks/Notebooks/1_bronze_ingestion.ipynb), then [Silver](Databricks/Notebooks/2_silver_transformation.ipynb), then [Gold](Databricks/Notebooks/3_gold_analytics.ipynb).

Bronze reads the January manifest; Silver hardcodes `PERIOD = "2025-01"`. Some diagnostic SQL also hardcodes January.

Keep `run_tests=false` for Bronze and Silver to match the normal workflow. Core count checks still run; automated execution with `run_tests=true` has not been validated.

### 4. Configure Lakeflow

Use the exported Job JSON to configure a Job. Replace `<WORKSPACE_PREFIX>` in notebook paths with the imported notebook location, verify dependencies, Serverless availability and permissions, then trigger manually.

### 5. Import the dashboard

Import the exported `.lvdash.json` into AI/BI Dashboards, select available SQL compute, verify queries and filter bindings, refresh and publish.

**Workspace adaptation:** reuse `workspace.nyc_taxi` and the RAW path, or adapt references consistently in workspace copies. Notebook paths, compute and permissions depend on the destination workspace. Job and dashboard imports have not been validated in a separate workspace.

## Current Limitations

- Validation covers January 2025 only; multi-month behavior remains unvalidated.
- Acquisition and RAW upload are outside Lakeflow and require manual steps.
- Gold tables use full refresh; workflow execution is manually triggered.
- Databricks Free Edition resource limits apply.
- Automated execution with `run_tests=true` remains unvalidated.
- Exported Job and dashboard definitions have not been tested in another workspace.
- Uploaded-file checksum verification and trip-level deduplication are not implemented.
- Origin-destination analysis does not support temporal filtering.
- This portfolio MVP does not claim production readiness.

## Future Roadmap

Planned, not implemented: multi-month ingestion and period parameterization; automated acquisition, upload and scheduling; incremental Gold processing; broader automated tests; Kafka; Airflow; dbt; CI/CD; MLflow.

The project evolved from local Docker/Spark exploration to Databricks. Historical foundation milestones remain documented in the [learning log](docs/learning-log.md).
