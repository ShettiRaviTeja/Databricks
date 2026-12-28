# Databricks Workflows
- Databricks Workflows allow us to automate and orchestrate data engineering tasks.
- In simple terms, instead of manually executing notebooks one after another, we can configure Databricks to execute them automatically in a predefined sequence.
- We can configure the notebooks to execute one after one automatically.
```
             Databricks Workflow
                     |
                     v
               Bronze Notebook
                     |
                     v
               Silver Notebook
                     |
                     v
                Gold Notebook
                     |
                     v
                Pipeline Done
```
- We can also configure:
    - When the workflow should execute.
    - Which task should execute first.
    - What happens if a task fails.
    - How many times a failed task should retry.
    - Where to send notifications.
    - Which compute resources should execute the tasks.
- Databricks Workflows are used to orchestrate and automate data engineering pipelines. They allow us to schedule tasks, define dependencies, configure compute resources, handle failures, and monitor executions.

# Jobs
- A Job is an executable unit configured in Databricks to perform a particular operation.
- For example, suppose you have a notebook that processes customer data.
- You want to execute that notebook automatically every day.
- You can create a job and configure that notebook as a task.
```
Databricks Job
      |
      v
Customer Processing Notebook
      |
      v
Read Customer Data
      |
      v
Transform Data
      |
      v
Write Delta Table
```
- A Job can contain one task or multiple tasks.
- For example: Single-task job
```
Job: Customer Data Processing
          |
          v
    Customer Notebook
```
- Multi-task job:
```
Job: Retail ETL Pipeline
          |
          v
     Bronze Task
          |
          v
     Silver Task
          |
          v
      Gold Task
```
- So, a job is not necessarily limited to one notebook.

## Job vs Workflow
- A job is the configuration that defines what should execute and how it should execute. It can contain multiple tasks with dependencies.
- People commonly use the term workflow to describe the overall orchestration of those tasks.

## Types of execution
- A Databricks Job can be executed in different ways:
### A. Manual execution
- You manually click the Run Now button.
- Example: You have modified your Silver notebook and want to test the complete pipeline.
### B. Scheduled execution
- You configure the Job to execute automatically.
- Example:
```
Job Name: Daily_Retail_ETL

Schedule: Every day
Time: 02:00 AM
Timezone: Asia/Kolkata
```
### C. Event-based execution
- You configure a trigger based on an event, such as the arrival of files in a cloud storage location.
- Example:
```
New CRM file arrives in ADLS
             |
             v
       Job Triggered
             |
             v
      Bronze Notebook
             |
             v
      Silver Notebook
             |
             v
       Gold Notebook
```

# Tasks
- A Task is an individual unit of work inside a Databricks Job.
- In simple words, whatever operation you want to perform inside a job, you configure it as a Task.
- For example, consider a Retail Data Engineering project.
- You have three operations:
  1. Read raw customer data.
  2. Clean customer data.
  3. Generate customer analytics.
- You can configure each operation as separate task.
```
           Job: Retail_ETL
                  |
          +-------+-------+
          |       |       |
          v       v       v
        Task 1  Task 2  Task 3
        Bronze  Silver   Gold
```
- Each task performs a specific operation.
- Important: A task doesn't necessarily mean a notebook. A task can execute a notebook, Python script, SQL query, pipeline or other supported workload.

## Types of Tasks in Databricks
- Databricks supports different task types depending on the workload.
### A. Notebook Task
- A Notebook Task executes a Databricks notebook.
- Suppose you have these notebooks:
```
Workspace
   |
   └── Retail_Project
          |
          ├── bronze_notebook
          ├── silver_notebook
          └── gold_notebook
```
- When do we use Notebook Tasks?
  - PySpark transformations
  - Data ingestion
  - Data cleaning
  - Delta Lake operations
  - Complext ETL processing
### B. Python Script Task
- A Python Script Task executes a Python file instead of a notebook.
- For example, suppose you have a Python file: customer_validation.py
```
import pandas as pd
df = pd.read_csv("customers.csv")
print("Total customers:", len(df))
print(df.isnull().sum())
```
- You can configure this file as a Python Script Task in a Databricks Job.
### C. SQL Task
- A SQL Task executes SQL statements or a SQL query using Databricks SQL.
- For example:
```
CREATE OR REPLACE TABLE gold.customer_summary AS
SELECT
    city,
    COUNT(*) AS customer_count
FROM silver.cleaned_customers
GROUP BY city;
```
- You can configure this SQL statement as a SQL Task.
- When do we use SQL Tasks?
  - Creating tables and views.
  - Data aggregations
  - SQL-based transformations
  - Running analytical queries
  - Performing database operations
