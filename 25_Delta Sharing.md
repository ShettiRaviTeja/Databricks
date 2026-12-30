# Delta Sharing
- Delta Sharing is a secure way to share data between different organizations, companies, or Databricks workspaces without requiring the recipient to copy the entire dataset into their own storage.
- In simple words: Delta Sharing allows one organization to provide controlled, read-only access to its data to another organization, without requiring the recipient to maintain a separate copy of the data.
- Databricks has evolved Delta Sharing into a broader platform called OpenSharing, which also supports sharing additional assets such as notebooks, models, and other data and AI assets. The term Delta Sharing is still commonly used when discussing the original data-sharing capability.

## Why do we need Delta Sharing?
- Imagine two companies:
    - Company A: An e-commerce company.
    - Company B: A marketing analytics company.
- Company A maintains customer and sales data in Azure Databricks.
- Company B wants to analyze the sales data to understand:
    - Which products sell the most.
    - Which regions generate the highest revenue.
    - Which customer segments purchase frequently.
- Traditionally, Company A might:
    1. Export its sales table into CSV or Parquet.
    2. Upload the files to cloud storage.
    3. Give Company B access to those files.
    4. Company B downloads the data.
    5. Company B loads it into its own environment.
- Problems with this approach
    - Data must be copied.
    - Storage costs can increase.
    - Data may become outdated.
    - Managing file access becomes difficult.
    - Sharing updated data requires additional processes.

## How Delta Sharing solves this
- Company A shares its sales table through Delta Sharing.
- Company B can access and query the shared data without creating and maintaining its own full copy.
- When Company A updates the underlying data, Company B can access the updated data according to the sharing and caching behavior.

## Important components of Delta Sharing
- There are three fundamental components:
1. Provider
2. Share
3. Recipient

### 1. Provider
- A Provider is the organization or individual that shares the data.
- Example: Company A owns the following table:
```
retail_catalog
    |
    └── sales_schema
            |
            └── sales
```
- Company A is the data provider because it owns and shares the sales data.

### 2. Share
- A Share is a logical collection of data assets that the provider wants to share.
- For example, Company A creates a share named: retail_sales_share
- It adds the following tables:
```
retail_sales_share
       |
       |---- sales
       |
       |---- products
       |
       |---- customers
```
- Think of a share as a container that groups the data you want to share.
- Important: A share does not mean that Databricks creates another physical copy of every table.

### 3. Recipient
- A Recipient is the organization or user who receives access to the shared data.
- For example:
```
Company A → Provider
retail_sales_share → Share
Company B → Recipient
```
- Company A grants Company B permission to access retail_sales_share.
- The recipient gets read-only access to the shared data.

## How does Delta Sharing work? (End-to-End workflow)
- Company A has a Delta table:
```
SELECT *
FROM retail_catalog.sales_schema.sales;
```
- Company A wants to share this table with Company B.
### Step 1: Provider creates a share.
- Company A creates a share:
```
CREATE SHARE retail_sales_share;
```
- This creates a logical share in Unity Catalog.
### Step 2: Add tables to the share
```
ALTER SHARE retail_sales_share
ADD TABLE retail_catalog.sales_schema.sales;
```
- Now the sales table is part of the share.
- You can add additional tables:
```
ALTER SHARE retail_sales_share
ADD TABLE retail_catalog.sales_schema.products;
```
### Step 3: Create a recipient
- Company A creates a recipient representing Company B.
```
CREATE RECIPIENT company_b
USING ID 'azure:eastus:12345678-abcd-1234-abcd-123456789012';
```
- The exact recipient configuration depends on the sharing protocol.
- For example, Databricks-to-Databricks sharing uses the recipient's Unity Catalog metastore sharing identifier.
### Step 4: Grant access to the recipient
```
GRANT SELECT ON SHARE retail_sales_share
TO RECIPIENT company_b;
```
- Now Company B has permission to read the shared data.
### Step 5: Recipient accesses the shared data
- Company B accepts the sharing relationship and creates a catalog from the share.
- For example:
```
CREATE CATALOG shared_retail
USING SHARE provider_name.retail_sales_share;
```
- Now Company B can query:
```
SELECT *
FROM shared_retail.sales_schema.sales;
```
- Important: The recipient accesses the shared data through its own Databricks environment. It does not automatically become the owner of the provider's original table.
-  Company B reads the actual Parquet data files directly from Company A's cloud storage, using temporary, authorized access provided through the Delta Sharing protocol.
- The important thing to understand is that Company B does not get permanent access to Company A's storage account. Delta Sharing handles authentication, authorization, and data access.

## Types of Delta Sharing
### A. Databricks-to-Databricks sharing
- In this approach:
  - Company A uses Databricks
  - Company B also uses Databricks
  - Both have Unity Catalog-enabled workspaces
  - They can belong to different Databricks accounts or metastores
### B. Databricks-to-Open sharing
- In this approach, the recipient does not need to use Databricks.
- For example:
```
Company A
Azure Databricks
        |
        | Delta Sharing
        |
        v
Company B
Power BI / Apache Spark / Pandas
```
- Company B can access the shared data using supported tools such as:
  - Apache Spark
  - Pandas
  - Power BI
  - Other supported Delta Sharing clients
- Authentication can use a bearer token or OpenID Connect (OIDC) federation.
- The provider must securely deliver the recipient's access credentials when using bearer-token authentication.


# Databricks-to-Databricks sharing
- Authentication type: DATABRICKS
- The process is:
    1. Company B retrieves its Unity Catalog metastore sharing identifier.
    2. Company B sends that identifier to Company A.
    3. Company A creates a recipient using that identifier.
    4. Company A grants the recipient access to a share.
    5. Databricks establishes the secure connection between the two metastores.

# Databricks-to-Open sharing
- Authentication type: TOKEN (bearer-token flow)
- The process is:
    1. Company A creates a recipient.
    2. Databricks generates an activation link and credential file containing a bearer token.
    3. Company A securely sends the activation link to Company B.
    4. Company B opens the activation link.
    5. Company B downloads the credential file.
    6. Company B uses that credential file to authenticate and access the shared data.
