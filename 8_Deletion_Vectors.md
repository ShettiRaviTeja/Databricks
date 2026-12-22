# Deletion Vectors in Delta Lake
- Deletion Vectors are a mechanism in Delta Lake that identifies rows as deleted without immediately rewriting the entire Parquet file containing those rows.
- In simple words: Instead of rewriting a complete Parquet file just to delete a few records, Delta Lake marks the unwanted rows using a deletion vector.
- This reduces unnecessary data rewriting and can improve the performance of data modification operations.

## Why do we need Deletion Vectors?
- Suppose you have a Delta table containing 1 million records stored in one Parquet file.
```
employees/
│
├── part-001.parquet
│
└── _delta_log/
```
- Now you want to delete only 10 records.
- You execute:
```
DELETE FROM employees
WHERE department = 'HR';
```
- Assume only 10 records match the condition.
### Traditional approach without Deletion Vectors
  - Delta Lake generally needs to:
    1. Read the existing Parquet file.
    2. Identify the 10 records to delete.
    3. Copy the remaining 999,990 records into a new Parquet file.
    4. Mark the old Parquet file as removed in the transaction log.
    5. Add the new Parquet file to the transaction log.
- We rewrote almost 1 million records just to delete 10 records!
- This creates unnecessary I/O.

### Approach with Deletion Vectors
- With Deletion Vectors enabled, Delta Lake can avoid rewriting the entire Parquet file for eligible operations.
- Instead:
    1. It identifies the 10 records to delete.
    2. It creates a deletion vector identifying those rows.
    3. It records the deletion vector information in the Delta transaction log.
    4. The original Parquet file remains physically unchanged.
- Conceptually:
```
part-001.parquet
1 million records
        |
        v
Deletion Vector
        |
        v
Marks 10 records as deleted
        |
        v
999,990 visible records
```
- The original Parquet file still contains all 1 million records, but Delta Lake knows which 10 records should not be returned.
- This is the main purpose of Deletion Vectors.
- The records are not physically deleted. To do this, we should use:
```
REORG TABLE employees APPLY (PURGE);
```
- After that, eligible old files can be physically deleted using:
```
VACCUM employees
```

### How to enable Deletion Vectors?
- For a supported Delta table, you can enable Deletion Vectors using:
```
ALTER TABLE employees
SET TBLPROPERTIES (
    'delta.enableDeletionVectors' = true
);
```
