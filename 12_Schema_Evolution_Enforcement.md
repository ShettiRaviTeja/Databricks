# Schema Evolution and Schema Enforcement
# What is Schema Enforcement?
- Schema Enforcement means Delta Lake checks whether incoming data follows the existing table schema before allowing the data to be written.
- In simple words, it prevents unexpected columns or incompatible data types from entering the table.
- Example: Suppose we have an existing Delta Table called customers.
- Existing table schema:
      - customer_id : Integer
      - name : String
      - city : String
- Now, we receive a new DataFrame.
- Incoming DataFrame:
      - customer_id : Integer
      - name : String
      - city : String
      - salary : Integer
- Notice that the incoming DataFrame has an additional column called salary.
- If we try to append this DataFrame:
```
source_df.write \
    .format("delta") \
    .mode("append") \
    .saveAsTable("customers")
```
- Delta Lake will generally throw a schema mismatch error because the incoming DataFrame has an additional column that is not present in the existing table.
- This is called Schema Enforcement.
- To prevent downstream processing.

# What is Schema Evolution?
- Schema Evolution means allowing the existing table schema to change when incoming data contains new columns or supported schema changes.
- Initially, our Delta table contains:
      - customer_id
      - name
      - city
- Now, the source system introduces a new column called salary.
- Instead of throwing a schema mismatch error, we can allow Delta Lake to evolve the schema.

## How to enable Schema Evolution?
- We can use the mergeSchema option.
```
source_df.write \
    .format("delta") \
    .mode("append") \
    .option("mergeSchema", "true") \
    .saveAsTable("customers")
```

## Schema Evolution in Batch Processing
- In batch processing, we process a collection of data at once.
- For example:
    - Today, we receive customer data with three columns.
    - Tomorrow, the source system introduces a fourth column.
    - We want our Delta table to accommodate the new column.
- We can enable schema evolution using mergeSchema.
## Another approach : Auto Merge
```
spark.conf.set(
    "spark.databricks.delta.schema.autoMerge.enabled",
    "true"
)
```

## Schema Evolution in MERGE Operations
- We want to perform a MERGE and also add the new salary column.
- We can use schema evolution with MERGE:
```
from delta.tables import DeltaTable

target_delta = DeltaTable.forName(
    spark,
    "workspace.default.customers"
)

target_delta.alias("target").merge(
    source_df.alias("source"),
    "target.customer_id = source.customer_id"
).withSchemaEvolution() \
 .whenMatchedUpdateAll() \
 .whenNotMatchedInsertAll() \
 .execute()
```

## Schema Evolution in Streaming
- Imagine we are continuously receiving customer data from a source system.
- Initially, the source sends: customer_id, name, city
- After some time, the source introduces: customer_id, name, city, salary
- Our streaming pipeline needs to handle this schema change.
- Example : Streaming write with Schema Evolution
```
streaming_df.writeStream \
    .format("delta") \
    .option("checkpointLocation", "/checkpoints/customers") \
    .option("mergeSchema", "true") \
    .outputMode("append") \
    .toTable("customers")
```
