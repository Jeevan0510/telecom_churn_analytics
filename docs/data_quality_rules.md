# Telecom Data Quality Rules

This document summarizes the validation behavior implemented in the Silver-layer PySpark transformations. The code is the source of truth; update this document whenever validation logic changes.

## Shared Processing

The shared module `Telecom_Silver_layer/complete_silver.py` provides:

- Text trimming.
- Safe date and timestamp parsing using `try_to_timestamp`.
- Safe numeric conversion using `try_cast`.
- Validation reason aggregation.
- `record_status` assignment (`VALID` or `REJECTED`).
- Duplicate counts by business key.
- Rejection timestamp metadata.

If a rule condition is null or false, the record is marked with the corresponding validation reason.

## Subscriber Rules

- Subscriber ID and subscriber name must be present.
- Gender must be one of `MALE`, `FEMALE`, or `OTHER`.
- Region and plan ID must be present.
- Activation date must parse and must not be in the future.
- Subscriber status must be `ACTIVE` or `CHURNED`.
- Churned subscribers must have a churn date on or after activation.
- Active subscribers must not have a churn date.
- Churn reason may be null or one of the accepted values: `PRICE`, `NETWORK_QUALITY`, `COMPETITOR_OFFER`, `POOR_SERVICE`, or `RELOCATION`.
- Subscriber ID must be unique.

## Plan Rules

- Plan ID and plan name must be present.
- Plan type must be `PREPAID` or `POSTPAID`.
- Monthly fee and data limit must be greater than zero.
- Voice limit and contract months must be non-negative.
- Plan ID must be unique.

## Usage Rules

- Usage ID and subscriber ID must be present.
- Usage month must parse as a date.
- Data used, voice minutes, SMS count, dropped calls, and bill amount must be non-negative.
- Usage ID must be unique.

## Ticket Rules

- Ticket ID and subscriber ID must be present.
- Created date must parse and must not be in the future.
- Category must be one of `BILLING`, `NETWORK`, `DEVICE`, `PLAN_CHANGE`, or `OTHER`.
- Priority must be `LOW`, `MEDIUM`, or `HIGH`.
- Ticket status must be `OPEN`, `RESOLVED`, or `ESCALATED`.
- Resolved tickets require a non-negative resolution time.
- Open or escalated tickets require resolution time to be null.
- Ticket ID must be unique.

## Outputs

Each domain has a validated intermediate view/table, a clean Silver output, and a rejected Silver output. Rejected records include `validation_reason`, `record_status`, and `rejected_timestamp`.

## Important Considerations

- Duplicate detection is based on the configured business-key column. All rows sharing a key are marked as duplicate; the logic does not select a single winning record.
- Numeric values are safely cast. Invalid values become null and are then rejected when a corresponding non-null rule applies.
- The rules represent the current implementation and should be reviewed against actual telecom business definitions before production use.
