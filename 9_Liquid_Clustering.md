# Liquid Clustering in Delta Lake
- Liquid Clustering is a data-layout optimization technique in Delta Lake that organizes data based on selected columns to improve query performance.
- It is designed to overcome some limitations of traditional partitioning and Z-ORDER.

## Replaces Partitioning and Z-ORDER
- Traditionally, we used two techniques to improve query performance.
  - Partitioning : Divides data into physical directories based on partition-column values.
  - Z-ORDER : Reorganizes data files to improve data locality and data skipping.
- Liquid Clustering provides a more flexible way to organize data without requiring us to create static partitions.
- To create the liquid clustering:
```
CREATE TABLE orders (
    order_id INT,
    customer_id INT,
    city STRING,
    order_date DATE,
    amount DOUBLE
)
USING DELTA
CLUSTER BY (customer_id, order_date);
```
### CLUSTER BY column_name
- We can define clustering columns when creating a table.
```
CREATE TABLE employees (
    emp_id INT,
    emp_name STRING,
    department STRING,
    salary DOUBLE
)
USING DELTA
CLUSTER BY (department);
```
- We can also enable clustering on an existing table:
```
ALTER TABLE employees
CLUSTER BY (department);
```
### How do we choose clustering columns?
- Choose columns frequently used in:
  - WHERE conditions
  - JOIN conditons
  - Common filtering operations

### Limitation - First 32 Columns
- The first-32-columns limitation is associated with the default data-skipping statistics configuration in certain Delta table configurations. It is not a universal requirement that Liquid Clustering columns must physically appear among the first 32 table columns.
- In supported configurations, you can use:
```
ALTER TABLE employees
SET TBLPROPERTIES (
    'delta.dataSkippingStatsColumns' = 'department, salary'
);
```

### OPTIMIZE After Incremental Data Ingestion
- Suppose you initially load 1 million records into your table.
```
CREATE TABLE orders
USING DELTA
CLUSTER BY (customer_id);

OPTIMIZE orders;
```
- Delta Lake reorganizes the data according to the clustering columns.
- Now suppose you ingest another 100,000 records tomorrow.
- Those newly written files might not follow the existing optimized layout.
- Therefore, you should run: OPTIMIZE orders;

### Two approaches are available:
1. Manual Optimization: Run OPTIMIZE after incremental ingestion or according to your maintenance schedule.
2. Predictive Optimization: Databricks automatically manages supported maintenance operations for eligible Unity Catalog managed tables.

### Automated Clustering - CLUSTER BY AUTO
- Instead of manually selecting clustering columns, we can allow Databricks to determine suitable clustering columns.
```
CREATE TABLE orders (
    order_id INT,
    customer_id INT,
    city STRING,
    order_date DATE,
    amount DOUBLE
)
USING DELTA
CLUSTER BY AUTO;
```
- Here, Databricks can automatically identify appropriate clustering columns based on query patterns and other available information.

### Revert - CLUSTER BY NONE
- Suppose you initially created a table using:
```
CREATE TABLE orders
USING DELTA
CLUSTER BY (customer_id);
```
- Later, you decide that you no longer want Liquid Clustering.
- You can disable it using:
```
ALTER TABLE orders
CLUSTER BY NONE;
```
- This removes the clustering-column configuration.
- However, remember:
  - It does not delete the table.
  - It does not delete the records.
  - It does not automatically restore the previous physical layout.
  - Existing physical data layout may remain until further optimization or rewriting.
