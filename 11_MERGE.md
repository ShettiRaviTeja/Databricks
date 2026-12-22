# MERGE (UPSERT)
- MERGE is an operation used to perform INSERT, UPDATE and DELETE operations together based on a matching condition.
- It is commonly used in incremental data loading pipelines.

## What is UPSERT?
- UPSERT = UPDATE + INSERT
- It means:
  - If a record already exists in the target table, update it or else insert it.

## MERGE Syntax
```
MERGE INTO customers AS target

USING new_customers AS source

ON target.customer_id = source.customer_id

WHEN MATCHED THEN
    UPDATE SET
        target.customer_name = source.customer_name,
        target.city = source.city

WHEN NOT MATCHED THEN
    INSERT (
        customer_id,
        customer_name,
        city
    )
    VALUES (
        source.customer_id,
        source.customer_name,
        source.city
    );
```

## Different MERGE Conditions
- Delta Lake supports different conditions inside MERGE.
### A. WHEN MATCHED
- When a matching record exists in the target table.
```
WHEN MATCHED THEN
UPDATE SET *
```
- Update matching records.

### B. WHEN NOT MATCHED
- When a record exists in the source but not in the target.
```
WHEN NOT MATCHED THEN
INSERT *
```
- Insert new records.

### C. WHEN NOT MATCHED BY SOURCE
- When a record exists in the target but not in the source.
```
WHEN NOT MATCHED BY SOURCE THEN
DELETE
```
- Delete target records that don't have a matching source record.
- Be careful: This can delete many target records if your source contains only incremental data rather than a complete snapshot.
- When a MERGE operation executes:
    1. Delta Lake identifies matching records.
    2. It determines which records need updates, inserts or deletes.
    3. It writes the necessary changes.
    4. It commits the transaction through _delta_log.
    5. A new Delta table version is created.
- Depending on the table configuration and runtime, Delta Lake can use deletion vectors to avoid rewriting entire files for certain modifications.
