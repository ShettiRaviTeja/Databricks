# COPY INTO
- COPY INTO is a Databricks SQL command used to incrementally load data from files into a Delta table.
- Imagine you have an ADLS Gen2 folder:
```
/raw/customers/
    customers_01.csv
    customers_02.csv
    customers_03.csv
```
- You want to load these CSV files into a Bronze Delta Table.
- You can use COPY INTO.
- Syntax:
```
COPY INTO bronze_customers
FROM '/Volumes/workspace/default/retail_data/customers/'
FILEFORMAT = CSV
FORMAT_OPTIONS (
    'header' = 'true',
    'inferSchema' = 'true'
);
```
## How does COPY INTO work?
- Suppose the source folder initially contains:
  - customers_01.csv
  - customers_02.csv
- You execute COPY INTO.
- Both files are loaded into the Delta table.
- Now another file arrives: customers_03.csv
- You execute the same COPY INTO command again.
- Databricks identifies that customers_01.csv and customers_02.csv have already been processed.
- It processes only the new file.
- This makes COPY INTO an incremental and idempotent file ingestion mechanism.

- Important points
    1. It tracks previously processed files.
    2. Repeated executions avoid reloading already processed files.
    3. It is suitable for incremental batch ingestion.
    4. You can execute it manually or schedule it through Databricks Workflows.
    5. It supports file formats such as CSV, JSON, Parquet and other supported formats.


# Auto Loader
- Auto Loader is a Databricks feature used to incrementally and continuously ingest new files from cloud storage.
- It uses the cloudFiles source format.
- Imagine you have an ADLS Gen2 folder:
```
/raw/customers/
    customers_01.csv
    customers_02.csv
```
- Today, two files arrive.
- Tomorrow, another 100 files arrive.
- The following day, another 500 files arrive.
- Instead of manually executing ingestion logic whenever new files arrive, Auto Loader can automatically discover and process new files.

## How does Auto Loader work?
- Auto Loader uses:
    - File discovery mechanisms.
    - Schema inference and schema evolution capabilities.
    - Checkpointing to track processing progress.
    - Structured Streaming to incrementally process incoming files.
- There are two main file discovery approaches:
1. Directory listing mode
   - Auto Loader periodically lists the source directory to discover new files.
2. File notification mode
   - Auto Loader uses cloud storage event notifications to discover new files more efficiently.
   - For Azure, this can involve Azure Event Grid and related notification infrastructure.

## Auto Loader Practical Example
- Let's say you have CSV files arriving in ADLS Gen2.
- You want to load them into a Bronze Delta table.
### Step 1: Define the source path
```
source_path = "abfss://bronze@storageaccount.dfs.core.windows.net/customers/"
```
### Step 2: Define the schema location
```
schema_path = "/Volumes/workspace/default/retail_data/schema/"
```
- Auto Loader uses this location to store schema information.
### Step 3: Define the checkpoint location
```
checkpoint_path = "/Volumes/workspace/default/retail_data/checkpoint/"
```
- The checkpoint maintains information about the streaming progress.
### Step 4: Read using Auto Loader
```
df = (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "csv")
    .option("header", "true")
    .option("cloudFiles.schemaLocation", schema_path)
    .load(source_path)
)
```
### Step 5: Write into the Bronze Delta Table
```
(
    df.writeStream
    .format("delta")
    .option("checkpointLocation", checkpoint_path)
    .outputMode("append")
    .toTable("workspace.bronze.customers")
)
```
- Now Auto Loader can incrementally process new files and append their records to the Bronze Delta Table.
