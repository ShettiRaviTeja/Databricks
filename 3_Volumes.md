# Volumes in Databricks
- A Volume is a Unity Catalog object that provides a governed way to access and manage files in cloud storage.
- It allows you to manage non-tabular files using Unity Catalog permissions.
- For example:
    - CSV files.
    - JSON files.
    - XML files.
    - PDF documents.
    - Images.
    - Configuration files.
    - Machine learning artifacts.
- Important: A Volume is not a Delta table. It is designed for file-level storage and access.

## Why do we need Volumes?
- Before Volumes, developers commonly accessed files through:
  - DBFS paths
  - Direct cloud storage paths
  - Mount points
  - Storage credentials and other configurations
- Volumes provide a centralized, governed way to access files through Unity Catalog.
- For example, you can grant a user permission to access a particular Volume without granting access to every file in the underlying storage account.

## Types of Volumes
- There are two major types:
  1. Managed Volumes
  2. External Volumes
### 1. Managed Volumes
- It is created and managed by Unity Catalog.
- You don't need to specify the physical storage location when creating it.
- Example:
```
CREATE VOLUME Catalog.Schema.Volume
```
- Databricks manages the underlying storage location.
- You access the Volume using:
```
/Volumes/Catalog/Schema/Volume/
```
- You can upload files into this location.

### 2. External Volumes
- An External Volume points to an existing storage location in your cloud storage.
- For example, suppose you already have this ADLS directory:
```
abfss://bronze@stretaildataplatform.dfs.core.windows.net/customer_files/
```
- You can register it as an External Volume
```
CREATE EXTERNAL VOLUME catalog.schema.volume
LOCATION 'abfss://bronze@stretaildataplatform.dfs.core.windows.net/customer_files/';
```
- Now you can access files through:
```
/Volumes/catalog/schema/volume
```
- The actual file remains in your ADLS storage.

## Volume Permissions
- Unity Catalog provides permissions to control access to Volumes.
- For Example:
```
GRANT USE CATALOG
ON CATALOG retail
TO `users`;

GRANT USE SCHEMA
ON SCHEMA retail.bronze
TO `users`;

GRANT READ VOLUME
ON VOLUME retail.bronze.customer_files
TO `users`;
```
- If a user needs to upload or modify files, you can grant:
```
GRANT WRITE VOLUME
ON VOLUME retail.bronze.customer_files
TO `users`;
```
- The user generally needs USE CATALOG, USE SCHEMA, and the appropriate Volume privilege.
