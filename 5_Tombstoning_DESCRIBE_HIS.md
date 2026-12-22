# Tombstoning
- Tombstoning in Delta Lake is the process of marking a data file as deleted or removed from the active table without immediately deleting the physical file from storage.
- In simple words: Delta Lake does not immediately delete the actual Parquet file when you perform a DELETE, UPDATE, or MERGE operation. Instead, it records that the file is no longer part of the current table version.
- This record is called a tombstone.

## Why does Delta Lake use tombstones?
- Imagine you have a Delta table containing three Parquet files:
```
employees/
│
├── part-001.parquet
├── part-002.parquet
├── part-003.parquet
│
└── _delta_log/
```
- Suppose part-002.parquet contains employee records that you want to delete.
- You execute:
```
DELETE FROM employees
WHERE department = 'HR';
```
### What happens internally?
- Step 1: Delta Lake identifies the affected file.
    - It identifies which Parquet file contains the records matching the condition.
- Step 2: Delta Lake creates a new transaction.
    - It does not immediately delete the physical Parquet file.
    - Instead, it adds a remove action to the transaction log.
- For example:
```
{
  "remove": {
    "path": "part-002.parquet",
    "deletionTimestamp": 1797930000000,
    "dataChange": true
  }
}
```
- Step 3: The file becomes a tombstone.
    - Now Delta Lake considers part-002.parquet removed from the current table snapshot.
    - The file can still physically exist in ADLS Gen2 or another storage location.

- Remember: Tombstoning is logical removal, whereas VACUUM performs physical deletion.

### What is the relationship between tombstones and VACCUM?
- Delta Lake retains removed files for a retention period.
- By default, the deleted-file retention period is generally seven days.


# DESCRIBE HISTORY 
- DESCRIBE HISTORY is a Delta Lake SQL command used to view the transaction history of a Delta table.
- It tells us what operations were performed on the table, who performed them, when they were performed, and which table version was created.
- In simple words: DESCRIBE HISTORY provides an audit trail of all the transactions performed on a Delta table.

## Practical Use Cases
1. Auditing
2. Debugging
3. Monitoring
4. Understanding table changes
5. Time Travel
