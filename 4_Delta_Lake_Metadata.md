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
