# Gold Layer — Business Analytics

The Gold layer aggregates clean Silver datasets into business-facing materialized views.

| Script | Output | Purpose |
|---|---|---|
| `Churn_summary_gold.py` | `gold_churn_summary` | Churn and subscriber metrics by region and plan |
| `Churn_drivers_gold.py` | `gold_churn_drivers` | Churn segmentation by plan, support volume, and network band |
| `usage_summary_gold.py` | `gold_usage_summary` | Usage and revenue metrics by month, region, and plan type |
| `Ticket_summary_gold.py` | `gold_ticket_summary` | Support-ticket volume, status, priority, and resolution metrics |

These views are designed for downstream Databricks SQL and BI reporting. They use the validated clean Silver tables, so rejected records are excluded from the business aggregates.