### D. Pipeline Task
- A Pipeline Task executes a Lakeflow Spark Declarative Pipelines pipeline (formerly Delta Live Tables).
- Suppose you have developed a declarative pipeline that processes data through Bronze, Silver and Gold.
- Instead of executing individual notebooks, you can configure the pipeline itself as a task.
```
Databricks Job
      |
      v
Pipeline Task
      |
      v
Lakeflow Spark Declarative Pipelines
      |
      v
Bronze → Silver → Gold
```
- This is useful when your data processing is developed using declarative pipelines.
### E. Other Task Types
- Databricks also supports other task types, depending on the workload and configuration.
  1. Notebook
  2. Python Script
  3. SQL
  4. Pipeline
  5. JAR
  6. Spark Submit
  7. dbt
  8. Run Job

#### Task Dependencies
- Task dependencies define the execution order between tasks.
- Consider this example:
```
       Bronze Task
            |
            v
       Silver Task
            |
            v
        Gold Task
```
- Here
  - Silver depends on Bronze.
  - Gold depends on Silver.
- What does this mean?
  - Bronze executes first
  - After Bronze succeeds, Silver executes.
  - After Silver succeeds, Gold executes.
- You configure these dependencies while creating the Job.

#### What if tasks don't have dependencies?
- Consider this example:
```
              Job
               |
       +-------+-------+
       |       |       |
       v       v       v
     Task A  Task B  Task C
```
- If no dependencies exist between these tasks, Databricks can execute them in parallel, subject to available compute resources and concurrency settings.
- For example:
  - Task A processes customer data.
  - Task B processes product data.
  - Task C processes supplier data.
- Since they are independent, they don't need to wait for one another.

#### Mixed dependencies
- You can also combine parallel and sequential execution.
```
              Start
                |
        +-------+-------+
        |               |
        v               v
    Customer         Product
     Bronze           Bronze
        |               |
        v               v
    Customer         Product
     Silver           Silver
        |               |
        +-------+-------+
                |
                v
          Gold Analytics
```
- Here, customer and product processing can happen independently.
- Gold Analytics waits until both Silver tasks finish successfully.
- This is called a DAG (Directed Acyclic Graph).
    - Directed: Tasks have a specific execution direction.
    - Acyclic: There are no circular dependencies.
    - Graph: Tasks are represented as connected nodes.

# Task Clusters in Databricks Workflows
- A Task Cluster is the compute resource used to execute a task in a Databricks Job.
- In simple terms:
  - A Job defines what needs to be executed.
  - A Task defines the individual operation.
  - A Cluster provides the compute resources required to execute that task.
## Why do we need Task Clusters?
- Imagine you have three tasks:
   1. Bronze - Ingest raw CSV files.
   2. Silver - Clean and transform data.
   3. Gold - Perform aggregations.
- For example:
   - Bronze : 2 workers
   - Silver : 4 workers
   - Gold : 6 workers
- Why?
   - Bronze may perform simple file ingestion.
   - Silver may perform complex joins and transformations.
   - Gold may perform large aggregations.
- We can configure compute according to the workload.
- This helps us manage performance and cost.

## Types of Compute in Databricks Jobs
### A. Job Compute
- Job compute is compute provisioned specifically for running tasks in a job.
- For example:
```
Retail ETL Job
      |
      v
Job Compute
      |
      +---- Bronze Task
      |
      +---- Silver Task
      |
      +---- Gold Task
```
- A job can use the same compatible job compute for multiple tasks.
- The compute is provisioned for the job run and is automatically terminated when it is no longer needed.
- Advantages:
    - Dedicated to job execution.
    - No need to manually start and stop compute.
    - Suitable for production workloads.
    - Supports automated job execution.
### B. Existing All-Purpose Compute
- All-purpose compute is generally used for interactive development.
- For example, you create a cluster and manually attach your notebook to it.
- You can also configure a Job to use existing all-purpose compute when supported.
- However, for production Jobs, job compute is generally preferred because it provides better workload isolation and lifecycle management.

