# Data Warehousing using Databricks SQL (DBSQL)
## What is Data Warehousing?
- A Data Warehouse is a centralized system that collects data from multiple sources, transforms it into a structured format, and makes it available for analytical queries and business reporting.

## What is Databricks SQL (DBSQL)?
- Databricks SQL is the data warehousing capability of the Databricks Lakehouse Platform.
- It allows us to:
  - Write and execute SQL queries
  - Build analytical data models
  - Create tables and views
  - Perform ETL using SQL
  - Create dashboards
  - Monitor query performance
  - Connect external BI tools
- Unlike traditional data warehouses, Databricks SQL operates directly on data stored in the lakehouse, commonly using Delta Lake tables.

## Architecture of Databricks SQL
```
             DATA SOURCES
                  |
                  v
          DATA INGESTION
                  |
                  v
          DELTA LAKE STORAGE
                  |
        +---------+---------+
        |                   |
        v                   v
     BRONZE              SILVER
        |                   |
        +---------+---------+
                  |
                  v
                GOLD
                  |
                  v
          UNITY CATALOG
                  |
                  v
           SQL WAREHOUSE
                  |
           +------+------+
           |             |
           v             v
        SQL Editor    Dashboards
           |             |
           +------+------+
                  |
                  v
            BUSINESS USERS
```

## Important Components
### A. Delta Lake
- Delta Lake is the storage layer.
- It provides:
  - ACID transactions
  - Schema enforcement
  - Schema evolution
  - Time travel
  - Change Data Feed
  - Reliable table management
- Example:
```
SELECT *
FROM ecommercecatalog.ecommerceschema.orders;
```
- This query reads data from a Delta Table.

### B. Unity Catalog
- Unity Catalog provides centralized governance.
- It manages:
    - Catalogs.
    - Schemas.
    - Tables.
    - Views.
    - Permissions.
    - Data lineage.
    - Auditing.
- Example:
```
GRANT SELECT
ON TABLE ecommercecatalog.ecommerceschema.orders
TO `data_analysts`;
```

### C. SQL Warehouse
- A SQL Warehouse is the compute resource that executes SQL queries in Databricks SQL.
- For example:
```
SELECT
    customer_id,
    SUM(order_amount) AS total_revenue
FROM ecommercecatalog.ecommerceschema.orders
GROUP BY customer_id;
```
- The SQL Warehouse provides the compute required to execute this query.
- Remember:
  - Delta Lake = Storage
  - SQL Warehouse = Compute
  - Unity Catalog = Governance
  - Databricks SQL = Data warehousing and SQL analytics capabilities.

## Types of SQL Warehouses
- Databricks provides different SQL Warehouse types.
  1. Serverless : Databricks manages the underlying compute infrastructure.
  2. Pro : Provides additional capabilities compared with Classic warehouses.
  3. Classic : Uses customer-managed cloud infrastructure for compute.
- Databricks recommends Serverless when available.

## What can we build using DBSQL?
1. SQL Editor
2. Tables
3. Views
4. Materialized Views
5. Streaming Tables
6. AI/BI Dashboards
7. Alerts
8. SQL Jobs
9. Query History
10. Query Profile

# Real-world Data Engineering scenario
```
       ADLS Gen2
           |
           v
    Bronze Delta Tables
           |
           v
   All-Purpose Compute
       (PySpark ETL)
           |
           v
    Silver Delta Tables
           |
           v
   All-Purpose Compute
       (PySpark ETL)
           |
           v
     Gold Delta Tables
           |
           v
      SQL Warehouse
           |
      +----+----+
      |         |
   SQL Reports  AI/BI
                Dashboard
```
