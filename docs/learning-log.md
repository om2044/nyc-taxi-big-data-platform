# NYC Taxi Data Platform: Learning Log

## Purpose

This document tracks technical progress, challenges, solutions, and lessons learned during the development of the NYC Taxi Data Platform.

Entries 01-04 are historical foundation snapshots. Their branch and pull request statuses describe that stage, not the current repository status. Later entries record the implemented MVP using repository evidence and the supplied validation results; no new Databricks runs were performed for this documentation update.

Each entry documents:

- Objective
- Implementation
- Issues encountered
- Resolution
- Lessons learned
- Validation evidence

---

## Entry 01: Databricks Environment and Unity Catalog

### Objective

Set up the initial Databricks environment and understand data organization through Unity Catalog.

### Implementation

- Executed a PySpark notebook using Serverless compute.
- Explored available catalogs using `SHOW CATALOGS`.
- Selected the `workspace` catalog.
- Created the `nyc_taxi` schema.
- Created the `raw_data` managed Volume.
- Explored the resources using Catalog Explorer.

### Lessons Learned

- Unity Catalog manages data governance, metadata, and permissions.
- Data assets follow the `catalog.schema.object` naming hierarchy.
- A schema logically groups tables and Volumes.
- Managed Volumes provide governed access to files.
- Logical data organization is different from physical cloud storage.

### Validation

The schema and managed Volume were successfully created and accessed through Databricks.

---

## Entry 02: Delta Lake and Parquet

### Objective

Understand Delta Lake and validate basic data storage operations.

### Implementation

- Created the `smoke_test_delta` table.
- Confirmed that the table uses the Delta format.
- Queried the table using SQL.
- Created a small Spark DataFrame.
- Wrote the DataFrame as Parquet files into the `raw_data` Volume.
- Successfully read the stored Parquet data.

### Lessons Learned

- Parquet is a columnar file format.
- Delta Lake is a transactional table format built on Parquet.
- A Delta table includes Parquet data files and a transaction log named `_delta_log`.
- Delta Lake supports transactions, table history, and schema management.
- A Unity Catalog Volume and a Delta table are different types of data objects.

### Validation

- Delta table creation and SQL reading succeeded.
- The Delta format was confirmed.
- Parquet write and read operations completed successfully.

---

## Entry 03: GitHub Integration with Databricks

### Objective

Connect the project repository to Databricks and establish a version-controlled development environment.

### Implementation

- Imported the existing GitHub repository into Databricks using Git folders.
- Configured GitHub authentication.
- Authorized the Databricks GitHub application to access the repository.
- Created the `feat/databricks-foundation` development branch.

### Issues Encountered

**Issue 1: Missing Git credentials**

Databricks could access the public repository but could not perform authenticated Git operations.

**Resolution:**

Configured GitHub authentication through Databricks account settings.

**Issue 2: Repository access denied**

The GitHub application did not initially have permission to access the selected repository.

**Resolution:**

Updated the GitHub application permissions to authorize repository access.

### Lessons Learned

- Git enables version control and change tracking.
- Branches isolate development work from the main codebase.
- Reading a public repository does not require the same permissions as writing to it.
- Git authentication and repository authorization are separate concerns.

### Validation

The Git folder was successfully connected, and the development branch was created.

---

## Entry 04: Repository Documentation

### Objective

Prepare the repository for structured and reproducible development.

### Work Prepared

- Define repository exclusions in `.gitignore`.
- Document the target architecture in `architecture-v1.md`.
- Introduce the platform in `README.md`.
- Record technical progress in this learning log.

### Lessons Learned

- Documentation is part of Data Engineering.
- Architecture documentation explains technical decisions and responsibilities.
- A README communicates project goals, implementation status, and usage.
- A learning log helps preserve debugging experience and technical reasoning.
- Features should be documented according to their actual implementation status.

### Validation

Foundation documentation committed and pushed
to the development branch. Pull request pending.

---

## Entry 05: Local Source Acquisition and Manifest

### Objective and Implementation

