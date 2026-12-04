# NYC Taxi Data Platform: Architecture V1

## 1. Project Overview

The NYC Taxi Data Platform is a personal Data Engineering project designed to ingest, process, validate, and analyze New York City Yellow Taxi trip records.

The platform follows a **Databricks-first Lakehouse architecture** using Apache Spark, Delta Lake, Unity Catalog, and Databricks SQL.

Development follows an incremental approach, with implemented stages reviewed through functional checks and documented run results.

## 2. Architecture Overview

The implemented MVP data flow is:

**NYC TLC (Parquet) → Local Python acquisition → Manual RAW upload → Bronze Delta → Silver Delta → Gold Delta → SQL Dashboard**

Silver also routes rejected records to Quarantine. Acquisition and RAW upload occur before the manually triggered Lakeflow Job, whose tasks run Bronze, Silver and Gold in sequence.

The main components have distinct responsibilities:

| Component | Responsibility |
|---|---|
| Databricks | Main development and analytics platform |
| Apache Spark / PySpark | Distributed data processing |
| Unity Catalog | Data governance, metadata and permissions |
| Managed Volume | Raw source file storage |
| Delta Lake | Transactional table format |
| Lakeflow Jobs | Workflow orchestration |
| Databricks SQL | Analytical queries |
| AI/BI Dashboard | Business data visualization |

## 3. Data Organization

The implemented Unity Catalog organization is:

- **Catalog:** `workspace`
- **Schema:** `nyc_taxi`
- **Managed Volume:** `raw_data`
- **Historical foundation test table:** `smoke_test_delta`

Bronze, Silver, Quarantine and Gold are implemented as Delta tables inside the `nyc_taxi` schema.

## 4. Implemented Layers and Data Quality

### RAW and Bronze

RAW stores `yellow_tripdata_2025-01.parquet`, its JSON ingestion manifest and `taxi_zone_lookup.csv` in `/Volumes/workspace/nyc_taxi/raw_data/`.

The local Python script checks download completeness when Content-Length is supplied, validates Parquet signatures and calculates SHA-256. The manifest contains source URL, filename, period, batch ID, size, checksum, UTC timestamp and status. Bronze reads its batch metadata but does not independently verify the uploaded file checksum.

`bronze_trips` preserves source records and adds `source_file`, `ingested_at`, `batch_id` and `source_year_month`.

### Silver and Quarantine

Silver normalizes timestamps to `timestamp_ntz`, treats them as New York local time, casts numeric attributes and derives `trip_minutes`. Eleven rules assign rejection reasons:

| Reason | Rejection condition |
|---|---|
| `MISSING_TIMESTAMP` | Either trip timestamp is null |
| `INVALID_DURATION` | Duration is zero or negative |
| `EXTREME_DURATION` | Duration exceeds 360 minutes |
| `MISSING_DISTANCE` | Distance is null |
| `NEGATIVE_DISTANCE` | Distance is negative |
| `EXTREME_DISTANCE` | Distance exceeds 100 miles |
| `MISSING_AMOUNT` | Total amount is null |
| `EXTREME_AMOUNT` | Absolute total amount exceeds USD 1,000 |
| `INVALID_PASSENGER_COUNT` | Passenger count is negative |
| `MISSING_LOCATION` | Either location identifier is null |
| `OUTSIDE_SOURCE_PERIOD` | Pickup date falls outside the source month |

Thresholds are project-specific and informed by exploration. Zero distances, null passenger counts and negative amounts within the absolute threshold are not rejected by these rules. Missing locations are a rejection condition; zone-reference matching is a separate diagnostic.

Accepted records enter `silver_trips`; rejected records enter `silver_quarantine` with `quality_status` and all applicable `quality_reason` values. Outliers are excluded from analytics, not clipped or rewritten.

Bronze, Silver and Quarantine replace the processed month using Delta `replaceWhere` on `source_year_month`. This prevents batch-level duplication. Potential duplicates within the source remain because no unique trip identifier is available. Reprocessing does not promise identical ingestion timestamps.

### Gold Dimensional Model

All six tables are rebuilt using `CREATE OR REPLACE TABLE` from the available Silver data and zone reference.

