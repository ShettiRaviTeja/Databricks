# AI/BI Dashboards
- An AI/BI Dashboard is a Databricks feature used to visualize data, monitor business metrics, and generate insights through interactive charts, tables, and filters.
- It helps business users understand data without writing SQL or PySpark queries themselves.

## How does it work in a Data Engineering project?
- The flow is:
1. CRM and ERP systems generate source data.
2. ADF or Auto Loader ingests data into ADLS Gen2.
3. Databricks processes data using PySpark.
4. Processed data is stored in Delta tables.
5. Gold tables contain business-ready data.
6. SQL Warehouse queries the Gold tables.
7. AI/BI Dashboards visualize the results.
- Important: Dashboards generally consume Gold-layer tables or views rather than raw Bronze data.

## Main components of AI/BI Dashboards
- There are two major areas:
### A. Data Tab
- This is where we define datasets.
- A dataset represents the data that powers dashboard visualizations.
- You can create datasets using:
    - Unity Catalog tables.
    - Unity Catalog views.
    - Metric views.
    - Custom SQL queries.
### B. Canvas Tab
- This is where we create the actual dashboard.
- It supports different widgets:
    - Visualization : Charts and graphs
    - Filter : Filter dashboard data
    - Text : Add headings and descriptions
    - Image : Add logos or images
- You can also organize dashboards into multiple pages.

## Types of visualizations
- Some commonly used visualizations:
  1. Bar chart : Compare sales by city
  2. Line chart : Monthly revenue trends
  3. Pie chart : Sales distribution by category
  4. Table : Display detailed order information
  5. Counter/KPI : Total revenue, total orders
  6. Histogram : Understand data distribution
  7. Map : Visualize sales geographically
  8. Funnel : Analyze conversion stages

## Filters in AI/BI Dashboards
- Filters allow users to interact with dashboards.
- Databricks supports three important filter scopes.
### 1. Global Filter
- Applies to visualizations across all dashboard pages.
- Example: Select 2026 to filter all pages to 2026 data.
### 2. Page-level filter
- Applies only to visualizations on a particular page.
- Example: Filter only the sales analysis page by city.
### 3. Widget-level filter
- Applies only to a particular visualization.
- Example: Show only electronics in one chart without changing other charts.
- Databricks also supports cross-filtering and drill-through for interactive analysis.

## When a dashboard needs data:
1. The dashboard submits its dataset query.
2. SQL Warehouse executes the SQL query.
3. It accesses the underlying Delta tables through Unity Catalog.
4. Query results are returned to the dashboard.
5. The dashboard renders visualizations.

## Draft vs Published Dashboard
- Draft dashboard
    - Used to create and edit dashboards.
    - Changes are automatically saved.
    - Changes are not visible to dashboard viewers.
- Published dashboard
    - Represents the version made available to viewers.
    - Viewers see the latest published version.
    - Editing the draft does not automatically change the published version.
- You must publish again to make your latest changes available.
