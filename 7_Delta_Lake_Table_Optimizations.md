# Delta Lake Table Optimizations
# 1. OPTIMIZE
- OPTIMIZE is a Delta Lake command used to improve the physical layout of data files by combining small files into larger, more efficient files.
- This process is called Compaction or Bin-Packing.
- Problem: Too many small files
- Suppose you are ingesting data into your Delta table every 10 minutes.
- Every time your pipeline runs, it writes a few records.
- After several executions, your table might look like this;
```
employees/
│
├── part-001.parquet  (10 KB)
├── part-002.parquet  (15 KB)
├── part-003.parquet  (8 KB)
├── part-004.parquet  (12 KB)
├── part-005.parquet  (20 KB)
├── part-006.parquet  (9 KB)
├── part-007.parquet  (15 KB)
└── part-008.parquet  (11 KB)
```
- You have eight small parquet files.
- Now suppose you execute: SELECT * FROM employees;
- Spark needs to discover and process multiple files.
- Having too many small files creates additional overhead:
  - File listing overhead
  - File opening overhead
  - Metadata processing overhead
  - More Spark tasks to schedule and execute
- This is known as Small File Problem.

## Solution : OPTIMIZE
- We can execute: OPTIMIZE employees;
- Delta Lake combines the small files into fewer, larger files.

## Important property : Idempotency
- OPTIMIZE compaction is idempotent.
- What does that mean?
- Suppose you execute:
```
OPTIMIZE employees;
```
- Delta Lake compact the small files
- Now execute it again.
- If no new data has been added and the file layout is already optimized, the second execution generally has no effect.
- This is called Idempotency.


# 2. Partitioning in Delta Lake
- Partitioning is a technique used to divide a large table into smaller physical storage directories based on the values of one or more columns.
- Example:
```
df.write \
  .format("delta") \
  .mode("overwrite") \
  .partitionBy("city") \
  .save("/mnt/orders")
```
- Now the physical directory structure looks like this:
```
orders/
│
├── city=Hyderabad/
│   ├── part-001.parquet
│   └── part-002.parquet
│
├── city=Bangalore/
│   ├── part-003.parquet
│   └── part-004.parquet
│
└── city=Chennai/
    ├── part-005.parquet
    └── part-006.parquet
```
- Notice that Spark stores the records in separate directories based on the city value.
- We should select the low cardinality columns, if we choose the high cardinality columns then it will become Over-partitioning.
- Databricks recommends avoiding traditional partitioning for many tables, particularly smaller tables. Liquid clustering is often preferred for new Databricks tables.


# 3. Z-ORDER BY
- Z-Ordering is a data layout optimization technique that colocates related column values in the same set of data files.
- It tries to organize data so that records with related values are stored closer together.
- Execute:
```
OPTIMIZE orders
ZORDER BY(customer_id);
```
- Z-Ordering reorganizes the data to colocate related values.
- Conceptually, the resulting files might look like:
```
File 1: Customer IDs 100–1000
File 2: Customer IDs 1001–2000
File 3: Customer IDs 2001–3000
File 4: Customer IDs 3001–4000
```
- Delta Lake can use file-level statistics to identify which files might contain customer ID 1050.
- It can skip files that definitely cannot contain that value.
- This is called Data Skipping.
- The important point is that Z-Ordering improves data locality, while data skipping uses statistics to avoid reading irrelevant files.

## What are Column Statistics? Why the first 32 columns?
- Delta Lake collects statistics about data stored in individual files.
- For example, suppose a Parquet file contains customer IDs.
```
part-001.parquet
customer_id:
100
150
200
250
300
```
- Delta Lake can maintain statistics like:
```
Min customer_id = 100
Max customer_id = 300
```
### What statistics are collected?
- Common file-level statistics include:
  - Minimum value
  - Maximum value
  - Number of null values
  - Number of records
- The first 32 columns have statistics collected.
- You can configure the number of columns using:
```
ALTER TABLE orders
SET TBLPROPERTIES (
    'delta.dataSkippingNumIndexedCols' = '50'
);
```
