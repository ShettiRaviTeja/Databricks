# DBFS
- It stands for Databricks File System
- It is a filesystem interface that historically provided a way to access data and files from Databricks.
- It allowed users to interact with storage through familiar filesystem paths.
- For example:
```
dbfs:/FileStore/customers.csv
```
- You could read files using:
```
df = spark.read.csv("dbfs:/FileStore/customers.csv")
```

## Important Clarification
- DBFS is not a separate physical storage system.
- Historically, DBFS provided an abstraction over cloud object storage.
- On Azure, the underlying data could be stored in Azure Blob Storage or ADLS.
- Also, DBFS root and DBFS mounts are deprecated in current Databricks guidance. For new projects, Databricks recommends Unity Catalog volumes and external locations rather than relying on DBFS root or mounts.

## DBFS Operations using %fs
- We can perform filesystem operations using %fs.
1. List files: Lists the contents of the DBFS root.
```
%fs ls dbfs:/
```
2. Create a directory:
```
%fs mkdirs dbfs:/FileStore/customers
```
3. Copy a file:
```
%fs cp dbfs:/FileStore/source.csv dbfs:/FileStore/backup.csv
```
4. Remove a file:
```
%fs rm dbfs:/FileStore/backup.csv
```
5. Remove a directory recursively
```
%fs rm -r dbfs:/FileStore/customers
```
- Be careful with recursive deletion because it removes the directory and its contents.

## DBFS Operations using dbutils.fs
- We can also perform the same operations using Python.
1. List files:
```
dbutils.fs.ls("dbfs:/FileStore/")
```
2. Create directory:
```
dbutils.fs.mkdirs("dbfs:/FileStore/customers")
```
3. Copy file:
```
dbutils.fs.cp(
    "dbfs:/FileStore/source.csv",
    "dbfs:/FileStore/backup.csv"
)
```
4. Delete file:
```
dbutils.fs.rm("dbfs:/FileStore/backup.csv")
```

## What are DBFS Mounts?
- Historically, DBFS mounts allowed users to connect external cloud storage to a DBFS path.
- For example, suppose we have an Azure Data Lake Storage Gen2 account.
- We could mount it to:
```
/mnt/retail_data
```
- Then access files through:
```
dbfs:/mnt/retail_data/customers/
```
- This allowed users to work with cloud storage through familiar filesystem paths.
- However, DBFS mounts are deprecated. For new implementations, use Unity Catalog external locations and volumes.
