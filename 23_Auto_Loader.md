# Auto Loader
- Auto Loader is a Databricks feature used to incrementally and efficiently ingest new files from cloud storage into Delta tables.
- How does Auto Loader work?
    1. Monitors a specified cloud storage location.
    2. Identifies newly arriving files.
    3. Tracks which files have already been processed.
    4. Reads newly discovered files.
    5. Processes the data in micro-batches.
    6. Writes the processed data into the destination.
- Important: Auto Loader maintains file-processing information using checkpointing. Therefore, it can identify previously processed files and avoid processing them again during normal operation.

## Batch and Streaming
### A. Streaming Ingestion
- In streaming ingestion, Auto Loader continuously checks for newly arriving files and processes them.
- Example:
```
df = (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "csv")
    .option("header", "true")
    .load("/Volumes/workspace/default/retail_data/")
)
```
- Here:
    - spark.readStream creates a streaming DataFrame.
    - format("cloudFiles") specifies Auto Loader.
    - cloudFiles.format specifies the actual file format.
    - load() specifies the source directory.
- To start ingestion:
```
query = (
    df.writeStream
    .format("delta")
    .option("checkpointLocation", "/Volumes/workspace/default/checkpoints/customers/")
    .outputMode("append")
    .toTable("workspace.default.customers")
)
```
- Now Auto Loader starts processing incoming files.
### b. Batch-style Ingestion
- Suppose you don't want continuous processing.
- Instead, you want to schedule a Databricks job every day at 10 PM.
- You can use Auto Loader with Trigger.AvailableNow.
```
query = (
    df.writeStream
    .format("delta")
    .option("checkpointLocation", "/Volumes/workspace/default/checkpoints/customers/")
    .trigger(availableNow=True)
    .toTable("workspace.default.customers")
)
```
- What happens?
  1. The job starts.
  2. Auto Loader identifies files that arrived before the query started.
  3. It processes those files in one or more micro-batches.
  4. Once all available files are processed, the query terminates.
  5. The next scheduled execution processes newly arrived files.

- Important distinction: AvailableNow still uses Spark Structured Streaming internally. It simply allows you to execute streaming ingestion as a scheduled, finite job.


## What is cloudFiles?
- cloudFiles is the name of the Auto Loader streaming source.
- For example:
```
spark.readStream.format("cloudFiles")
```
- First:
```
.format("cloudFiles")
```
- Tells Spark: Use Databricks Auto Loader to discover and ingest files.
- Second:
```
.option("cloudFiles.format", "csv")
```
- Tells Auto Loader: The actual files arriving in the source directory are CSV files.
- cloudFiles is the Auto Loader source, whereas cloudFiles.format specifies the actual format of incoming files.


# Auto Loader - File Detection Modes
- Auto Loader needs a mechanism to identify newly arriving files in cloud storage.
- It uses two file detection modes:
  1. Directory Listing
  2. File Notification
## 1. Directory Listing Mode
- Directory Listing is a file detection mechanism in which Auto Loader periodically lists the files available in the source directory to identify newly arrived files.
- In simple words: Auto Loader checks the storage directory to find out whether any new files have arrived.
### How does Directory Listing work internally?
- Directory Listing uses cloud storage APIs.
- For example, in Azure:
  - Auto Loader sends LIST requests to ADLS Gen2.
  - ADLS Gen2 returns information about files in the directory.
  - Auto Loader compares discovered files with its previously processed file information.
  - Newly discovered files are selected for ingestion.
- Directory listing does not necessarily mean that Auto Loader downloads and reads every file again.
- It lists file metadata to discover files.
- Example:
```
df = (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "csv")
    .option("header", "true")
    .load("/Volumes/workspace/default/retail_data/")
)
```
- Here, we haven't specified any file detection mode.
- Why? Because Directory Listing is the default file detection mode.
- Therefore, Auto Loader uses Directory Listing automatically.

