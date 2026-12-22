# Predictive Optimizations
- Predictive Optimization is a Databricks feature that automatically identifies and performs maintenance operations on eligible Unity Catalog managed tables to improve their performance and manage storage efficiently.
- In simple terms, instead of manually running maintenance commands, Databricks can automatically decide when certain optimizations are needed.

## Where can we use Predictive Optimization?
- It is supported for Unity Catalog managed tables.
- Because Databricks manages the storage lifecycle and metadata of managed tables, allowing it to perform maintenance operations automatically.
- With external tables, the customer manages the underlying storage location, so Predictive Optimization does not manage their maintenance in the same way.

## What operations does it perform?
- Predictive Optimization can automatically perform operations such as:
### A. OPTIMIZE
- It identifies small files and compacts them into larger files.
- Benefits:
    - Reduces small-file problems.
    - Reduces file-opening overhead.
    - Improves query performance.
- For Liquid Clustered tables, optimization also helps maintain the clustering layout.
### B. VACCUM
- It removes obsolete data files that are no longer required and have passed the retention period.
- Benefits:
    - Reduces unnecessary storage consumption.
    - Cleans up obsolete files.
### C. ANALYZE
- It collects or updates table statistics used by the query optimizer.
- Benefits:
    - Helps Spark choose better query execution plans.
    - Can improve join and query performance.
- The exact maintenance operations and scheduling are managed by Databricks.

## How to enable Predictive Optimization?
- You can enable it at different Unity Catalog Levels.
- At Catalog level:
```
ALTER CATALOG my_catalog
ENABLE PREDICTIVE OPTIMIZATION;
```
- At Schema Level:
```
ALTER SCHEMA my_catalog.my_schema
ENABLE PREDICTIVE OPTIMIZATION;
```
- At table level:
```
ALTER TABLE my_catalog.my_schema.my_table
ENABLE PREDICTIVE OPTIMIZATION;
```
- You can also check its current setting:
```
DESCRIBE TABLE EXTENDED my_catalog.my_schema.my_table;
```
