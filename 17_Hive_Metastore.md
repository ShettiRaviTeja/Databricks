# Azure Service Principal
## Why do we need a Service Principal?
- Suppose you have:
    - Azure Databricks workspace.
    - Azure Data Lake Storage Gen2 account.
    - A container containing your retail datasets.
- Your Databricks cluster needs permission to access files in ADLS Gen2.
- For example, you want to execute:
```
df = spark.read.csv(
    "abfss://raw@stretaildataplatform.dfs.core.windows.net/customers.csv"
)
```
- But how does Databricks authenticate itself with Azure?
- Azure needs to identify who is requesting access to the storage account.
- One way to achieve this is through a Service Principal.

## What is a Service Principal?
- A Service Principal is an identity created in Microsoft Entra ID (formerly Azure Active Directory) for an application or service.
- In simple words, it acts like a user account for an application rather than a human being.
- Service Principal = Application identity.
- Client ID = Application identifier.
- Client Secret = Application password.
- Azure IAM role = Permission to access resources.

## How to create a Service Principal in Azure
- Using App Registration.
  1. Open Azure Portal
  2. Create an App Registration
  3. Collect the details (Application ID(client), Directory ID(tenant))
     - Application ID uniquely identifies your application.
     - Directory ID identifies your Microsoft Entra tenant.
     - You need both values to authenticate your application.
  4. Generate a Client Secret
     - Navigate to: Certificates & Secrets -> Client Secrets -> New client secret
     - Provide a description and expiration period.
     - Click Add.
     - Azure generates a client secret.
     - You will receive: Secret Value and Secret ID
     - Important:The Secret Value is the actual password used for authentication. Copy and securely         store it because Azure will not display the complete value again.
  - Now you have three important values:
      - Tenant ID
      - Client ID
      - Client Secret
  - These are used by Databricks to authenticate with Azure.

# Azure Certificates and Secrets
- When an application wants to authenticate with Azure, it needs to prove its identity.
- Azure supports different authentication methods.
- Two important methods are:
  1. Client Secret
  2. Certificate-based authentication

## 1. Client Secret
- A Client Secret is similar to an application password.
- For example:
  ```
  Client ID     = Application identifier
  Tenant ID     = Directory identifier
  Client Secret = Application password
  ```
  - Databricks uses these credentials to request an access token from Microsoft Entra ID.
  - That access token is then used to access Azure resources.
### How does authentication work?
```
       DATABRICKS
           |
           |
   Tenant ID + Client ID
      + Client Secret
           |
           v
    MICROSOFT ENTRA ID
           |
     Validates identity
           |
           v
      ACCESS TOKEN
           |
           v
     AZURE STORAGE
           |
     Checks permissions
           |
           v
      ACCESS GRANTED
```
- Microsoft Entra ID authenticates the Service Principal. Azure RBAC determines what it can access.

## 2. Certificate-based authentication
- Instead of using a client secret, we can authenticate using a certificate.
- A certificate-based authentication setup generally involves:
    - Private key.
    - Public certificate.
- The private key is securely maintained by the application.
- The public certificate is registered with the App Registration in Azure.
- During authentication:
    1. The application uses its private key to create a signed authentication assertion.
    2. Microsoft Entra ID validates the assertion using the registered public certificate.
    3. If valid, Entra ID issues an access token.

# Access Control (IAM)
- Now we have created the Service Principal.
- But does it automatically have permission to access our storage account? No.
- Creating a Service Principal only creates an identity. We must separately assign permissions.
- This is where Azure IAM comes into the picture.

## What is IAM?
- IAM stands for Identity and Access Management.
- It controls who can access Azure resources and what operations they can perform.
- In Azure, we use Role-Based Access Control (Azure RBAC) to assign permissions.
- For example, we can assign roles to:
    - Users.
    - Groups.
    - Service Principals.
    - Managed Identities.

# Storage Blob Data Contributor
- Storage Blob Data Contributor is a built-in Azure role that provides permissions to read, write, and delete blob data.
- If you assign Storage Blob Data Contributor to your Service Principal at the appropriate scope, it can perform operations such as:
    - Read files.
    - Upload files.
    - Create directories.
    - Modify data.
    - Delete files.
- This is useful when Databricks needs read and write access to ADLS Gen2.
