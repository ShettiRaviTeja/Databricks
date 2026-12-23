# Medallion Architecture
- Medallion Architecture is a data design pattern used in data engineering to organize data into multiple layers based on its level of processing and quality.
- It divide the data pipeline into three major layers:
  1. Bronze Layer - Raw Data
  2. Silver Layer - Cleaned and Transformed Data
  3. Gold Layer - Business-Ready Data
- The main purpose is to gradually improve the quality and usability of data as it moves from one layer to another.

## Real World Example:
- Imagine an e-commerce company like Amazon.
- It receives data from multiple sources:
    - Customer information from CRM.
    - Product information from ERP.
    - Orders from an order management system.
    - Payments from a payment system.
- The company needs to combine and process this data to generate business reports.
- Instead of directly processing raw data and generating reports, we organize it into Bronze, Silver, and Gold layers.

## Bronze Layer - Raw Data
- The Bronze Layer is the first layer of the Medallion Architecture.
- It stores raw data exactly as received from the source systems, with minimal or no transformations.
### What operations do we perform in Bronze?
- Generally:
    - Ingest data from different source systems.
    - Preserve the original data.
    - Add ingestion metadata, such as ingestion timestamp and source filename.
    - Maintain historical raw data when required.
    - Store data in Delta format for reliable processing.
- We generally avoid applying business transformations in this layer.
- Example using PySpark:
```
from pyspark.sql.functions import current_timestamp, lit

bronze_df = source_df \
    .withColumn("ingestion_timestamp", current_timestamp()) \
    .withColumn("source_system", lit("CRM"))

bronze_df.write \
    .format("delta") \
    .mode("append") \
    .saveAsTable("workspace.default.bronze_customers")
```
### Why do we preserve raw data?
- Imagine that we accidentally apply an incorrect transformation in the Silver Layer.
- If we have preserved the original data in Bronze, we can process it again and correct the mistake.
- Interview point: Bronze acts as the raw data storage layer and helps with data recovery, auditing, and reprocessing.

## Silver Layer - Cleaned and Transformed Data
- The Silver Layer is the second layer.
- It contains cleaned, validated, deduplicated, and standardized data derived from the Bronze Layer.
### What operations do we perform in Silver?
1. Remove duplicate records.
2. Handle NULL values.
3. Validate records.
4. Standardize data formats.
5. Apply necessary transformations.
6. Perform joins between related datasets.
7. Handle schema inconsistencies.
- Examples using PySpark:
```
from pyspark.sql.functions import col

silver_df = bronze_df.dropDuplicates(["customer_id"])

silver_df = silver_df.filter(
    col("customer_id").isNotNull()
)

silver_df = silver_df.fillna({
    "city": "Unknown"
})

silver_df.write \
    .format("delta") \
    .mode("overwrite") \
    .saveAsTable("workspace.default.silver_customers")
```
### Why do we need Silver?
- Suppose different source systems represent the same city differently:
  - Hyderabad
  - HYDERABAD
  - hyderabad
- We can standardize these values in Silver so that downstream systems work with consistent data.
- Interview point: Silver provides reliable, clean, and standardized data for further processing.

## Gold Layer - Business-Ready Data
- The Gold Layer is the final layer.
- It contains aggregated, business-oriented, and analytics-ready data derived from the Silver Layer.
- Business users generally consume Gold data for reporting and analytics.
- Suppose the Silver Layer contains customer and order information.
- We want to calculate total sales for each city.
- Example:
```
from pyspark.sql.functions import sum

gold_df = silver_orders_df.groupBy("city").agg(
    sum("amount").alias("total_sales")
)

gold_df.write \
    .format("delta") \
    .mode("overwrite") \
    .saveAsTable("workspace.default.gold_city_sales")
```
- This is useful for business dashboards and reports.

### What operations do we perform in Gold?
  - Aggregations.
  - Business calculations.
  - KPI generation.
  - Fact and dimension table creation.
  - Data modeling.
  - Preparing data for Power BI and other reporting tools.
- Interview point: Gold contains business-ready data optimized for reporting, analytics, and decision-making.

# How data flows through Medallion Architecture
```
       SOURCE SYSTEMS
      /      |       \
    CRM     ERP    Payments
      \      |       /
             |
             v
       BRONZE LAYER
          (Raw)
             |
             v
       SILVER LAYER
   (Cleaned and Validated)
             |
             v
        GOLD LAYER
    (Business Aggregations)
             |
             v
       POWER BI / REPORTS
```
