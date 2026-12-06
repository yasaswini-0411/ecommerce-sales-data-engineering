
# Code Review Notes

This document records technical observations identified while reviewing the exported Databricks pipeline scripts.

## 1. Bronze Layer

- Uses Databricks Auto Loader to ingest CSV files.
- Adds ingestion timestamps.
- Captures source file metadata.

## 2. Silver Layer

- Performs string trimming and standardization.
- Handles blank values.
- Converts order dates, quantities and unit prices into appropriate data types.
- Calculates order amounts.

## 3. Gold Layer – Items to Review

The following items should be validated before using the Gold datasets for business reporting.

### City Sales
- The current total revenue calculation uses `SUM(unit_price)`.
- Average order value currently uses `AVG(unit_price)`.
- Review whether these should use the calculated `order_amount` instead.

### Category Sales
- The current script uses `SUM(order_id)` for total revenue.
- It uses `AVG(order_id)` for average order value.
- These calculations should be reviewed and replaced with appropriate monetary aggregations.

### Product Sales
- Revenue calculations are currently commented out.
- The ranking is based on total order records but is labelled `revenue_rank`.
- Review the ranking logic and labels before reporting product revenue.

### Delivered Orders
- The current script reads from `silver_orders_cleaned`.
- Review whether it should read from `silver_orders_typed` to use standardized data types and calculated order amounts.

## 4. Validation Recommendations

Before production use:

- Validate revenue calculations against source records.
- Check null and duplicate records.
- Validate order date and numeric conversions.
- Verify Gold aggregations against expected business results.
- Test pipeline execution and dependencies.

**Note:** These are review observations, not confirmed production failures. Validate the business logic against the intended reporting requirements.
