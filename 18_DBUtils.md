# What are Databricks Utilities (DBUtils)?
- DBUtils is a collection of utilities provided by Databricks to perform common operations inside Databricks notebooks.
- Instead of writing complex code for every operation, we can use DBUtils to perform tasks easily.
- For example, using DBUtils, we can:
    - Access files and directories.
    - Read secrets without exposing passwords.
    - Create widgets to receive user inputs.
    - Run another notebook.
    - Manage notebook workflows.
- The general Syntax is:
```
dbutils.<utility>.<function>()
```
- For example:
```
dbutils.fs.ls("/Volumes/workspace/default/retail_data/")
```

## DBUtils Secrets
- DBUtils Secrets allows us to securely store and retrieve sensitive information such as:
    - Client IDs
    - Client Secrets
    - Passwords
    - API keys
    - Database credentials
    - Access tokens
- Instead of directly writing sensitive information inside a notebook, we store it in a Secret Scope and retrieve it whenever required.
- If someone gets access to your notebook, they might see the credentials.
- Also, if you push your notebook to GitHub, you might accidentally expose your credentials.

### Step 1: Create a Secret Scope
- A Secret Scope is a collection of secrets.
- For example, create a scope named: retail-scope
- You can create a Databricks-backed secret scope using the Databricks CLI or supported Databricks interfaces.
### Step 2: Store Secrets
- Inside the secret scope, store your credentials.
### Step 3: Retrieve secrets
- We use dbutils.secrets.get().
- Syntax:
```
dbutils.secrets.get(
    scope="<scope_name>",
    key="<secret_key>"
)
```
- Example:
```
client_id = dbutils.secrets.get(
    scope="retail_scope",
    key="client_id"
)

client_secret = dbutils.secrets.get(
    scope="retail_scope",
    key="client_secret"
)

tenant_id = dbutils.secrets.get(
    scope="retail_scope",
    key="tenant_id"
)
```
- Other useful Secret functions
1. List available secret scopes
```
dbutils.secrets.listScopes()
```
2. List secret keys inside a scope
```
dbutils.secrets.list("retail_scope")
```


## DBUtils File System (dbutils.fs)
- dbutils.fs is used to perform file and directory operations in Databricks.
- For example:
    - Listing files.
    - Creating directories.
    - Copying files.
    - Moving files.
    - Deleting files.
    - Reading file contents.
- It works with supported storage locations such as DBFS, Unity Catalog Volumes and cloud storage paths.
```
# Base path
base_path = "/Volumes/workspace/default/retail_data"

# 1. LS() - List files and directories
files = dbutils.fs.ls(base_path)

for file in files:
    print(file.name, file.size, file.path)


# 2. MKDIRS() - Create a directory
dbutils.fs.mkdirs(f"{base_path}/bronze")


# 3. CP() - Copy a file
dbutils.fs.cp(
    f"{base_path}/customers.csv",
    f"{base_path}/bronze/customers.csv"
)


# 4. MV() - Move a file
dbutils.fs.mv(
    f"{base_path}/products.csv",
    f"{base_path}/bronze/products.csv"
)


# 5. RM() - Delete a file
dbutils.fs.rm(
    f"{base_path}/orders.csv"
)


# 6. RM() - Delete a directory recursively
dbutils.fs.rm(
    f"{base_path}/bronze",
    True
)


# 7. HEAD() - Read the first 100 bytes
content = dbutils.fs.head(
    f"{base_path}/customers.csv",
    100
)

print(content)


# 8. PUT() - Write content into a file
dbutils.fs.put(
    f"{base_path}/sample.txt",
    "Hello Databricks",
    True
)


# 9. LS() - Verify the files after operations
dbutils.fs.ls(base_path)
```


## DBUtils Widgets
- Widgets are one of the most useful Databricks utilities, especially when building reusable and parameterized ETL pipelines.
- Widgets are UI elements that allow users to pass input values to Databricks notebooks at runtime.
- In simple words, instead of hardcoding values inside a notebook, we can accept values dynamically using widgets.

### Types of Widgets
- Databricks provides four commonly used widget types:
  1. Text
  2. Dropdown
  3. Combobox
  4. Multiselect
#### A. Text Widget
- A text widget allows users to enter any text value.
- Syntax:
```
dbutils.widgets.text(name, defaultValue, label)
```
- Example:
```
dbutils.widgets.text(
    "filename",
    "customers",
    "Enter File Name"
)
```
- To retrieve the entered value:
```
file_name = dbutils.widgets.get("filename")
print(file_name)
```
#### B. Dropdown Widget
- A dropdown widget allows users to select one value from a predefined list.
- Syntax:
```
dbutils.widgets.dropdown(name, defaultValue, choices, label)
```
- Example:
```
dbutils.widgets.dropdown(
    "environment",
    "dev",
    ["dev", "test", "prod"],
    "Select Environment"
)
```
#### C. Combobox Widget
- A Combobox allows users to either:
  - Select a value from predefined choices.
  - Enter their own value.
- Syntax:
```
dbutils.widgets.combobox(name, defaultValue, choices, label)
```
- Example:
```
dbutils.widgets.combobox(
    "department",
    "IT",
    ["IT", "HR", "Finance"],
    "Select Department"
)
```
- The user can select IT, HR or Finance.
- Alternatively, the user can enter another department, such as Marketing.
#### D. Multiselect Widget
- A Multiselect widget allows users to select multiple values from predefined choices.
- Syntax:
```
dbutils.widgets.multiselect(name, defaultValue, choices, label)
```
- Example:
```
dbutils.widgets.multiselect(
    "layers",
    "bronze",
    ["bronze", "silver", "gold"],
    "Select Layers"
)
```

## Other important Widget Functions
- Apart from creating and retrieving widgets, we have three useful functions.
1. get()
2. remove()
3. removeAll()

# Practical Example
```
# Create widgets
dbutils.widgets.text(
    "filename",
    "customers",
    "Enter File Name"
)

dbutils.widgets.dropdown(
    "layer",
    "bronze",
    ["bronze", "silver", "gold"],
    "Select Layer"
)

# Retrieve widget values
filename = dbutils.widgets.get("filename")
layer = dbutils.widgets.get("layer")

# Construct dynamic path
path = f"/Volumes/workspace/default/retail_data/{filename}.csv"

# Read data
df = spark.read.csv(
    path,
    header=True,
    inferSchema=True
)

# Display data
df.show()

print("Selected Layer:", layer)
```
