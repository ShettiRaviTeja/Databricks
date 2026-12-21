# **Data Plane and Control Plane**
- These are the two important components of the Databricks architecture.
- The main reason Databricks separates these two planes is to separate platform management from actual data processing.
- Control Plane: Manages and controls the Databricks platform.
- Data Plane (Compute Plane): Executes your code and processes your data

## Control Plane
- The Control Plane is the management layer of Databricks.
- It is hosted and managed by Databricks in its cloud environment.
- Its responsibility is to manage your Databricks workspace and coordinate the resources required to execute your workloads.
### What does the Control Plane contain?
**1. Databricks Web Application**
- When you open your Databricks workspace in a browser, you are interacting with the web application.
- For example:
  - Creating notebooks.
  - Writing PySpark code.
  - Creating workflows.
  - Managing clusters.
  - Viewing workspace configurations.
- These workspace interactions are handled through the Control Plane.

**2. Notebook Management**
- Suppose you create a notebook:
```
df = spark.read.csv("/mnt/bronze/customers.csv")
df.show()
```
- The notebook interface and its associated workspace information are managed through the Control Plane.
- When you execute the notebook, the commands are sent to the compute resources for execution.
- An important distinction:
    - The Control Plane manages your notebook, but it does not perform the actual Spark transformations on your data.

**3. Cluster Management**
- Suppose you want to create a cluster with:
    - 1 Driver node.
    - 3 Worker nodes.
- When you request cluster creation:
    1. The Control Plane receives your request.
    2. It processes the cluster configuration.
    3. It coordinates the provisioning of compute resources.
    4. Once the resources are available, the cluster becomes ready for your workloads.
- The actual Spark computation happens in the Compute Plane.

**4. Job Management**
- Suppose you create a Databricks job that executes three notebooks.
- The Control Plane manages the job configuration, scheduling and orchestration.
- The compute resources execute the notebooks.

**5. Workspace Configuration**
- Other responsibilities include:
  - Workspace management.
  - User and group management.
  - Access and authentication.
  - Job configurations.
  - Cluster configurations.

## Data Plane (Compute Plane)
- The Data Plane is where the actual data processing happens.
- It contains the compute resources required to execute your Spark workloads.
- For example:
```
df = spark.read.format("csv").load("/mnt/bronze/customers.csv")
df.groupBy("country").count()
```
- The actual execution of these operations happens in the Compute Plane.
### What does the Data Plane contain?
- For classic Databricks compute:
**1. Driver Node**
  
**2. Worker Nodes**

**3. Spark Runtime**
- The Databricks Runtime provides the software environment required to execute Spark workloads.
- It includes components such as:
    - Apache Spark.
    - Delta Lake.
    - Databricks optimizations.
    - Other runtime libraries.

**4. Data Processing**
- All the actual processing operations happen here:
  - Reading Data
  - Filtering Data
  - Joining DataFrames
  - Aggregating records
  - Shuffling data
  - Writing Delta Tables

### Where is the Data Plane located?
- In Classic Compute : In your cloud provider account. Eg: Azure Databricks in Azure Subscription.
- In Serverless Compute : In a Databricks-managed cloud environment. Eg: Serverless compute resources run in infrastructure managed by Databricks.


# What happens if the Control Plane becomes unavailable?
- Consider two scenarios:
## 1. Control Plane is unavailable
- You might experience problems with:
    - Opening your workspace.
    - Creating new clusters.
    - Managing jobs.
    - Submitting new workloads.
- Already-running compute workloads may continue operating, depending on the nature of the Control Plane disruption.

## 2. Compute Plane is unavailable
- You might experience:
    - Cluster failures.
    - Executor failures.
    - Driver failures.
    - Failed Spark jobs.
    - Interrupted data processing.
- The workspace itself may still be accessible because it is managed separately.