| Table | Grain and keys |
|---|---|
| `dim_zone` | One row per taxi zone; key `zone_id`; borough, zone name and service zone |
| `dim_date` | One row per distinct Silver pickup date; key `date_key`; calendar and weekend attributes |
| `fact_trips` | One row per accepted source trip; `date_key`, `pickup_zone_id`, `dropoff_zone_id` |
| `gold_demand_by_hour` | Pickup zone, date and hour |
| `gold_demand_by_day` | Pickup zone and date |
| `gold_od_pairs` | Pickup and dropoff zone pair across all available fact records |

`dim_zone` serves both pickup and dropoff roles. Fact measures include `passenger_count`, `trip_distance`, `trip_minutes`, `fare_amount` and `total_amount`; timestamps and batch metadata are retained. These joins describe the logical model, not declared database constraints.

Each aggregate contains trip count, recorded total amount and average distance and duration. The dashboard calculates trip-weighted distance and duration averages: `SUM(group_average * trip_count) / SUM(trip_count)`.

Bronze asserts that the monthly persisted count equals the RAW count. Silver asserts that Bronze equals Silver plus Quarantine.

Gold reconciliation SQL compares Silver with the fact count and each aggregate's summed trip counts. Additional joins display missing dimension matches. These are diagnostic result sets for inspection, not automatic failure assertions: a count mismatch or missing dimension match does not by itself fail the notebook or Lakeflow Job. The final cross-layer reconciliation query is also diagnostic. No additional dimension-uniqueness test result is claimed.

The dashboard's date and weekday filters apply to the demand dataset. Origin-destination aggregates have no date grain; borough and pickup-zone filters cover both datasets.

## 5. Architecture Decisions

**ADR-001: Databricks as the primary platform**

Databricks is the main environment for analytical processing. The earlier Docker/Spark environment remains historical work and may be recovered later.

**ADR-002: Delta Lake for analytical tables**

Delta tables provide transaction management, schema controls, and table history.

**ADR-003: Separate file storage and analytical tables**

Source Parquet files are stored in a Unity Catalog Volume. Bronze, Silver, Quarantine and Gold are managed as Delta tables.

**ADR-004: Batch-first architecture**

NYC TLC monthly trip files are historical batches. Streaming is not implemented in the validated batch MVP.

## 6. Validated MVP and Remaining Limits

The January 2025 batch contains 3,475,226 Bronze records, 3,471,789 Silver records and 3,437 quarantined records, with approximately 99.901% acceptance. Reconciliation passed across the layers, and batch reprocessing did not increase counts.

The observed average distance decreased from 5.86 miles before outlier filtering to 3.09 miles for accepted trips; average accepted duration was 14.61 minutes.

The Lakeflow Job successfully executed Bronze, Silver and Gold tasks on Serverless in approximately 2.6 minutes. This is an observed run duration, not a general benchmark. The interactive AI/BI dashboard was created and published in the development workspace.

Source acquisition and RAW upload remain outside Lakeflow. Execution is manually triggered, Gold uses full refresh, and Free Edition resource limits apply. Automated execution with `run_tests=true` and importing the Job/dashboard definitions into another workspace remain unvalidated. The uploaded file checksum is not independently verified by Bronze, potential source duplicates are retained, and origin-destination dashboard analysis has no temporal filtering.

Validation covers January 2025 only. Multi-month ingestion, automated acquisition and scheduling, incremental Gold, broader automated tests, Kafka, Airflow, dbt, CI/CD and MLflow are future work. The portfolio MVP does not claim production readiness.

## 7. Development Approach

The project follows a milestone-based development strategy without fixed deadlines.

Each milestone includes:

- Understanding the underlying concepts.
- Implementing the required components.
- Testing functionality and data quality.
- Documenting technical decisions and results.
- Reviewing and versioning validated code and documentation in Git.

Progression depends on successful validation rather than predetermined durations.

## 8. V1 Milestone and Development History

The January batch MVP has met the functional milestone of ingestion, queryable Bronze/Silver/Gold tables, explicit quarantine handling, count reconciliation, repeatable batch processing, business analytics and a successful three-task Job.

Earlier Docker/Spark exploration and Databricks foundation work remain part of the development history. The [learning log](../learning-log.md) preserves the original foundation entries; the [README](../../README.md) describes the current MVP and reproduction steps.

The limits in Section 6 bound the validation scope; this milestone does not establish production readiness.
