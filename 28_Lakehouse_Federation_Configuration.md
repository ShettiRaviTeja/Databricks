# Complete Implementation Flow
## Step 1: Create an external PostgreSQL database
- We used Neon as our external database.
    1. Open Neon Console.
    2. Log in.
    3. Create a project named databricks_federation.
    4. Create/select database retail_db.
    5. Open SQL Editor.
- Create a table:
```
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    city VARCHAR(50),
    country VARCHAR(50)
);
```
- Insert records:
```
INSERT INTO customers
VALUES
(1, 'Ravi', 'Hyderabad', 'India'),
(2, 'Rahul', 'Bangalore', 'India'),
(3, 'John', 'New York', 'USA'),
(4, 'David', 'London', 'UK'),
(5, 'Priya', 'Chennai', 'India');
```

## Step 2: Collect PostgreSQL connection details
- In Neon:
  1. Click Connect
  2. Select retail_db
  3. Copy the connection details
- You need:
  1. Host
  2. Port
  3. Username
  4. Password
  5. Database
- Remember that the hostname must not contain the protocol, database name, or query parameters.

## Step 3: Create a Databricks Secret Scope
- We created a secret scope to store your password securely.
- Secret scope name: neon_scope
- Secret Key: neon_password
- We used the Databricks CLI.
- Create the scope through the Databricks workspace secret-scope page.
- Install the Databricks CLI:
```
winget install Databricks.DatabricksCLI
```
- Authenticate the CLI:
```
databricks auth login --host YOUR_WORKSPACE_URL
```
- List secret scopes:
```
databricks secrets list-scopes
```
- Store the password:
```
databricks secrets put-secret neon_scope neon_password
```
- The CLI prompts you to enter the password.
- Verify the secret key:
```
databricks secrets list-secrets neon_scope
```
- Important: secret() retrieves the secret when the connection is created. The resolved credential is stored with the connection; changing the workspace secret later does not automatically rotate that connection's credential.

## Step 4: Create a Unity Catalog connection
- Now log in to Databricks.
- Execute:
```
CREATE CONNECTION neon_connection
TYPE POSTGRESQL
OPTIONS (
    host 'YOUR_NEON_HOST',
    port '5432',
    user 'YOUR_NEON_USERNAME',
    password secret('neon_scope', 'neon_password')
);
```
- The connection tells Databricks how to communicate with PostgreSQL.
- Verify:
```
DESCRIBE CONNECTION neon_connection;
```

## Step 5: Create a foreign catalog
```
CREATE FOREIGN CATALOG neon_catalog
USING CONNECTION neon_connection
OPTIONS (
    database 'retail_db'
);
```
- Important: The foreign catalog exposes the external database's accessible schemas and tables through Unity Catalog. It doesn't copy all the source data into Databricks.

## Step 6: Explore the foreign catalog
- Execute these commands in order:
```
SHOW CATALOGS;
SHOW SCHEMAS IN neon_catalog;
SHOW TABLES IN neon_catalog.retail_schema;
DESCRIBE TABLE neon_catalog.retail_schema.customers;
```

## Step 7: Execute federated queries
- Now you can query the external PostgreSQL tables directly.
- Retrieve all records:
```
SELECT *
FROM neon_catalog.retail_schema.customers;
```

## To refresh the foreign schema
```
REFRESH FOREIGN SCHEMA neon_catalog.retail_schema;
```
