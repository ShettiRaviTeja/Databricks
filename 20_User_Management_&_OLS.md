# User Management
- Imagine a company has a Databricks workspace used by 20 employees.
- Different employees have different responsibilities.
  - Data Engineer : Create and modify tables
  - Data Analyst : Read tables and create reports
  - Data Scientist : Access datasets and train models
  - Administrator : Manage workspace and permissions
- We cannot give everyone the same permissions.
- For example:
  - Data Engineers need read and write access.
  - Data Analysts may need only read access.
  - Administrators need administrative privileges.
- Databricks provides identity management to manage these requirements.
- There are three important identity types:
  1. Users
  2. Groups
  3. Service Principals

## Users
- A user represents an individual person who accesses Databricks.
```
Users
  |
  |--- ravi@company.com
  |
  |--- kiran@company.com
  |
  |--- arjun@company.com
```
- Each user has an identity associated with their account.
- Users can:
  - Log in to Databricks
  - Create notebooks
  - Execute SQL queries
  - Run PySpark jobs
  - Access tables and volumes, subject to permissions

- Example: Suppose Ravi is a Data Engineer
- He needs permission to:
  - Read bronze tables.
  - Write silver tables.
  - Read and write Gold tables.
- We can grant these permissions to Ravi.
```
GRANT USE CATALOG
ON CATALOG retail_catalog
TO `ravi@company.com`;

GRANT USE SCHEMA
ON SCHEMA retail_catalog.bronze
TO `ravi@company.com`;

GRANT SELECT
ON SCHEMA retail_catalog.bronze
TO `ravi@company.com`;
```
- Important: USE CATALOG and USE SCHEMA allow a user to navigate to the objects. They don't independently grant permission to read table data. That requires SELECT.

## Groups
- A group is a collection of users.
- Instead of assigning permissions individually to every user, we can create groups and assign permissions to those groups.
- Suppose a company has:
  - 5 Data Engineers
  - 10 Data Analysts
  - 3 Data Scientists
```
Groups
  |
  |--- data_engineers
  |       |
  |       |--- Ravi
  |       |--- Kiran
  |       |--- Arjun
  |
  |--- data_analysts
  |       |
  |       |--- User 1
  |       |--- User 2
  |
  |--- data_scientists
          |
          |--- User 3
          |--- User 4
```
- Now suppose every Data Engineer needs access to the Bronze schema.
- Instead of granting permission to each person, we grant it to the group.
```
GRANT USE CATALOG
ON CATALOG retail_catalog
TO `data_engineers`;

GRANT USE SCHEMA
ON SCHEMA retail_catalog.bronze
TO `data_engineers`;

GRANT SELECT
ON SCHEMA retail_catalog.bronze
TO `data_engineers`;
```
- Interview point: In real-world organizations, we generally prefer assigning permissions to groups rather than individual users.

## Service Principals
- A Service Principal is a non-human identity used by applications, scripts and automated processes to authenticate with Databricks and other services.
- Important: A Service Principal doesn't automatically have permission to access all Databricks resources. We must explicitly grant the required permissions.


# Object Level Security in Unity Catalog
- Object-Level Security (OLS) in Unity Catalog means controlling who can access, read, modify or create Databricks objects.
- For example, imagine we have a retail data platform:
```
Metastore
   |
   └── retail_catalog
          |
          ├── bronze
          │     └── customers
          │
          ├── silver
          │     └── cleaned_customers
          │
          └── gold
                └── customer_summary
```
- Now imagine we have three teams:
    - Data Engineers: Need to read and modify Bronze and Silver tables.
    - Data Analysts: Need to read Gold tables.
    - Data Scientists: Need to read selected Silver and Gold tables.
- Should every user have access to every table? No.
- We should provide permissions based on their responsibilities. This is called Object-Level Security.

## Understanding GRANT
- GRANT is used to provide permissions to a user, group or service principal.
- Syntax:
```
GRANT privilege_type
ON object_type object_name
TO principal;
```
- For example, suppose we want to give the Data Analysts group permission to read a Gold table.
```
GRANT SELECT
ON TABLE retail_catalog.gold.customer_summary
TO 'data_analysts';
```

## Understanding REVOKE
- REVOKE is used to remove a previously granted permission.
- Syntax:
```
REVOKE privilege_type
ON object_type object_name
FROM principal;
```
- Example:
```
REVOKE SELECT
ON TABLE retail_catalog.gold.customer_summary
FROM 'data_analysts';
```
- Now the group no longer has that direct SELECT grant.

## Important Unity Catalog Permissions
- USE CATALOG : Allows access to a catalog's namespace.
- USE SCHEMA : Allows access to a schema's namespace.
- SELECT : Allows reading table or view data.
- MODIFY : Allows modifying table data.
- CREATE TABLE : Allows creating tables inside a schema.
- READ VOLUME : Allows reading files from a volume.
- WRITE VOLUME : Allows writing, adding or modifying files in a volume.

## Ownership
- Every Unity Catalog securable object has an owner.
- The owner has the ability to manage permissions on that object and can perform other owner-level operations.
```
ALTER TABLE retail_catalog.gold.customer_summary
OWNER TO `data_engineers`;
```
- This changes the table owner to the data_engineers group.
- Ownership is different from an ordinary permission such as SELECT or MODIFY.
- Remember: Ownership does not automatically mean ownership of the underlying Azure storage account or all objects inside the catalog.
