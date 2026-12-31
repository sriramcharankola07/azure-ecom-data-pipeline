# Azure E-commerce Data Pipeline

An end-to-end, event-driven data engineering project on Azure. Daily sales files land in ADLS Gen2, Azure Data Factory starts a Databricks job, and the data moves through a **bronze → silver → gold** medallion architecture into a star schema for reporting. Data quality checks run on every load, and changes ship to dev and prod through **GitHub Actions + Databricks Asset Bundles**.

![Architecture](docs/architecture.png)

## Tech stack

| Area | Tools |
|---|---|
| Storage | Azure Data Lake Storage Gen2, Delta Lake |
| Processing | Azure Databricks (serverless), PySpark, Spark SQL, Auto Loader |
| Governance | Unity Catalog (catalog, schemas, external location, grants) |
| Orchestration | Databricks Jobs (task dependencies, retries, alerts), Azure Data Factory (storage event trigger) |
| CI/CD | GitHub, GitHub Actions, Databricks Asset Bundles, service principal (OAuth M2M), ADF Git integration |

## How it works

1. **Ingest.** A source system drops `sales_day_N.csv` (plus `products.csv` and `stores.csv`) into `ecom/retail_sales/landing/` in ADLS.
2. **Trigger.** The blob-created event goes through Event Grid to the ADF storage event trigger `tr_sales_file_arrived`, which runs pipeline `pl_ecom_daily`. Its Job activity starts the Databricks job using ADF's managed identity.
3. **Process.** The Databricks job `ecom_daily_pipeline` runs six tasks on serverless compute as a service principal:

| Task | Reads | Writes | Write mode |
|---|---|---|---|
| `bronze_sales` | landing CSVs (Auto Loader) | `bronze.sales` | append |
| `bronze_reference` | products / stores CSVs | `bronze.products`, `bronze.stores` | append |
| `silver_sales` | `bronze.sales` | `silver.sales`, `silver.sales_quarantine` | MERGE on `sale_id` |
| `silver_reference` | bronze reference + `silver.sales` | `silver.products`, `silver.stores` | overwrite |
| `gold` | silver tables | `fact_sales`, `dim_product`, `dim_store`, `dim_date` | overwrite |
| `dq_checks` | silver + gold | `gold.dq_results` | append |

4. **Report.** Gold is a star schema: `fact_sales` (one row per sale, gross and net amounts) joined to `dim_product`, `dim_store` (with a `-1` Unknown member) and `dim_date`.

## Layer design

- **Bronze**: raw data exactly as received, plus `_ingest_ts`, `_source_file` and `_file_mod_time`. Append-only, so the full history is kept and silver can be reprocessed. Auto Loader handles incremental files, schema tracking and schema evolution.
- **Silver**: cleaned and conformed data. Types are cast with `try_cast`, text is trimmed and standardised, multiple date formats are parsed, and rows that break business rules go to a quarantine table with a reason. `row_number()` keeps the latest version of each sale, so updates and cancellations are applied, and an idempotent `MERGE` upserts into `silver.sales`.
- **Gold**: star schema with surrogate keys and an Unknown dimension member, so facts never have NULL keys.

## Reliability

- **Idempotent by design.** The Auto Loader checkpoint skips files it has already processed. The silver MERGE updates rather than inserts when data is re-sent. Gold is rebuilt from silver.
- **Orchestration.** Task dependencies follow table reads and writes. Each task retries twice, 2 minutes apart. Duration warnings and timeouts are set at task and job level, failures send email alerts, and only one run can be active at a time.
- **Data quality task.** HARD checks fail the job: no duplicate `sale_id`, gold row count equals silver, no NULL keys. SOFT checks only log a warning: share of Unknown stores, data freshness. Every result is kept in `gold.dq_results`.
- **Recovery.** Delta time travel and `RESTORE` for bad writes, and Repair run to re-run only the failed and downstream tasks.

Tested failure scenarios: a re-sent file (no double counting), a file with a new column (Auto Loader schema evolution plus task retry), a duplicate injected into silver (assertion → alert → `RESTORE` → Repair run), and rollback of a bad release with `git revert`.

## CI/CD

| Event | Workflow | Action |
|---|---|---|
| Pull request to `develop` or `main` | `.github/workflows/ci.yml` | `databricks bundle validate` for dev and prod |
| Merge to `develop` | `.github/workflows/cd.yml` | `databricks bundle deploy --target dev` |
| Merge to `main` | `.github/workflows/cd.yml` | `databricks bundle deploy --target prod` |

- The job is defined as code in `resources/ecom_daily_pipeline.job.yml` and targets are set in `databricks.yml`.
- Deploys run as a service principal. Credentials and the alert email come from GitHub secrets, so neither is stored in the repo.
- ADF is Git-integrated: the collaboration branch is `main`, ARM templates are published to `adf_publish`, and the JSON lives in `/adf`.

## Repository structure

```
.
├── databricks.yml                     # bundle: targets dev / prod, variables
├── resources/
│   └── ecom_daily_pipeline.job.yml    # job definition (tasks, retries, alerts, schedule)
├── notebooks/
│   ├── setup/                         # environment and landing-zone checks
│   ├── bronze/                        # Auto Loader ingestion
│   ├── silver/                        # cleaning, quarantine, dedupe, MERGE
│   ├── gold/                          # star schema
│   └── quality/                       # data quality checks
├── adf/                               # Azure Data Factory pipeline, trigger, linked service (Git mode)
├── docs/
│   ├── architecture.png
│   └── data_dictionary.md
└── .github/workflows/                 # ci.yml, cd.yml
```

## Results (sample data)

| Table | Rows |
|---|---|
| bronze.sales | 605,240 (all files, including duplicates and bad rows) |
| silver.sales | 589,450 (one row per sale) |
| gold.fact_sales | 589,450 |

The sample data deliberately includes duplicates, updates, cancellations, nulls, bad types, mixed date formats, corrupt rows and schema changes (see `docs/data_dictionary.md`).

## Setup (summary)

1. Azure: resource group, ADLS Gen2 storage account, Databricks workspace (Premium), access connector with Storage Blob Data Contributor, Data Factory with Contributor on the workspace.
2. Unity Catalog: storage credential, external location, catalog `ecom_external_catalog` with bronze / silver / gold schemas.
3. CI/CD: a Databricks service principal with catalog grants; GitHub secrets `DATABRICKS_CLIENT_ID`, `DATABRICKS_CLIENT_SECRET`, `ALERT_EMAIL`.
4. ADF: Databricks linked service (managed identity), pipeline with a Job activity, storage event trigger on `retail_sales/landing/sales/*.csv`.

## Possible next steps

- Standardise business keys (`upper(trim())` on `sale_id` and `store_id`) before dedupe and MERGE.
- Separate dev and prod catalogs and storage paths through bundle variables and job parameters.
- SCD Type 2 for `dim_store`, and incremental gold using Change Data Feed.
- OIDC workload identity federation instead of a client secret.