## Shared Compute vs Separate Compute
- Shared Job Compute means multiple compatible tasks use the same job compute.
- Advantages are less compute provisioning overhead, reduce startup time between tasks.
- Separate Job Compute means each task gets its own compute configuration.
- Advantages is better isolation.
- However, separate compute can increase provisioning time and cost.


# Job Triggers
- A Trigger defines when a Job should execute.
- For example
    - Every day at 2 AM.
    - Every Monday.
    - Every 30 minutes.
    - Whenever a new file arrives in ADLS Gen2.
- Without triggers, you would need to manually click Run Now to execute your Job.
- A Job Trigger is a configuration that automatically starts a Job based on a specified condition or event.
## Types of Job Triggers
### 1. Scheduled Trigger
- A Scheduled Trigger executes a Job at a predefined date and time or at recurring intervals.
- When do we use Scheduled Triggers?
  - Daily ETL pipelines.
  - Weekly reports.
  - Monthly financial processing.
  - Regular data synchronization.
  - Periodic data quality checks.
### Cron Expression
- Cron is a scheduling expression used to define when a Job should execute.
- Instead of selecting every day or every week manually, we can use a cron expression to define a schedule.
- A common cron expressions contains six fields:
```
Seconds Minutes Hours Day Month Day-of-week
```
- For example:
```
0 0 2 * * ?
```
- It means execute every day at 2 AM.
- Remember: Both day-of-month and day-of-week should not be *, atleast one should be ?.
### 2. File Arrival Trigger
- A File Arrival Trigger automatically starts a Job when new files arrive in a monitored cloud storage location.
```
        New File Arrives
                |
                v
       ADLS Gen2 Folder
                |
                v
       File Arrival Trigger
                |
                v
         Databricks Job
                |
                v
        Bronze Ingestion
                |
                v
        Silver Processing
                |
                v
         Gold Analytics
```
- For example, you can monitor:
```
abfss://landing@retailstorage.dfs.core.windows.net/customers/
```
- When new files arrive in that monitored location, Databricks can trigger the job.
- Important points
  - The monitored location must be accessible to Databricks.
  - File-arrival detection relies on cloud storage events and supported notification infrastructure.
  - You can configure the minimum time between triggers and other detection settings.
  - File arrival does not mean every file necessarily creates a separate Job run. Multiple arrivals     may be grouped according to the trigger configuration.

### What is a Continuous Trigger?
- A Continuous Trigger is used to keep a supported Job running continuously rather than starting it at separate scheduled intervals.
- For example, imagine a streaming application that continuously processes incoming events.
- Unlike a scheduled Job, which starts at specified times, a continuous Job is designed to keep running.
- It is useful for workloads that need ongoing processing.

# Job Notifications
- Job Notifications allow us to receive alerts about the execution status of Databricks Jobs.
- Suppose any task fails because of an unexpected data format. How will you know that the pipeline failed?
- You cannot continuously monitor the Databricks workspace.
- Instead, you configure Job Notifications.
- Databricks can send an email notification when:
  - A Job starts
  - A Job succeeds
  - A Job fails
  - A Job takes longer than expected
  - A task fails
## Types of Job Notifications
### A. On Start
- This notification is sent when a job run starts.
### B. On Success
- Sent when the Job completes successfully.
### C. On Failure
- Sent when a Job fails.
### D. On Duration Warning Threshold Exceeded
- Suppose your normal ETL pipeline takes 15 minutes.
- But today, it takes 60 minutes.
- Even if the Job is still running successfully, you might want to know why it is taking longer than usual.
- You can configure a duration warning threshold.

## Job-Level vs Task-Level Notifications
### A. Job-Level Notifications
- These notifications are associated with the overall Job run.
- Suppose Gold fails. The overall Job may be marked as failed, and the configured Job-level failure notification can be sent.
### B. Task-Level Notifications
- These notifications are configured for individual tasks.

