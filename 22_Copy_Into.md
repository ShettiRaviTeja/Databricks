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
