# Bronze Layer — Raw Telecom Ingestion

**Script:** [Bronze_telecom.py](Bronze_telecom.py)

The Bronze pipeline uses Databricks Auto Loader with CSV input to ingest the four landing files:

- `plans.csv` → `bronze_plans`
- `subscribers.csv` → `bronze_subscribers`
- `usage.csv` → `bronze_usage`
- `tickets.csv` → `bronze_tickets`

Each table receives `ingestion_timestamp` and `source_file_name` metadata.

## Configuration

Update `SOURCE_PATH` in the script to the Unity Catalog Volume or cloud storage directory that contains the input files. Ensure the pipeline identity has read access to the location.

The Bronze layer is intended to preserve source values; standardization and business validation are handled in Silver.