## File Notification Mode
- File Notification is a file detection mechanism in which cloud storage generates notifications when new files arrive.
- Instead of repeatedly checking the entire directory, Auto Loader receives information about file events through notification and queue services.
- In simple words: Instead of asking the storage account whether a new file arrived, Auto Loader gets notified when a file arrives.
### Step 1: Configure notification services
- You configure the notification infrastructure to monitor the source storage location.
### Step 2: New file arrives
- New file arrives.
### Step 3: Cloud storage generates an event.
- Azure Storage generates a file event indicating that a file has been created.
### Step 4: Notification service receives the event
- The event notification is delivered to the configured notification infrastructure.
### Step 5: Queue service stores the notification
- The queue service stores the event information until it is consumed.
### Step 6: Auto Loader discovers the file
- Auto Loader reads the notification information and identifies the newly arrived file.
### Step 7: Spark processes the file
- Spark reads the actual file contents and processes the data.
### Step 8: Data gets written
- The processed data is written into the Bronze Delta table.

## Component and its responsibility
- Notification Service : Generates or delivers file event notifications
- Queue service : Stores notifications until they are consumed
- Auto Loader : Uses notification information to discover files
- Spark : Reads and processes file contents

- The notification contains information about the file. It does not contain the complete customer dataset.
- Auto Loader still reads the actual file from cloud storage.

# File Notification in Azure Databricks
## What is Azure Event Grid?
- It is an event-routing service.
- Its responsibility is to identify events from Azure resources and deliver those events to configured destinations.
- For example: When a new file is created in ADLS Gen2, an event can be generated and delivered to the configured destination.
## What is Azure Storage Queue?
- It is a message queue service.
- It stores messages until a consumer retrieves them.
- Auto Loader consumes these notifications to discover new files.

## Classic File Notifications vs Managed File Events
- Earlier, Auto Loader commonly used classic file notifications, where notification resources and queues were configured separately for individual streams.
- Now Databricks provides Managed File Events through Unity Catalog external locations.
- This is the recommended approach for most workloads.
### Classic File Notifications
- In the classic approach:
  - Notification infrastructure is configured for the stream.
  - Each stream can require its own notification resources.
  - You manage additional cloud permissions and resources.
### Managed File Events
- In the modern approach:
  - You enable file events on a Unity Catalog external location.
  - Databricks manages the notification infrastructure.
  - Multiple Auto Loader streams can use the same managed file events infrastructure.
  - You don't need to manage a separate queue for every stream.

## How to enable Managed File Events?
- The general process is:
  - Create a Storage Credential in Unity Catalog.
  - Create an External Location pointing to your ADLS Gen2 directory.
  - Enable file events on that external location.
  - Configure Auto Loader to use Managed File Events.
- Example:
```
df = (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "csv")
    .option("cloudFiles.useManagedFileEvents", "true")
    .option("header", "true")
    .load("abfss://mydata@databricadls.dfs.core.windows.net/customers/")
)
```
- This tells Auto Loader to use managed file events for file discovery.
- Prerequisite: Managed File Events requires Unity Catalog and Databricks Runtime 14.3 LTS or above. The source path must be covered by an external location with file events enabled.

# Checkpointing:
- If the cluster terminates unexpectedly, the checkpoint information remains in storage because it is stored outside the cluster's local memory.
- It contains:
  - commits : Records successfully committed micro-batches
  - offsets : Maintains source progress and batch offsets
  - sources : Maintains source-related metadata.
  - state : Stores state information for stateful streaming operations.
  - metadata : Stores streaming query metadata.

# RocksDB in Auto Loader
- RocksDB is an embedded key-value database used by Auto Loader to maintain file metadata and track file-processing information.
- A key-value database stores information in the form of keys and corresponding values.
- For example,
  - file1.csv : Processed
  - file2.csv : Processed
  - file3.csv : Discovered
  - file4.csv : Discovered
- If Auto Loader tries to maintain all this metadata in Spark driver memory, it can create memory pressure when the number of files becomes very large.
- Therefore, Databricks uses RocksDB to maintain file metadata efficiently.
- Databricks documents that Auto Loader uses RocksDB in the checkpoint location to track discovered files and recover after failures.
- Also, Databricks Runtime 15.4 LTS and above includes an optimization that avoids waiting for the entire RocksDB state to download before the stream starts, improving startup time for large, long-running streams.


# Schema Location in Databricks Auto Loader
- Schema Location is a storage location where Auto Loader maintains the inferred schema and schema evolution information of incoming files.
- Auto Loader identifies the structure of incoming files and stores the schema information in a separate location so that it can reuse and evolve the schema when new files arrive.


