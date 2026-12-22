# Time Travel
- Time Travel is a Delta Lake feature that allows us to access the previous versions of a table, even after performing operations such as INSERT, UPDATE, DELETE, and MERGE.

## How does versioning work?
- Every time you successfully perform a transaction on a Delta table, Delta Lake creates a new version.
- Each successful transaction creates a new version number.
- There are two ways to perform Time Travel.

### Method 1: Using VERSION AS OF
- You can access a table using its version number.
```
SELECT *
FROM employees VERSION AS OF 10;
```
- This retrieves the table as it existed in version 10.
### Method 2: Using TIMESTAMP AS OF
- You can also access a previous version using a timestamp.
```
SELECT *
FROM employees
TIMESTAMP AS OF '2026-12-22 10:00:00';
```
- This retrieves the table's state at the specified timestamp, if the required history and data files are available.

## Real-world use cases
- Recover data after accidental DELETE operations.
- Compare previous and current table versions.
- Investigate incorrect data loaded by an ETL pipeline.
- Identify when data changed.
- Debug issues in production tables.


# RESTORE TABLE 
- RESTORE TABLE is a Delta Lake command used to restore a table to an earlier version or timestamp.
- Suppose you accidentally delete important employee records.
- You can use RESTORE TABLE to bring the table back to its earlier state.
- Important difference
    - Time Travel allows you to read an older version without changing the current table.
    - RESTORE changes the current table state to match an older version.
### Syntax
- To restore a table to a particular version:
```
RESTORE TABLE TAB_NAME
TO VERSION AS OF version_number;

RESTORE TABLE TAB_NAME
TO TIMESTAMP AS OF timestamp_value;
```


# VACCUM
- VACUUM is a Delta Lake command used to physically delete obsolete data files that are no longer referenced by the current table snapshot and are eligible for removal.
- When we execute DELETE, UPDATE, or MERGE, Delta Lake may mark old Parquet files as removed.
- However, those files are not immediately deleted from storage.
- They remain physically available for a retention period.
- VACCUM is used to clean up those obsolete files.
- Default retention period is 7 days.
- If a file was marked as removed today, VACUUM normally won't physically delete it until it has been eligible for at least seven days.
- The actual deletion depends on when VACUUM runs.
- Important: Seven days is the default deleted-file retention period, not an automatic deletion schedule. You must execute VACUUM.

## Can we change the retention period?
- Yes, you can specify a different retention period directly in the VACUUM command.
- For example,
```
VACCUM employees RETAIN 168 HOURS;
```
- You can also configure the table's deleted-file retention property:
```
ALTER TABLE employees
SET TBLPROPERTIES (
      'delta.deletedFileRetentionDuration' = 'interval 14 days'
);
```

## VACCUM FULL vs LITE
- Depending on your Delta Lake version and environment, you may encounter two VACUUM modes.
    1. FULL : Scans the table directory to identify eligible unreferenced files.
    2. LITE : Uses the transaction log to identify eligible files, avoiding a full directory listing.