# Job Parameters
- Job Parameters allow us to pass values dynamically to a Databricks Job and its tasks instead of hardcoding values inside notebooks.
- Suppose you have a Bronze notebook that reads customer data.
- You currently have this code:
```
df = spark.read.csv(
    "/Volumes/workspace/default/retail_data/customers.csv",
    header=True
)
```
- Here, the file path is hardcoded.
- Instead, we can use parameters.
```
file_path = dbutils.widgets.get("file_path")

df = spark.read.csv(
    file_path,
    header=True
)
```
- Now we can pass different file paths without modifying the notebook.
- The same notebook can process different files.
- This is called parameterization.

## Passing the values between different tasks within the same Job.
- Use:
```
Task 1 : Bronze

record_count = df.count()
dbutils.jobs.taskValues.set(
    key="bronze_record_count",
    value=record_count
)

Task 2 : Silver

bronze_count = dbutils.jobs.taskValues.get(
    taskKey="Bronze",
    key="bronze_record_count"
)
print("Bronze record count:", bronze_count)
```

# Libraries
- Libraries are external packages or dependencies that provide additional functionality to our code.
- For example, Python has some built-in modules, but sometimes we need additional functionality that is not available by default.
- We install external libraries to use those features.
- Example: Suppose you are developing a data pipeline using PySpark.
- You may need:
  - pandas : for data manipulation
  - requests : for making API calls
  - openpyxl : for reading and writing Excel files.
  - faker : for generating sample data.
  - azure-storage-blob : for interacting with Azure Blob Storage.

## Different ways to install libraries
- In Databricks, you can install libraries in different ways.
### Method 1: Using %pip
- We can install Python libraries directly inside a notebook using the %pip magic command.
- Example: %pip install requests
### Method 2: Installing libraries through Job or Task configuration
- When configuring a Job, some task types and compute configurations allow you to specify dependencies or libraries as part of the task setup.
### Method 3: Cluster-level libraries
- In classic Databricks compute, you can install libraries at the cluster level.
- It can be made available to all notebooks using that cluster.
- This avoids installing the same library separately in each notebook.

# Retries and Failure Handling
- Retries mean automatically executing a failed task again without requiring us to manually restart the task.
- Important: Retries are useful for temporary failures, such as network interruptions or temporary service unavailability. They won't necessarily fix permanent errors, such as incorrect SQL syntax or missing columns.
## How to configure Retries?
- When creating a Databricks Job:
    1. Open Workflows.
    2. Select Jobs & Pipelines.
    3. Open your Job.
    4. Select the required task.
    5. Open its task configuration.
    6. Find the retry settings.
    7. Configure the maximum retries and retry interval, where available.
## Repair and Rerun
- Databricks also provides a useful features called Repair Run.
- Suppose:
  - A succeeds.
  - B succeeds.
  - C fails.
  - D succeeds.
  - E is skipped because C failed.
- You don't necessarily need to execute everything again.
- You can use Repair Run to rerun the failed task and the downstream tasks that need to execute again.
- This can save execution time and compute costs.

# Duration Threshold
- A Duration Threshold is used to monitor how long a Job or Task takes to execute.
- We configure a maximum expected execution duration. If the execution exceeds that duration, Databricks can notify us.
- Interview point: A duration threshold is an alerting mechanism, whereas a timeout is an execution limit.

# Task Depends on
- Depends on defines the relationship between tasks and determines their execution order.

# Run if - Dependency Conditions
- Suppose Task C depends on Task A and Task B.
- What should happen if:
    - Both A and B succeed?
    - A succeeds but B fails?
    - Both fail?
    - One gets skipped?
- This is where Run if comes into the picture.
- Run if determines the condition under which a task should execute based on the results of its dependencies.
## All succeeded
- The task executes only when all its upstream dependencies succeed.
- Use case: Your Gold task should execute only when both the Silver Customers and Silver Products tasks succeed.
## At least one succeeded
- The task executes when at least one of its dependencies succeeds.
- Use case: You have two independent data sources. You want a reporting task to run if at least one source has been processed successfully.
## None failed
- The task executes if none of its dependencies failed.
- Use case: You want a task to execute when upstream tasks have not failed, even if some were skipped.
## All done
- The task executes after all its dependencies reach a terminal state, regardless of whether they succeeded, failed, or were skipped.
- Use case: You want to execute a cleanup task after the processing tasks finish, regardless of their outcome.
- For example, delete temporary files or perform cleanup operations.
## At least one failed
- The task executes when at least one dependency fails.
- Use case: You want to execute an error-handling or failure-logging task whenever an upstream task fails.
