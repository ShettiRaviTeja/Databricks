# CI/CD in Databricks
## What is CI/CD?
- Imagine you are working as a Data Engineer in a company.
- Your responsibility is to develop a data pipeline using:
    - Azure Data Factory
    - Azure Databricks
    - PySpark
    - ADLS Gen2
    - Delta Lake
- You develop a PySpark notebook that performs the following operations:
```
Source CSV Files
      |
      v
Azure Data Factory
      |
      v
ADLS Gen2 (Bronze)
      |
      v
Databricks (PySpark)
      |
      v
Silver Layer
      |
      v
Gold Layer
      |
      v
Power BI
```
- You successfully develop and test this pipeline.
- Now, your company wants to deploy this pipeline into the production environment.
- How do you do that?
- Traditional approach (without CI/CD)
- You might perform the following steps manually:
    1. Open your development Databricks workspace.
    2. Download the notebooks.
    3. Open the production Databricks workspace.
    4. Upload the notebooks.
    5. Configure the production job.
    6. Configure the production parameters.
    7. Configure the required permissions.
    8. Execute the pipeline.
    9. Verify the output.
- Imagine doing this every time you modify your code!
- It becomes time-consuming and introduces human errors.
- CI/CD solves this problem by automating the process of testing and deploying code.

## Definition
- CI/CD stands for:
  - CI - Continuous Integration
  - CD - Continuous Delivery or Continuous Deployment
- It is a software development practice that automates code integration, testing, and deployment.

## What is Continuous Integration (CI)?
- Continuous Integration means frequently integrating developers' code changes into a shared Git repository and automatically validating those changes.
- CI Workflow:
```
Developer A       Developer B       Developer C
     |                 |                 |
     v                 v                 v
 Bronze Code       Silver Code       Gold Code
     |                 |                 |
     +-----------------+-----------------+
                       |
                       v
                 GitHub Repository
                       |
                       v
                 CI Pipeline
                       |
                       v
                 Automated Tests
                       |
                +------+------+
                |             |
              Passed        Failed
                |             |
                v             v
          Accept Changes   Notify Developer
```
- Whenever developers push their code or create a pull request, the CI pipeline can automatically execute tests.
- For example:
    - Test 1: Syntax validation: Does the PySpark code contain syntax errors?
    - Test 2: Unit testing: Does the transformation function produce the expected output?
    - Test 3: Data validation: Are there any unexpected null values?
    - Test 4: Integration testing: Can the Bronze, Silver and Gold components work together                correctly?
- If the tests pass, the changes can be merged into the main branch according to the team's approval process.
- If the tests fail, developers need to fix the problems.
## Important point
- CI primarily focuses on:
    - Integrating code changes.
    - Detecting errors early.
    - Running automated tests.
    - Maintaining code quality.
- In simple words: CI checks whether the newly developed code is working correctly before it is accepted into the project.

## What is Continuous Delivery (CD)?
- Now imagine all developers have successfully integrated their code into the main GitHub repository.
- The code has passed the required tests.
- Now, we need to move the application or data pipeline into another environment.
- This is where Continuous Delivery comes into the picture.
- Continuous Delivery automates preparing and deploying validated code to environments such as development, testing, staging and production, while retaining a release approval step when required.
- Suppose we have three Databricks workspaces:
    1. Development workspace.
    2. Testing workspace.
    3. Production workspace.
- Our code is currently available in GitHub.
- The CD pipeline can automatically deploy the code into these workspaces.
```
             GitHub Repository
                     |
                     v
                CI Pipeline
                     |
                Run Tests
                     |
                Tests Passed
                     |
                     v
                CD Pipeline
                     |
          +----------+----------+
          |          |          |
          v          v          v
         DEV        TEST       PROD
      Workspace  Workspace  Workspace
```
- For example: You developed a PySpark notebook in the development environment.
- After successful testing:
    - The notebook is deployed to the testing environment.
    - The team verifies the pipeline.
    - After approval, it is deployed to production.
- This entire deployment process can be automated.
## Important point
- CD focuses on:
    - Deploying validated code.
    - Maintaining consistency across environments.
    - Reducing manual deployment activities.
    - Managing releases.

## Different Environments
- Generally, organizations maintain three environments.
### A. Development Environment (DEV)
- This is where developers write and modify code.
- For example:
  - You are developing a PySpark notebook to transform customer data.
  - You create: customer_transformation.py
  - You execute it and verify the output.
  - You can make changes whenever necessary.
### B. Testing Environment (TEST / QA)
- Once development is completed, the code is moved into the testing environment.
- Here, the testing team or Data Engineers verify:
   - Whether the code works correctly.
   - Whether transformations produce expected results.
   - Whether data quality rules are satisfied.
   - Whether the pipeline handles unexpected data.
- For example:
  - In the development environment, you tested your notebook with 100 records.
  - In the testing environment, you test it with 100,000 records and different input scenarios.
### C. Production Environment (PROD)
- Once the code successfully passes testing and receives the required approval, it is deployed into production.
- Production contains the actual business workloads.
- For example:
    - Daily customer data ingestion.
    - Sales transformations.
    - Financial reporting.
    - Business dashboards.
- You should avoid directly experimenting with production workloads.
- Important: These environments can be separate Databricks workspaces, or organizations can implement other isolation strategies using catalogs and schemas.
- For enterprise deployments, separate workspaces provide stronger isolation.

## Tools used for CI/CD in Databricks
- Git : Version Control
- GitHub : Hosting Git repositories
- Azure DevOps : CI/CD automation
- GitHub Actions : Automating CI/CD workflows
- Databricks CLI : Interacting with Databricks programmatically
- Declarative Automation Bundles : Defining and deploying Databricks projects.
- Terraform : Managing Infrastructure
- Pytest : Python Unit Testing
