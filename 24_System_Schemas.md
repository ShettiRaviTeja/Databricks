# Databricks System Schemas - Cost Monitoring and Cost Observability
## What is System Tables?
- Databricks maintains a special catalog called the system catalog.
- Inside this catalog, Databricks provides system schemas and tables containing operational information about your Databricks account and workspaces.
- These tables are managed and maintained by Databricks.
- They help us monitor:
    - Compute resource usage.
    - Job execution details.
    - Account billing and costs.
    - Cluster information.
    - SQL warehouse usage.
    - Audit logs and security events.
    - Data lineage.
- Important: System tables are primarily read-only. We query them to analyze Databricks activity; we don't use them as normal application tables.

## Important System Schemas
- system.billing : Monitor DBU consumption and costs
- system.compute : Monitor compute resources and configurations
- system.lakeflow : Monitor jobs, tasks and job executions
- system.access : Audit logs, permissions and data lineage
- system.query : Monitor SQL query execution
- system.data_quality_monitoring : Monitor data quality results
- These schemas contain multiple system tables.

## System Billing Schema
- The billing schema is primarily used to understand how much Databricks compute and other billable resources are being consumed.
- Its important tables include:
### A. system.billing.usage
- This table contains billable usage records for your Databricks account.
- For example, if a Databricks job consumes 50 DBUs, the usage information can be recorded in this table.
- Remember: DBU means Databricks Unit. It is a normalized unit of processing capability used for Databricks billing.
- Example: View billing records
```
SELECT *
FROM system.billing.usage
LIMIT 10;
```
- Example: Calculate daily DBU consumption
```
SELECT
    usage_date,
    SUM(usage_quantity) AS total_dbus
FROM system.billing.usage
GROUP BY usage_date
ORDER BY usage_date DESC;
```

## System Compute Schema
### What is system.compute?
- system.compute is a system schema that contains information about Databricks compute resources.
#### A. system.compute.clusters
- This table contains information about clusters.
- For example, it can help identify:
  - Cluster ID
  - Cluster name
  - Cluster owner
  - Cluster configuration
  - Runtime version
  - Creation and termination information
- Real-world scenario:
    - Suppose your organization has 50 clusters.
    - You want to identify which clusters are configured with a particular runtime version.
    - You can inspect the cluster records and filter them.
#### B. system.compute.node_types
- This table provides information about available compute node types.
- A node type determines the hardware characteristics of a compute node, such as:
  - CPU capacity
  - Memory
  - Instance family
- For example, one cluster might use a memory-optimized node type, while another uses a compute-optimized node type.
- This information helps understand the hardware configurations used by compute resources.
#### C. system.compute.warehouse_events
- This table contains SQL warehouse lifecycle events.
- For example:
  - Warehouse started
  - Warehouse stopped
  - Warehouse resized
- It helps administrators understand warehouse activity.

- Important Interview point:
  - system.billing helps us understand how much we are spending.
  - system.compute helps us understand which compute resources are configured and how they are operating.


## System lakeflow Schema
- This is particulary important for Data Engineers because it helps monitor Databricks Jobs and Workflows.
- Suppose you have three ETL jobs:
  1. Orders ingestion
  2. Customers transformation
  3. Products aggregation
- You want to monitor:
  - Which jobs ran?
  - Which jobs succeeded?
  - Which jobs failed?
  - How long did each job take?
  - How many times did a job execute?
- The system.lakeflow schema provides job and task execution information.
- Important tables include:
```
system.lakeflow.jobs : Job information
system.lakeflow.job_run_timeline : Job execution history and timing
system.lakeflow.job_task_run_timeline : Task execution history and timing
```


## System access schema
- This schema is important for security, auditing and governance.
- Suppose:
    - Ravi reads a customer table.
    - Another user modifies a Delta table.
    - An administrator changes permissions.
    - A user accesses sensitive data.
- Management wants to know who performed these operations.
- The system.access schema helps investigate access and audit-related activities.
- Important tables include:
```
system.access.audit : Records audit events
system.access.table_lineage : Tracks table-level data lineage
system.access.column_lineage : Tracks column-level data lineage
```
- We use system.access for auditing, security monitoring and data lineage.


## System query schema
- This schema helps monitor SQL query execution.
- Suppose your analytics team executes hundreds of SQL queries every day.
- Management wants to identify:
    - Which queries take the longest?
    - Which queries consume more resources?
    - Which queries are frequently executed?
    - Which queries are failing?
- The system.query schema provides query-related monitoring information.
- system.query.history provides SQL query execution history.
