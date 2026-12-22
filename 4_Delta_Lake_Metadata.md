# Delta Lake Metadata
- When you create a Delta table, Delta Lake creates a special directory called: _delta_log
- This directory contains the transaction history and metadata required to manage the Delta table.
- You create a Delta table:
```
df.write \
    .format("delta") \
    .mode("overwrite") \
    .save("/mnt/retail/sales")
```
- Your directory might look like this:
```
sales/
│
├── part-00000.parquet
├── part-00001.parquet
│
└── _delta_log/
    |
    |---- 00000000000000000000.json
    |---- 00000000000000000001.json
    |---- 00000000000000000002.json
    |
    |---- 00000000000000000010.checkpoint.parquet
    |
    |---- _last_checkpoint
    |
    |---- 00000000000000000010.crc
```
- There are four important concepts:
  1. JSON Transaction Logs.
  2. Checkpointing.
  3. CRC Files.
  4. Last Checkpoint Metadata.

## 1. JSON Transaction Logs
- The transaction log is the foundation of Delta Lake.
- Every successful transaction creates a new version of the Delta table.
- For example:
```
Version 0 → Initial table creation
Version 1 → Insert new records
Version 2 → Update existing records
Version 3 → Delete records
Version 4 → Insert more records
```
- Delta Lake records these transactions in JSON files.
- The filenames represent the transaction versions.
```
_delta_log/
    |
    |---- 00000000000000000000.json
    |---- 00000000000000000001.json
    |---- 00000000000000000002.json
    |---- 00000000000000000003.json
    |---- 00000000000000000004.json
```
- Each JSON file represents one committed transaction.
### What does a JSON transaction log contain?
- It contains different types of actions.
- The important actions include:
1. protocol : Defines the minimum reader/writer protocol requirements
2. metaData : Stores table metadata, including schema and configuration
3. add : Records a new data file
4. remove : Records the removal of a data file from the current table snapshot.
5. txn : Records application transaction information.
6. commitInfo : Stores information about the transaction.
- Delta Lake generally uses a copy-on-write approach for this operation.
- It:
    1. Identifies the affected Parquet files.
    2. Creates new Parquet files containing the updated data.
    3. Records removal of the old files.
    4. Records addition of the new files.
    5. Commits the transaction.
- The transaction log records the remove and add actions.
- The old physical files may remain in storage until they are eligible for cleanup.


## Checkpointing (Parquet)
- Now imagine your Delta table has been modified 10,000 times.
- Your transaction log contains:
```
_delta_log/
    |
    |---- version_00000.json
    |---- version_00001.json
    |---- version_00002.json
    |---- ...
    |---- version_10000.json
```
- Suppose you want to read the current table.
- Without checkpoints, Delta Lake might need to process a very large number of transaction log files to reconstruct the latest table state.
- This can increase metadata loading time.
- Checkpointing solves this problem.
### What is Checkpointing?
- Checkpointing is the process of periodically creating a snapshot of the Delta table's current state.
- This snapshot is stored in Parquet format.
- For example:
```
_delta_log/
    |
    |---- 00000000000000000000.json
    |---- 00000000000000000001.json
    |---- 00000000000000000002.json
    |---- ...
    |
    |---- 00000000000000000010.checkpoint.parquet
```
- The checkpoint contains the accumulated state of the table up to version 10.
- Checkpoints are created after every 10 committed transactions.
- The default configuration is:
```
delta.checkpointInterval = 10
```
- You can configure the checkpoint interval using:
```
ALTER TABLE sales
SET TBLPROPERTIES (
    'delta.checkpointInterval' = '10'
);
```
- The actual checkpoint behavior can depend on the Delta Lake implementation, runtime and configuration.
#### Why is Parquet used for checkpoints?
- Because Parquet is a columnar storage format.
- It provides:
  - Efficient storage
  - Compression
  - Efficient metadata reading
  - Better performance when processing large metadata snapshots
- Important distinction:
  - JSON transaction logs record individual committed changes.
  - Parquet checkpoints store the accumulated table state at a particular version.


## CRC Files
- CRC stands for Cyclic Redundancy Check.
- It is a technique used to detect data corruption by calculating a checksum.
- In Databricks Delta Lake, you may encounter files such as:
```
_delta_log/
    |
    |---- 00000000000000000010.json
    |---- 00000000000000000010.crc
```
- The CRC file contains checksum information associated with a transaction log version.
- Its purpose is to help detect corruption or inconsistencies in the corresponding log data.
### How does CRC work?
- Suppose Delta Lake creates a JSON transaction log:
```
00000000000000000010.json
```
- A checksum can be calculated for the corresponding log information.
- Conceptually:
```
JSON Transaction Log
         |
         v
   Calculate CRC
         |
         v
   Checksum Value
         |
         v
      .crc file
```
- When the relevant integrity verification is performed, the checksum can be used to identify whether the data has been altered or corrupted.
- Important: CRC files are implementation-specific auxiliary files. They are not the primary source of truth for Delta table transactions, and their presence and exact format can vary across runtimes and implementations.


## What is _last_checkpoint?
- It is a small JSON metadata file that identifies that latest checkpoint.
- For example:
```
{
  "version": 10,
  "size": 25,
  "parts": 1
}
```
- It tells Delta Lake that a checkpoint exists at version 10.
- Instead of searching through the transaction log directory to identify the latest checkpoint, Delta Lake can use this metadata to locate it.
- The process looks like this:
```
                  Delta Table
                      |
                   _delta_log
                      |
                      v
               _last_checkpoint
                      |
                      v
              Checkpoint Version 10
                      |
                      v
             Read JSON Versions
                  11 to 15
                      |
                      v
              Current Table State
```

# Complete Flow
- Delta Lake:
        1. Locates the transaction log.
        2. Identifies an appropriate checkpoint, if available.
        3. Loads the checkpoint.
        4. Applies subsequent JSON transaction logs.
        5. Reconstructs the latest table snapshot.
        6. Reads the active Parquet data files.
- This is how Delta Lake determines which Parquet files belong to the current table version.
