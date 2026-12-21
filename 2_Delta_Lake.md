# What is Delta Lake?
- Traditional Parquet files alone do not provide all the capabilities required for reliable data engineering.
- Consider these problems.
1. Atomicity
2. Concurrent Writes
3. Schema enforcement
4. Time travel

- Delta Lake is an open-source storage layer that brings ACID transactions, scalable metadata handling, schema enforcement, schema evolution and time travel capabilities to data lakes.
- It works on top of existing data storage systems such as:
    - Azure Data Lake Storage Gen2.
    - Amazon S3.
    - Google Cloud Storage.
- Delta Lake uses Parquet files to store actual data and a transaction log to track changes made to the table.
- This is the most important concept.
- Delta Lake = Parquet Data Files + Transaction Log
```
              ADLS GEN2
                  |
                  |
             Delta Table
                  |
          -------------------
          |                 |
      Data Files       Transaction Log
          |                 |
      Parquet Files      _delta_log/
                            |
                       JSON Files
                            |
                       Checkpoints
                       (Parquet)
```

## How does Delta Lake work internally?
- Suppose you create a Delta table.
```
df.write \
    .format("delta") \
    .mode("overwrite") \
    .save("/mnt/retail/customers")
```
- Delta Lake creates a directory structure similar to this:
```
customers/
│
├── part-00000-abc.snappy.parquet
├── part-00001-def.snappy.parquet
│
└── _delta_log/
    ├── 00000000000000000000.json
    └── _last_checkpoint
```

## Important Features of Delta Lake
- ACID transactions
- Schema enforcement
- Schema evolution
- Time Travel
- UPSERT
- DELETE
- UPDATE
- Batch Processing
- Streaming
- OPTIMIZE