Prepare the official January 2025 Yellow Taxi batch with the [local Python ingestion script](../src/nyc_taxi/ingest.py). The script downloads in chunks, checks the reported content length when available, validates Parquet signatures and computes SHA-256. It creates a manifest with source, file, batch, period, size, checksum, UTC ingestion timestamp and status.

Existing source files are reused and checked; the manifest is regenerated. The Parquet file and manifest are manually uploaded to the RAW Unity Catalog Volume. The official TLC `taxi_zone_lookup.csv` is uploaded separately.

### Lessons and Validation Scope

The file and manifest supply Bronze ingestion metadata for the operational January batch. A checksum is a file fingerprint; the current Bronze notebook does not independently verify the uploaded file against it. Acquisition and upload are outside Lakeflow.

---

## Entry 06: Bronze Ingestion and Batch Reprocessing

### Objective and Implementation

Load RAW Parquet into `workspace.nyc_taxi.bronze_trips` with [the Bronze notebook](../Databricks/Notebooks/1_bronze_ingestion.ipynb), preserving source attributes and adding `source_file`, `ingested_at`, `batch_id` and `source_year_month`.

Initial ingestion creates the Delta table. Subsequent processing uses monthly `replaceWhere` replacement. The notebook asserts that the persisted monthly count equals the RAW count and exposes Delta details and history.

### Validation and Lessons

The validated batch contains **3,475,226 Bronze records**. Batch reprocessing was validated without increasing record counts. Replacement prevents duplicate batch ingestion; it does not deduplicate source trips or preserve an identical ingestion timestamp.

---

## Entry 07: Silver Normalization and Quarantine

### Objective and Implementation

Use [the Silver notebook](../Databricks/Notebooks/2_silver_transformation.ipynb) to normalize types, treat timestamps as New York local time, derive duration, and apply 11 quality rules. Accepted records enter `silver_trips`; rejected records enter `silver_quarantine` with quality status and rejection reasons.

Silver and Quarantine use monthly replacement. An assertion enforces Bronze = Silver + Quarantine. Zone-reference joins are separate diagnostics.

### Validation and Lessons

- Accepted Silver records: **3,471,789**.
- Quarantined records: **3,437**.
- Acceptance rate: approximately **99.901%**.

The counts reconcile to Bronze. Reprocessing was validated without increasing counts. Potential source duplicates are retained because there is no unique trip identifier. Negative monetary amounts within the configured absolute threshold remain accepted.

See [Architecture V1](architecture/architecture-v1.md) for all 11 conditions.

---

## Entry 08: Outlier Detection and Quality Rule Refinement

### Issue and Investigation

The observed average distance before outlier filtering was **5.86 miles**. Basic validity checks alone did not adequately describe extreme values.

The Gold notebook contains exploratory SQL for minimum, maximum, median and approximate 99th-percentile distance, distance threshold counts and a conditional average excluding extremes. Additional diagnostics examine duration, monetary amounts and dates outside the source month.

### Resolution and Lessons

The implemented Silver policy rejects distances above 100 miles, durations above 360 minutes, absolute total amounts above USD 1,000 and pickup dates outside the source month, alongside the other validity rules. Rejected records remain available in Quarantine.

After the quality refinement, the observed accepted-trip averages were **3.09 miles** and **14.61 minutes**. These are results of the final quality policy; they do not isolate the contribution of each rule. Outliers are excluded from analytics rather than clipped or rewritten.

A plausible aggregate does not establish data quality. Inspect distributions and preserve rejected records so threshold choices can be reviewed. No additional diagnostic counts or percentile values are claimed here.

---

## Entry 09: Gold Dimensional Modeling and Reconciliation

### Objective and Implementation

Build six Delta tables with [the Gold notebook](../Databricks/Notebooks/3_gold_analytics.ipynb):

- Dimensions: `dim_zone` and `dim_date`.
- Trip fact: `fact_trips`.
- Aggregates: `gold_demand_by_hour`, `gold_demand_by_day` and `gold_od_pairs`.

The fact retains accepted trips, measures, logical dimension keys and batch metadata. Aggregates describe hourly demand, daily demand and origin-destination activity. All six tables use full refresh through `CREATE OR REPLACE TABLE`.

### Validation and Lessons

