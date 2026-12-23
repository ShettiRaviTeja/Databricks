# Databricks Compute and Cluster Creation
# What is Databricks Compute?
- Databricks Compute refers to the computing resources used to execute our workloads, such as PySpark code, SQL queries, notebooks, and data engineering jobs.
- For example, suppose you write this code in a Databricks notebook:
```
df = spark.read.csv("/Volumes/workspace/default/data/customers.csv")
df.groupBy("city").count().show()
```
- Your notebook contains the code, but the code needs computing resources to execute.
- Databricks provides those resources through Compute.
- Compute provides:
    - CPU to execute calculations
    - Memory to store intermediate data
    - Executors to process data in parallel
    - Storage and networking resources required by the workload

# What is a Cluster?
- A cluster is a collection of computing resources that work together to execute distributed processing workloads.
- In Databricks, a classic multi-node compute resource generally contains:
  1. Driver Node
  2. Worker Nodes

## Types of Databricks Compute
- Important ones are:
  1. All-purpose compute
  2. Jobs compute
  3. Serverless compute
  4. SQL warehouses

### 1. All-purpose Compute
- All-purpose compute is primarily used for interactive development and analysis.
- For example:
    - Writing PySpark code.
    - Testing transformations.
    - Exploring datasets.
    - Debugging notebooks.
    - Learning Spark concepts.
- Suppose you are developing your Azure Retail Data Platform.
- You are writing Bronze, Silver, and Gold notebooks and testing each transformation.
- You can attach those notebooks to all-purpose compute.
- Important characteristics:
    - Can be manually started and terminated.
    - Can be reused across multiple notebook sessions.
    - Can be shared with other users, depending on access mode and permissions.
    - You manage its configuration.

### 2. Jobs Compute
- Jobs compute is designed for automated workloads.
- Suppose you have completed your data pipeline.
- You don't want to manually open each notebook and execute it every day.
- Instead, you create a Databricks job and schedule it.
- When the job runs, Databricks provisions job compute if you selected classic jobs compute.
- After the job completes, the job compute is terminated.
- Job compute is intended for automated workloads, whereas all-purpose compute is mainly for interactive workloads.

### 3. Serverless Compute
- Serverless compute allows us to execute workloads without manually configuring and managing the underlying compute infrastructure.
- For example, traditionally, we configure:
  - Worker nodes
  - Driver node
  - Node types
  - Autoscaling
  - Runtime versions
- With serverless compute, Databricks manages the infrastructure and scaling.
- You focus on writing and executing your code.
- Serverless compute is available for supported workloads such as notebooks and jobs.
- Important: Serverless compute is not the same as classic cluster creation. You don't manually create and configure a traditional cluster for it.

### 4. SQL Warehouse
- A SQL Warehouse is compute optimized for executing SQL queries and analytical workloads.
- For example:
```
SELECT city, SUM(sales)
FROM gold_sales
GROUP BY city;
```
- SQL Warehouses are commonly used by:
  - Databricks SQL
  - Power BI
  - Business analysts
  - SQL dashboards

## What is a Cluster Pool?
- A cluster pool is a collection of ready-to-use cloud instances that can reduce cluster startup time.
- Imagine you create a new cluster every time you run a job.
- Normally, Databricks may need to request new virtual machines from the cloud provider.
- This can take time.
- Instead, you can configure a pool containing idle instances.
- When you create a cluster using that pool, Databricks can allocate available instances from it.
- Think of it like a parking area containing vehicles ready for use.
- Benefits:
    - Reduces startup time.
    - Helps reuse available instances.
    - Useful when frequently creating and terminating clusters.
- A pool does not itself execute Spark jobs. It provides instances that clusters can use.
