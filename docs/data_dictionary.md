# Telecom Churn Analytics — Data Dictionary

This dictionary summarizes the four source datasets and the principal fields used by the pipeline. Refer to the CSV headers and Silver transformation scripts for the exact schema.

## Subscribers — `data/subscribers.csv`

| Field | Meaning |
|---|---|
| `subscriber_id` | Unique subscriber business identifier |
| `subscriber_name` | Subscriber display name |
| `gender` | Subscriber gender category |
| `region` | Subscriber region |
| `plan_id` | Plan identifier associated with subscriber |
| `activation_date` | Subscriber activation date |
| `churn_date` | Churn date when subscriber has churned |
| `subscriber_status` | Active or churned status |
| `churn_reason` | Recorded reason for churn, when available |

## Plans — `data/plans.csv`

| Field | Meaning |
|---|---|
| `plan_id` | Plan business identifier |
| `plan_name` | Plan name |
| `plan_type` | Prepaid or postpaid classification |
| `monthly_fee` | Recurring plan fee |
| `data_limit_gb` | Included data allowance in GB |
| `voice_limit_minutes` | Included voice allowance in minutes |
| `contract_months` | Contract duration in months |

## Usage — `data/usage.csv`

| Field | Meaning |
|---|---|
| `usage_id` | Unique usage record identifier |
| `subscriber_id` | Subscriber associated with the usage record |
| `usage_month` | Month/date represented by the usage record |
| `data_used_gb` | Data consumption in GB |
| `voice_minutes` | Voice minutes consumed |
| `sms_count` | SMS count |
| `dropped_calls` | Dropped-call count |
| `bill_amount` | Bill amount associated with usage |

## Tickets — `data/tickets.csv`

| Field | Meaning |
|---|---|
| `ticket_id` | Unique support ticket identifier |
| `subscriber_id` | Subscriber associated with the ticket |
| `created_date` | Ticket creation date |
| `category` | Ticket issue category |
| `priority` | Ticket priority |
| `ticket_status` | Open, resolved, or escalated status |
| `resolution_hours` | Resolution duration in hours; null for unresolved tickets |

## Pipeline Metadata

Bronze ingestion adds:

- `ingestion_timestamp`: timestamp when the record is ingested.
- `source_file_name`: source file path from Spark file metadata.

Silver validation adds fields such as `record_status`, `validation_reason`, and `duplicate_count` to validated outputs. Rejected outputs also include `rejected_timestamp`.
