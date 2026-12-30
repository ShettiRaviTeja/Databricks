# Lakehouse Federation in Azure Databricks
- Lakehouse Federation allows Databricks to establish connections with external databases and catalogs so that we can access and query their data without necessarily migrating the data into Databricks.

## Important components
- There are three important components in Lakehouse Federation:
1. Connection
2. Foreign Catalog
3. Foreign Tables

### 1. Connection
- A connection establishes communication between Databricks and an external database.
- For example, suppose you want to connect Databricks to PostgreSQL.
- You need information such as:
    - Database hostname.
    - Port number.
    - Username.
    - Password.
    - Database type.
- Example:
```
CREATE CONNECTION postgres_connection
TYPE POSTGRESQL
OPTIONS (
    host 'my-postgres-server.com',
    port '5432',
    user 'postgres_user',
    password secret('my_scope', 'postgres_password')
);
```
- This creates a connection object in Unity Catalog.
- Remember: Connection stores the information needed to communicate securely with the external database.

### 2. Foreign Catalog
- After establishing the connection, we create a foreign catalog.
- A foreign catalog represents an external database inside Unity Catalog.
- Example:
```
CREATE FOREIGN CATALOG postgres_catalog
USING CONNECTION postgres_connection
OPTIONS (
    database 'retail_db'
);
```
- Now Databricks can discover the schemas and tables available in that external database.
- For example:
```
Unity Catalog
     |
     |--- postgres_catalog (Foreign Catalog)
                |
                |--- public (Schema)
                |       |
                |       |--- customers
                |       |--- orders
                |       |--- products
```

### 3. Foreign Tables
- The tables inside the foreign catalog are called foreign tables.
- These tables:
  - Are physically maintained by the external database.
  - Are represented in Unity Catalog.
  - Can be queried through Databricks.
  - Are governed using Unity Catalog permissions.
- They are not automatically copied into Delta tables.

# How does Lakehouse Federation work?
- You have PostgreSQL database:
```
retail_db
    |
    |--- customers
    |--- orders
```
- Databricks:
```
retail_catalog
    |
    |--- gold
           |
           |--- products
```
- You want to join the PostgreSQL customer data with the Databricks product data.
## Step 1: Create a connection
```
CREATE CONNECTION postgres_connection
TYPE POSTGRESQL
OPTIONS (
    host 'my-postgres-server.com',
    port '5432',
    user 'postgres_user',
    password secret('my_scope', 'postgres_password')
);
```
## Step 2: Create a foreign catalog
```
CREATE FOREIGN CATALOG postgres_catalog
USING CONNECTION postgres_connection
OPTIONS (
    database 'retail_db'
);
```
## Step 3: Query the external table
```
SELECT *
FROM postgres_catalog.public.customers;
```
- Databricks accesses the PostgreSQL data through the connection.
## Step 4: Join external and Local data
```
SELECT
    c.customer_id,
    c.customer_name,
    p.product_name
FROM postgres_catalog.public.customers c
JOIN retail_catalog.gold.products p
    ON c.customer_id = p.customer_id;
```

# Types of Lakehouse Federation
- There are two important approaches.
## A. Query Federation
- Query Federation connects Databricks to external relational databases.
- Examples:
    - MySQL
    - PostgreSQL
    - Oracle
    - SQL Server
    - Snowflake
    - Azure Synapse
    - Amazon Redshift
    - Google BigQuery
- How does it work?
- Suppose you execute:
```
SELECT *
FROM postgres_catalog.public.customers
WHERE city = 'Hyderabad';
```
- Databricks can push the supported parts of your SQL query down to PostgreSQL.
- This is called Query Pushdown.
- Instead of transferring the entire table to Databricks, PostgreSQL can perform the filtering and return the required records.
- The exact operations pushed down depend on the data source and supported SQL operations.

## B. Catalog Federation
- Catalog Federation connects Databricks to external catalog systems.
- Examples include:
    - External Hive Metastore.
    - AWS Glue.
    - Snowflake Horizon Catalog.
    - Other supported catalog platforms.
- It allows Databricks to access externally managed catalog metadata and, where supported, query the underlying data directly from object storage.
- Important difference: Query Federation communicates with an external database to execute queries. Catalog Federation integrates an external catalog and accesses its underlying data through the supported storage integration.

# Lakehouse Federation: Bring external data access into Databricks.
# Delta Sharing: Give external recipients access to your shared data.
