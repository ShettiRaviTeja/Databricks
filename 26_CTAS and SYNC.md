# CTAS and SYNC in Azure Databricks
- Both CTAS (Create Table As Select) and SYNC are important Databricks SQL concepts, particularly when working with table migration from the legacy Hive Metastore to Unity Catalog.
- They solve a similar problem in different ways: making tables available in Unity Catalog.

## CTAS - Create Table As Select
- CTAS is used to create a new table using the results of an existing SQL query.
- In simple words: Read data from an existing table, create a new table and populate it with the query results.
- Example: Suppose you have an existing table:
```
hive_metastore
    |
    └── retail
          |
          └── sales
```
- You want to create a new table in Unity Catalog:
```
retail_catalog
    |
    └── gold
          |
          └── sales
```
- You can use CTAS:
```
CREATE TABLE retail_catalog.gold.sales
AS
SELECT *
FROM hive_metastore.retail.sales;
```
- What happens?
    1. Databricks reads the source table.
    2. It executes the SELECT query.
    3. It creates a new table in Unity Catalog.
    4. It writes the query results into the new table's storage location.
- Important: CTAS copies the data into a new table. It does not simply register the existing table's storage location.

## SYNC Command
- SYNC is used to upgrade existing Hive Metastore tables to Unity Catalog tables without copying all the underlying data.
- In simple words: SYNC registers an existing Hive Metastore table in Unity Catalog by referencing its existing storage location.
- Suppose you have:
```
Hive Metastore
       |
       └── retail
             |
             └── sales
                   |
                   └── ADLS storage location
```
- You want to make this table available through Unity Catalog.
- Instead of copying the entire dataset, you can use SYNC.
- SYNC SQL Syntax:
```
SYNC TABLE
retail_catalog.gold.sales
FROM hive_metastore.retail.sales;
```
- What happens?
    1. Databricks identifies the source Hive Metastore table.
    2. It checks whether the table can be upgraded.
    3. It creates a corresponding Unity Catalog table.
    4. The Unity Catalog table references the existing underlying data location.
    5. The data does not need to be copied.
- The resulting Unity Catalog table is an external table.

### SYNC can be executed again
- Suppose you execute:
```
SYNC TABLE
retail_catalog.gold.sales
FROM hive_metastore.retail.sales;
```
- Initially, the source table contains 100,000 records.
- Later, you insert another 10,000 records into the source table.
- You can execute SYNC again to update the Unity Catalog table's metadata to reflect changes in the source table.
- Remember: SYNC does not create a continuously running synchronization process. You must execute it again when you want to synchronize changes.
- You can also use DRY RUN to check whether a table or schema can be upgraded before actually executing SYNC.