# Schema Evolution in Databricks Auto Loader
- Schema Evolution is the process of automatically handling changes in the structure of incoming data over time.
- It allows Auto Loader to identify the new column and handle it according to the configured schema evolution strategy.
## How to enable Schema Evolution?
- Auto Loader provides a configuration called:
```
.option("cloudFiles.schemaEvolutionMode", "addNewColumns")
```
### What is mergeSchema?
- mergeSchema is a Delta Lake option that allows the target Delta table schema to evolve when new columns are introduced.
- Remember: Auto Loader schema evolution and Delta Lake schema evolution are related, but they are not the same thing.
- For Auto Loader with a Delta sink, Databricks can automatically propagate supported schema changes to the target table when the stream restarts and the schema update is handled correctly.

## What is schemaEvolutionMode?
- cloudFiles.schemaEvolutionMode determines how Auto Loader responds when new columns appear in incoming files.
- There are four important modes:
  1. addNewColumns (default)
  2. failOnNewColumns
  3. rescue
  4. none
### 1. addNewColumns
- When Auto Loader detects new columns, it adds those columns to the inferred schema and stops the current streaming query with an exception.
- What happens?
    1. Auto Loader detects the new column email.
    2. It updates the schema information in the schema location.
    3. The current streaming query fails.
    4. You restart the streaming query.
    5. Auto Loader processes the data using the updated schema.
- Important: The stream failure is intentional. It allows the schema update to be applied before processing continues.
- Interview point: In addNewColumns, new columns are added to the schema, but the current streaming query fails and needs to restart.
### 2. failOnNewColumns
- Meaning: If Auto Loader encounters a new column, it fails the stream without automatically evolving the schema.
- What happens?
    1. Auto Loader detects email.
    2. It identifies a schema mismatch.
    3. The streaming query fails.
    4. Auto Loader does not automatically add email to the schema.
### 3. rescue
- This mode is particularly useful when you don't want the streaming pipeline to fail because of unexpected columns.
- Meaning: Auto Loader does not evolve the original schema. Instead, unexpected columns and certain incompatible values are captured in a special column called _rescued_data.
- You want:
  1. Continue ingesting the data.
  2. Capture unexpected columns.
  3. Investigate the changes.
  4. Incorporate the new columns into your schema later.
### 4. none
- Auto Loader ignores new columns that are not part of the defined schema.


# Schema Hints
- Schema hints allow us to specify the expected data types for selected columns when Auto Loader infers the schema.
- In simple terms, we are telling Auto Loader: "For these columns, use the data types that I specify instead of relying entirely on automatic schema inference."
- Syntax:
```
.option(
    "cloudFiles.schemaHints",
    "customer_id STRING, age INT, salary DECIMAL(10,2)"
)
```


# cloudFiles.maxFilesPerTrigger
- cloudFiles.maxFilesPerTrigger controls the maximum number of files Auto Loader processes in a single micro-batch.
- In simple terms, suppose 1,000 files are available in your source directory. Instead of processing all 1,000 files in one micro-batch, you can configure Auto Loader to process a limited number of files per micro-batch.
- Syntax:
```
.option("cloudFiles.maxFilesPerTrigger", 100)
```
- It works with both continuous streaming and finite processing using AvailableNow.

# cloudFiles.maxBytesPerTrigger
- cloudFiles.maxBytesPerTrigger controls the maximum amount of data Auto Loader attempts to process in a single micro-batch.
- Syntax:
```
.option("cloudFiles.maxBytesPerTrigger", "1g")
```
- This means Auto Loader attempts to process approximately 1 GB of data per micro-batch.
- It is a soft limit.



# cloudFiles.backfillInterval
## What is Backfill?
- Backfill means periodically checking for files that may have been missed during normal file discovery and processing them.
- Auto Loader discovers incoming files using:
  - Directory Listing
  - File Notification
- In file notification mode, notifications help Auto Loader discover new files. However, notifications can sometimes be delayed or missed.
- Backfill provides an additional mechanism to discover files that might otherwise remain unprocessed.
## What is cloudFiles.backfillInterval?
- It specifies how frequently Auto Loader should perform a backfill operation.
- Syntax:
```
.option("cloudFiles.backfillInterval", "1 day")
```
## When should we use it?
- Backfill is particularly useful when:
    - Using file notification mode.
    - File notifications may occasionally be missed.
    - You want additional protection against incomplete file discovery.
    - Your ingestion pipeline requires reliable discovery of incoming files.
