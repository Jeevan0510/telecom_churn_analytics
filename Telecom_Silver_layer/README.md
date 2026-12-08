# Silver Layer — Cleaning and Validation

The Silver layer standardizes and validates each telecom domain using PySpark and Lakeflow materialized views.

## Files

- `complete_silver.py`: shared utilities for text cleanup, safe casting, validation, duplicate counting, and rejection metadata.
- `Subscribers_silver.py`: subscriber validation and clean/rejected outputs.
- `Plans_silver.py`: plan validation and clean/rejected outputs.
- `Usage_silver.py`: usage validation and clean/rejected outputs.
- `tickets_silver.py`: support-ticket validation and clean/rejected outputs.

## Output Pattern

Each domain creates a validated intermediate dataset, a clean dataset filtered to `record_status = 'VALID'`, and a rejected dataset filtered to `record_status = 'REJECTED'`.

Rejected rows retain validation reasons and are stamped with a rejection timestamp. See [Data Quality Rules](../docs/data_quality_rules.md).

## Configuration

The domain scripts currently import `complete_silver.py` through a workspace-specific path. Update that import to the location used by your Databricks pipeline or package the shared module with the project.