Record reconciliation was successfully validated across the layers: the Silver count matches the fact count and each aggregate's summed trip counts.

**Gold reconciliation queries and dimension joins are diagnostic checks, not automatic failure assertions.** They display counts and missing-match results for inspection. A mismatch does not automatically fail the notebook or Job. This differs from the explicit Bronze and Silver assertions.

No additional automated dimension-uniqueness test result is claimed. Recorded monetary totals are not automatically revenue, and averages of grouped data require appropriate trip weighting.

---

## Entry 10: RUN_TESTS Debugging and Automation Preparation

### Debugging Focus

Preparing notebooks for Job execution required separating essential processing from optional test exercises. The repository history records this preparation; the current Bronze source explicitly states that ingestion setup must run regardless of `RUN_TESTS`.

Manifest loading, batch metadata and `df_raw` are prerequisites for downstream cells. Putting that setup inside a disabled test branch would leave required state unavailable. Optional reprocessing exercises should not be confused with normal ingestion.

### Implemented Resolution

Bronze and Silver initialize the `run_tests` widget with a default of `false` and derive the Boolean `RUN_TESTS` from it. Essential setup and normal processing remain outside optional test branches.

Bronze gates additional reprocessing and simulated schema-change exercises. Silver gates its additional reprocessing exercise. Core Bronze and Silver count assertions still execute during normal processing.

### Validation Scope and Lessons

The normal three-task workflow completed successfully. **Automated execution with `run_tests=true` has not been validated.** Earlier batch reprocessing validation must not be presented as validation of that automated mode.

Notebook dependencies must be initialized during a complete run, independently of optional tests or state left by interactive execution. This documentation records the code structure and existing debugging lesson without claiming an archived error message or an additional test run.

---

## Entry 11: Lakeflow Jobs Orchestration

### Objective and Implementation

Configure the [Lakeflow Job](../Databricks/Jobs/nyc_taxi_batch_pipeline.json) with sequential tasks:

`bronze_ingestion → silver_transformation → gold_analytics`

Downstream tasks require upstream success. The configuration allows one concurrent run, enables queueing and has no schedule. Notebook paths contain a workspace placeholder that must be adapted when configuring another workspace.

### Validation and Limits

All three tasks completed successfully on Databricks Serverless. The observed workflow duration was approximately **2.6 minutes**, describing one validated run rather than a general benchmark.

Execution is manually triggered. Source acquisition and RAW upload remain outside the Job. A successful Job does not establish that diagnostic Gold queries automatically enforce their expected results. Importing the exported configuration into a separate workspace has not been tested.

---

## Entry 12: Interactive AI/BI Dashboard

### Objective and Implementation

Create and publish an interactive dashboard from the Gold model. The [exported definition](../Databricks/Dashboards/nyc_taxi_mobility.lvdash.json) contains demand and origin-destination datasets, KPIs, temporal analysis, a weekday/hour heatmap and geographical views.

Average distance and duration use trip-weighted calculations. Borough and pickup-zone filters cover both datasets; date and weekday filters apply only to demand because the origin-destination aggregate has no date grain.

### Validation and Lessons

The dashboard was created and published in the development workspace. Importing the definition into a separate workspace remains untested.

Match filters to the grain and fields of each dataset. Preserve the distinction between recorded amounts and revenue, and avoid averaging pre-aggregated averages without weighting.

---

## Current MVP Status and Next Milestones

The implemented January 2025 MVP includes local acquisition and manifests, Bronze, Silver, Quarantine, six Gold tables, an interactive published dashboard and a successful three-task Lakeflow Job.

Remaining limits include manual acquisition and upload, manually triggered execution, Gold full refresh, Databricks Free Edition resources, unvalidated automated `run_tests=true` execution and untested cross-workspace imports. The MVP does not claim production readiness.

Future work, not completed features:

- Multi-month ingestion and consistent period parameterization.
- Automated acquisition, upload and scheduling.
- Incremental Gold processing and broader automated tests, including failure assertions for Gold diagnostics.
- Kafka, Airflow, dbt, CI/CD and MLflow.

See the [README](../README.md) for reproduction instructions and the [architecture document](architecture/architecture-v1.md) for implementation details.
