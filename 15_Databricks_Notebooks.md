# Databricks Notebooks
- A Databricks Notebook is an interactive development environment where we can write, execute, test, and organize code for data engineering, data analysis, and machine learning.
- We can write code using different languages, such as:
    - Python
    - SQL
    - Scala
    - R
- For example, as a Data Engineer, we can use notebooks to:
    - Read data from ADLS Gen2.
    - Perform transformations using PySpark.
    - Create Delta tables.
    - Implement Bronze, Silver, and Gold layers.
    - Execute SQL queries.
    - Build ETL/ELT pipelines.

## What are Cells?
- A notebook contains multiple cells.
- Each cell can contain code or text.
- Important shortcuts:
    - Shift + Enter : Execute current cell and move to next
    - Ctrl + Enter : Execute current cell
    - Esc : Exit cell editing mode
    - A : Insert cell above (When in command mode)
    - B : Insert cell below (When in command mode)

## Notebook-to-Notebook Execution
- Suppose you have 3 notebooks.
- You can execute one notebook from another using %run.
- Example:
```
%run ./bronze_layer
```
- This executes the Bronze notebook in the current notebook's context.
- Important: %run also makes variables and functions defined in the execute notebook available to the calling notebook.


# Magic Commands
- Magic commands are special commands in Databricks notebooks that allow us to perform operations beyond writing normal Python code.
- They are useful for:
    - Switching programming languages.
    - Executing SQL queries.
    - Running shell commands.
    - Displaying documentation.
    - Executing other notebooks.
    - Managing notebook output.
- Magic commands begin with %.
- Example:
    - %python
    - %scala
    - %md
    - %sql
    - %fs
    - %sh
    - %run
    - %pip
