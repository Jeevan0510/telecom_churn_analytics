# Telecom Churn Analytics | End-to-End Data Engineering

An end-to-end telecom subscriber analytics project built with **Azure Databricks**, **PySpark**, **Lakeflow Spark Declarative Pipelines**, and the **Medallion Architecture (Bronze → Silver → Gold)**.

The project ingests subscriber, plan, usage, and support-ticket data; validates and standardizes records; separates rejected data; and creates curated analytics to explore subscriber churn, churn drivers, customer usage, billing, and support performance.

![Telecom Data Architecture](Images/telecom_architeture.png)

## Table of Contents

- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Dataset](#dataset)
- [Repository Structure](#repository-structure)
- [Medallion Layers](#medallion-layers)
- [Gold Analytics](#gold-analytics)
- [Data Quality and Validation](#data-quality-and-validation)
- [How to Run](#how-to-run)
- [Business Questions](#business-questions)
- [Documentation and Resources](#documentation-and-resources)
- [Implementation Notes](#implementation-notes)
- [Future Enhancements](#future-enhancements)

## Business Problem

Telecom providers collect data about subscriber profiles, plan subscriptions, monthly usage, billing, and customer support interactions. These datasets can contain inconsistent text, invalid dates or numeric values, missing identifiers, duplicate business keys, and mismatched status information.

Without a consistent data pipeline, churn reporting and customer experience analysis can become unreliable. This project demonstrates how raw operational datasets can be transformed into validated, analytics-ready data products.

## Project Objectives

- Ingest multiple telecom CSV datasets into a traceable Bronze layer.
- Add ingestion timestamps and source-file metadata.
- Standardize text, dates, timestamps, and numeric fields in Silver.
- Apply business validation rules and identify duplicate keys.
- Preserve rejected records with validation reasons and rejection timestamps.
- Publish Gold-level metrics for churn, churn drivers, usage, and support tickets.
- Prepare trusted datasets for Databricks SQL or BI dashboard development.

## Architecture

The pipeline follows the Medallion Architecture.

```text
CSV source datasets
(subscribers, plans, usage, tickets)
              |
              v
        BRONZE LAYER
 Auto Loader ingestion + metadata
              |
              v
        SILVER LAYER
 Type conversion + standardization
 Validation + duplicate checks
          /           \
         v             v
 Validated clean     Rejected records
          |
          v
         GOLD LAYER
 Churn + churn drivers
 Usage + ticket summaries
          |
          v
 Databricks SQL / BI reporting
```

### Architecture Diagram

![Telecom Architecture](Images/telecom_architeture.png)

### Data Pipeline

![Telecom Pipeline](Images/telecom_pipeline.png)

### Workflow

![Telecom Workflow](Images/telecom_workflow.png)

## Technology Stack

| Technology | Purpose |
|---|---|
| Azure Databricks | Cloud data engineering workspace |
| PySpark | Data ingestion, transformation, validation, and aggregation |
| Lakeflow Spark Declarative Pipelines | Declarative pipeline tables and materialized views |
| Apache Spark | Distributed processing |
| Auto Loader | Incremental file ingestion from cloud storage |
| Delta tables | Managed pipeline outputs in Databricks |
| CSV | Source datasets |
| Git and GitHub | Version control and project documentation |

## Dataset

The repository contains four source datasets:

| File | Description |
|---|---|
| `data/subscribers.csv` | Subscriber profile, activation/churn information, region, plan, and status |
| `data/plans.csv` | Plan attributes such as plan type, fees, usage limits, and contract length |
| `data/usage.csv` | Subscriber usage metrics and monthly bill amounts |
| `data/tickets.csv` | Support ticket category, priority, status, creation date, and resolution time |

The data is provided for analytics and project demonstration. See [Data Dictionary](docs/data_dictionary.md) for the main fields and [Data Quality Rules](docs/data_quality_rules.md) for validation logic.

## Repository Structure

```text
telecom_churn_analytics/
├── telecom_bronze_layer/
│   ├── Bronze_telecom.py
│   └── README.md
├── Telecom_Silver_layer/
│   ├── complete_silver.py
│   ├── Subscribers_silver.py
│   ├── Plans_silver.py
│   ├── Usage_silver.py
│   ├── tickets_silver.py
│   └── README.md
├── Telecom_Gold_Layer/
│   ├── Churn_summary_gold.py
│   ├── Churn_drivers_gold.py
│   ├── usage_summary_gold.py
│   ├── Ticket_summary_gold.py
│   └── README.md
├── data/
│   ├── subscribers.csv
│   ├── plans.csv
│   ├── usage.csv
│   └── tickets.csv
├── Images/
│   ├── telecom_architeture.png
│   ├── telecom_pipeline.png
│   └── telecom_workflow.png
├── docs/
│   ├── Telecom_Subscriber_Churn_Project_Documentation.docx.pdf
│   ├── data_dictionary.md
│   └── data_quality_rules.md
└── README.md
```

## Medallion Layers

### 1. Bronze Layer — Raw Ingestion

**Script:** [Bronze_telecom.py](telecom_bronze_layer/Bronze_telecom.py)

Uses Auto Loader to ingest the four CSV files and creates these streaming tables:

- `bronze_plans`
- `bronze_subscribers`
- `bronze_usage`
- `bronze_tickets`

The ingestion logic adds `ingestion_timestamp` and `source_file_name` metadata to each dataset.

**Purpose:** retain source records and support ingestion traceability.

### 2. Silver Layer — Standardization and Validation

**Scripts:** [Silver transformations](Telecom_Silver_layer/)

The shared utility module `complete_silver.py` provides reusable functions for trimming text, safe date/timestamp conversion, safe numeric casting, validation metadata, duplicate-key counts, and rejection timestamps.

Each domain creates a validated dataset, a clean dataset containing records marked `VALID`, and a rejected dataset containing records marked `REJECTED`.

| Domain | Clean output | Rejected output |
|---|---|---|
| Subscribers | `silver_subscribers` | `silver_subscribers_rejected` |
| Plans | `silver_plans` | `silver_plans_rejected` |
| Usage | `silver_usage` | `silver_usage_rejected` |
| Tickets | `silver_tickets` | `silver_tickets_rejected` |

Validated intermediate outputs are also created for each domain. Rejected records retain `validation_reason` and receive `rejected_timestamp`.

**Purpose:** produce standardized records for analytics while keeping data-quality failures visible.

### 3. Gold Layer — Business Analytics

**Scripts:** [Gold transformations](Telecom_Gold_Layer/)

| Gold materialized view | Business purpose |
|---|---|
| `gold_churn_summary` | Subscriber, active, churned, and churn-rate metrics by region and plan |
| `gold_churn_drivers` | Churn rates across plan, ticket-volume, and network-quality bands |
| `gold_usage_summary` | Monthly usage, revenue, and average usage/revenue per subscriber |
| `gold_ticket_summary` | Ticket volumes, statuses, priority, and resolution metrics |

**Purpose:** provide aggregated datasets for management reporting and customer-retention analysis.

## Gold Analytics

### Churn Summary
Compare active and churned subscribers, churn rates, and churn reasons across regions and plans.

### Churn Drivers
Explore how churn relates to plan type, support-ticket volume, unresolved tickets, and network-quality indicators derived from dropped calls.

### Usage Summary
Track data consumption, voice minutes, SMS, dropped calls, and bill revenue over time by region and plan type.

### Ticket Summary
Monitor support workload by month, region, and category, including open, escalated, resolved, high-priority, and resolution-time measures.

## Data Quality and Validation

Silver transformations apply domain-specific validation, including:

- Required business identifiers and descriptive fields.
- Allowed values for gender, subscriber status, plan type, ticket category, priority, and ticket status.
- Safe date and numeric conversions.
- Positive or non-negative checks for plan fees, usage, bill amounts, call counts, and resolution time where applicable.
- Status/date consistency checks for churned subscribers and resolved tickets.
- Duplicate business-key detection for subscriber, plan, usage, and ticket identifiers.

The validation functions build a `validation_reason` string and set `record_status` to `VALID` or `REJECTED`. Review the detailed [Data Quality Rules](docs/data_quality_rules.md).

## How to Run

1. **Prepare Databricks.** Use a workspace with access to Lakeflow Spark Declarative Pipelines and the required cloud storage/Unity Catalog permissions.
2. **Upload the CSV files.** Place `subscribers.csv`, `plans.csv`, `usage.csv`, and `tickets.csv` in the configured landing location.
3. **Configure the source path.** Update `SOURCE_PATH` in `telecom_bronze_layer/Bronze_telecom.py` to your landing Volume.
4. **Configure shared Silver utilities.** Update the import path in the Silver scripts so `complete_silver.py` is available in your pipeline environment.
5. **Create the pipeline.** Add the Bronze, Silver, and Gold Python files to a Lakeflow Spark Declarative Pipeline.
6. **Run and validate.** Run the pipeline and check the Bronze tables, Silver clean/rejected outputs, and Gold materialized views.
7. **Connect reporting.** Use the Gold outputs in Databricks SQL or a BI tool to build churn and customer-experience dashboards.

See [Project Documentation](docs/Telecom_Subscriber_Churn_Project_Documentation.docx.pdf) for additional project details.

## Business Questions

- What is the overall subscriber churn rate?
- Which regions and plans have the highest churn?
- Which churn reasons contribute most to subscriber loss?
- Is churn associated with frequent support tickets or unresolved tickets?
- How does churn vary across network-quality bands?
- How do usage and revenue vary by region and plan type?
- Which ticket categories have the highest volume or resolution time?
- How many source records are rejected by each validation rule?

## Documentation and Resources

- [Project Documentation (PDF)](docs/Telecom_Subscriber_Churn_Project_Documentation.docx.pdf)
- [Architecture Diagram](Images/telecom_architeture.png)
- [Pipeline Diagram](Images/telecom_pipeline.png)
- [Workflow Diagram](Images/telecom_workflow.png)
- [Data Dictionary](docs/data_dictionary.md)
- [Data Quality Rules](docs/data_quality_rules.md)
- [Bronze Layer](telecom_bronze_layer/README.md)
- [Silver Layer](Telecom_Silver_layer/README.md)
- [Gold Layer](Telecom_Gold_Layer/README.md)

## Implementation Notes

- The source path and shared Silver utility import path are currently configured for a specific Databricks workspace. Update them before deploying in another workspace.
- The Gold layer reports churn and churn drivers using the clean Silver datasets; rejected records are not included in those metrics.
- The Gold views are aggregated analytical outputs. A dashboard/reporting layer can be connected to them separately.

## Future Enhancements

- Parameterize storage paths and workspace-specific configuration.
- Add pipeline-level reconciliation and automated data-quality tests.
- Add a Gold-level quality summary for rejected records by domain and rule.
- Add trend and cohort analyses for retention and churn.
- Build a Databricks SQL or Power BI dashboard on top of Gold views.
- Add pipeline monitoring, failure notifications, and documentation for deployment.

---

## Author

**Jeevan Kanumalaputi**

- GitHub: [Jeevan0510](https://github.com/Jeevan0510)
- Project: [Telecom Churn Analytics](https://github.com/Jeevan0510/telecom_churn_analytics)
