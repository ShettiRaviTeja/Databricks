# Unity Catalog
- Unity Catalog (UC) is a centralized data governance and access-control solution in Databricks.
- It helps us manage:
  - Data organization
  - User and group permissions
  - Data access control
  - Metadata management
  - Data lineage
  - Data auditing
  - Access to cloud storage such as Azure Data Lake Storage Gen2 (ADLS).

# Topic 1: Unity Catalog Architecture
- It has two important aspects:
1. Data Organization
```
Metastore
    |
    └── Catalog
           |
           └── Schema
                  |
                  ├── Tables
                  ├── Views
                  ├── Volumes
                  └── Functions
```
2. Cloud storage connectivity
```
Azure Databricks
       |
       v
Azure Access Connector
       |
       v
Managed Identity
       |
       v
Storage Credential
       |
       v
External Location
       |
       v
ADLS Gen2
```

## Metastore
- A Metastore is the top-level container in Unity Catalog.
- It maintains metadata about:
  - Catalogs
  - Schemas
  - Tables
  - Views
  - Volumes
  - Permissions
  - Storage credentials
  - External locations
### Real-world example
- Suppose a retail company has one Unity Catalog metastore.
- Inside that metastore, we create multiple catalogs.
```
Unity Catalog Metastore
          |
          |----------------|
          |                |
       Sales             Finance
       Catalog           Catalog
```
- The metastore manages the metadata and governance of both catalogs.
- Important points:
    1. A metastore is associated with a particular cloud region.
    2. Multiple Databricks workspaces in the same region can share one metastore.
    3. Each workspace is assigned to exactly one metastore.
    4. Permissions can be managed centrally across workspaces sharing the metastore.
```
Unity Catalog Metastore
          |
          |-----------------------|
          |                       |
    Workspace 1              Workspace 2
          |                       |
          |                       |
       Catalogs                Catalogs
```

## Catalog
- A Catalog is the first organizational layer inside a metastore.
- It contains schemas.
- We generally create catalogs based on:
  - Business departments
  - Environments (Development, Testing, Production)
  - Business domains
- Suppose we have a retail data engineering project.
- We create a catalog:
```
CREATE CATALOG retail_catalog;
```
- Now our catalog is available inside Unity Catalog.
- We can check available catalogs:
```
SHOW CATALOGS;
```

## Schema
- A Schema is the second organizational layer inside a catalog.
- A Schema contains:
  - Tables
  - Views
  - Volumes
  - Functions
- For example:
```
Metastore
    |
    └── retail_catalog
             |
             |--- bronze
             |
             |--- silver
             |
             |--- gold
```
- Here:
  - Bronze schema contains raw data.
  - Silver schema contains cleaned data.
  - Gold schema contains business-ready data.
- We can create schemas:
```
CREATE SCHEMA retail_catalog.bronze;
CREATE SCHEMA retail_catalog.silver;
CREATE SCHEMA retail_catalog.gold;
```
- This structure is particularly useful when implementing Medallion Architecture.

## Tables, Views and Volumes
- These are objects inside a schema.
- For example:
```
Metastore
    |
    └── retail_catalog
             |
             └── bronze
                    |
                    |--- customers
                    |--- orders
                    |--- products
                    |--- customer_files (Volume)
                    |--- customer_view (View)
```

## How does Unity Catalog connect to Azure Data Lake Storage?
- Suppose we have data stored in ADLS Gen2.
```
Azure Data Lake Storage Gen2

Storage Account: databricadls
       |
       └── Container: mydata
                |
                ├── customers.csv
                ├── orders.csv
                └── products.csv
```
- We want Databricks to access these files securely.
### How does that happen?
- We use the following components.
#### Step 1: Azure Access Connector.
- We create an Azure Databricks Access Connector.
- It provides a managed identity that Databricks can use to authenticate with Azure storage.
#### Step 2: Managed Identity
- The Access Connector has a system-assigned managed identity.
- We grant this identity the required Azure RBAC permission.
- For example: Storage Blob Data Contributor
- This allows the identity to read and write data in the assigned storage scope.
#### Step 3: Storage Credential
- We create a storage credential in Unity Catalog.
- It represents the authentication mechanism used to access Azure Storage.
- In our case, we use the Access Connector's managed identity.
#### Step 4: External Location
- We create an external location.
- It combines:
  - Storage Credential
  - ADLS Gen2 storage path

# Topic 2: Catalog, Schema, Tables, Views and Volumes
## Catalog:
- A catalog is the first organizational layer inside a Unity Catalog metastore.
- Think of a catalog as a container that groups related databases (schemas).
- Why do we create multiple catalogs?
  - Suppose we have three environments:
    - Development
    - Testing
    - Production
- We can create three catalogs:
```
Metastore
    |
    |--- dev_catalog
    |
    |--- test_catalog
    |
    |--- prod_catalog
```
- This helps us separate environments and manage their permissions independently.
- For example, developers might have write access to dev_catalog but only read access to prod_catalog.
## Schema
- A schema is a logical container inside a catalog.
- It organizes tables, views, volumes and functions.
## Tables
- A table stores structured data in rows and columns.
- In Unity Catalog, we commonly work with two types of tables:
1. Managed Tables
2. External Tables
### 1. Managed Tables
- In a managed table, Databricks manages both:
  - Table metadata
  - Data storage lifecycle
### 2. External Table
- In an external table, Databricks manages the metadata, but the data is stored at a location that you manage.
- Here, the table metadata is registered in Unity Catalog, while the actual data remains at the specified storage location.
- When we drop the external table, the table registration and metadata are removed, but the underlying data files remain in storage.
## Views
- A view is a virtual table created using a SQL query.
- It generally doesn't store the actual query result.
- Instead, whenever we query the view, Databricks executes its underlying SQL query.
## Volumes
- A Volume is a Unity Catalog object used to govern access to non-tabular files.
- Examples:
  - CSV files
  - JSON files
  - XML files
  - PDF files
  - Images
  - Text files
- These are files, not database tables.
- We can use Unity Catalog Volumes to organize and govern access to them.
- Types of Volumes:
1. Managed Volume: Databricks manages the storage location and lifecycle of the volume.
2. External Volume: An external volume points to an existing storage location in cloud storage.


# Data Masking
- It is used to mask the sensitive data.
- We will use one built-in function here to mask the data for particular groups.
- That is: is_account_group_member("admins").
```
CREATE FUNCTION catalog.schema.function_name(salary STRING)
  RETURN CASE WHEN is_account_group_member("admins") THEN salary ELSE "***-**-***" END;
```
- Now the function will be created.
- We should apply that function on the table.
```
ALTER TABLE TAB_NAME ALTER COLUMN salary SET MASK fun_name;
```
