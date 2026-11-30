# E-Commerce Orders — Batch ETL Pipeline

## Project Overview

The **E-Commerce Orders Batch ETL Pipeline** is an end-to-end data engineering and analytics project. It focuses on extracting, cleaning, transforming, storing, and analysing e-commerce order data using Python, Microsoft Azure, SQL, and Power BI.

The project uses three source CSV files: Orders, Customers, and Payments. Python is used for data profiling and transformation, Azure Blob Storage stores raw and processed datasets, Azure Data Factory (ADF) handles batch data ingestion, and Azure SQL Database stores the final data warehouse tables. Power BI is used to create interactive reports for analysing order performance, customer activity, and payment status.

## Objectives

- Perform data profiling and identify data quality issues.
- Clean and standardise datasets using Python.
- Combine order, customer, and payment information without duplicating orders.
- Store raw and processed datasets in Azure Blob Storage.
- Build dimension and fact tables in Azure SQL Database.
- Automate batch data loading using Azure Data Factory.
- Maintain an ETL audit table to track data loading.
- Validate data using SQL queries.
- Develop interactive Power BI dashboards.

## Tools and Technologies

- **Python:** Used for data profiling, cleaning, and transformation.
- **Pandas:** Used for data manipulation and processing.
- **Jupyter Notebook:** Used to develop and execute the Python ETL workflow.
- **Azure Storage Account:** Used to store raw and processed CSV files.
- **Azure Data Factory (ADF):** Used for batch data ingestion and pipeline orchestration.
- **Azure SQL Database:** Used to store dimension, fact, and audit tables.
- **SQL Server Management Studio (SSMS):** Used for database management, SQL queries, and data validation.
- **Power BI:** Used for data modelling, DAX measures, and interactive dashboards.

## Project Architecture

The project follows a batch ETL architecture combining Python, Azure Blob Storage, Azure Data Factory, and Azure SQL Database.

1. **Source Data:** The project starts with three CSV files: `orders.csv`, `customers.csv`, and `payments.csv`.
2. **Python:** Performs data profiling, cleaning, validation, and transformation.
3. **Raw Layer:** Stores the original CSV files in Azure Blob Storage.
4. **Processed Layer:** Stores cleaned and transformed datasets, rejected-record files, the date dimension, and ETL run summary.
5. **Azure Data Factory:** Uses Copy Data activities to load processed datasets from Blob Storage into Azure SQL Database.
6. **Azure SQL Database:** Stores the dimension tables, fact tables, and ETL audit table.
7. **SQL:** Performs data validation and analytical queries.
8. **Power BI:** Connects to Azure SQL Database and presents the results through interactive dashboards.

## Data Warehouse Design

The database follows a dimensional modelling approach with dimension and fact tables.

### Dimension Tables

- `dim_Customer` — Stores customer details and region information.
- `dim_Date` — Stores calendar details such as day, month, quarter, and year.

### Fact Tables

- `fact_Orders` — Stores order details, customer references, order dates, status, and order amounts.
- `fact_Payments` — Stores payment details, order references, payment amounts, and payment statuses.

### Audit Table

- `etl_Audit` — Stores ETL run dates, dataset names, input row counts, loaded row counts, and rejected row counts.

The dimension and fact tables are connected using primary and foreign keys to support reporting and analysis.

## Python ETL Process

The Python ETL workflow was implemented in `01_Source_Profiling.ipynb`.

### Extract
- Read the three source CSV files using Pandas.
- Inspected dataset dimensions, columns, and data types.

### Transform
- Checked null values, duplicates, invalid IDs, amounts, and dates.
- Standardised date formats and status values.
- Joined orders with customer information.
- Joined payment information without multiplying order records.
- Identified and separated rejected records.
- Retained orders without payment records using `NO PAYMENT RECORD`.

### Load
Generated the following output files:

- `processed_orders.csv`
- `processed_customers.csv`
- `processed_payments.csv`
- `rejected_orders.csv`
- `rejected_payments.csv`
- `etl_run_summary.csv`
- `dim_date.csv`

## Azure Data Factory Pipeline

An Azure Data Factory instance named `ADF_ECommerce_Project` was created.

The pipeline `PL_ECommerce_Batch_Ingestion` contains five Copy Data activities:

- `Copy_Customers`
- `Copy_Date`
- `Copy_Orders`
- `Copy_Payments`
- `Copy_ETL_Audit`

The pipeline uses dependencies to ensure that customer and date dimensions are loaded before orders, payments are loaded after orders, and the audit summary is loaded after payment processing.

The pipeline was validated, published, and successfully executed using the Debug option.

## SQL Analytical Queries

SQL queries were executed in SSMS to analyse the processed data.

The following analyses were completed:

- **Order Status Counts:** Counts orders grouped by their status.
- **Daily Order Value:** Calculates the total order value for each date.
- **Unpaid Orders:** Identifies orders with pending, failed, or missing payment records.
- **Customer Order Totals:** Calculates the number and total value of orders placed by each customer.

## Power BI Reports

The project includes three interactive report pages connected to Azure SQL Database.

### 1. E-Commerce Overview

**KPI Cards**
- Total Order Value
- Total Orders
- Total Customers
- Total Payment Amount
- Orders Without Payment

**Visuals**
- Orders by Status
- Daily Order Value
- Order Value by Region

**Slicers**
- Order Date
- Region
- Order Status

### 2. Order Analysis

**KPI Cards**
- Delivered Orders
- Cancelled Orders
- Average Order Value

**Visuals**
- Order Status by Region
- Orders by Month
- Order Value by Status
- Order Details

**Slicers**
- Order Date
- Order Status
- Region

### 3. Customer & Payment Analysis

**KPI Cards**
- Customers with Orders
- Paid Payment Amount
- Pending Payment Amount

**Visuals**
- Customer Count by Region
- Top 10 Customers by Order Value
- Payment Amount by Status
- Payment Details

**Slicers**
- Region
- Payment Status
- Order Date

DAX measures were created for revenue, orders, customers, payment amounts, order status analysis, and customer analysis.

## Key Results

- **Total Source Records:** 139
- **Customers Processed:** 25
- **Orders Processed:** 60
- **Payments Processed:** 54
- **Date Dimension Records:** 55
- **Rejected Orders:** 0
- **Rejected Payments:** 0
- **Orders Without Payment Records:** 6

All five Azure SQL tables were successfully populated through the ADF pipeline.

## Project Deliverables

- Python ETL notebook for data profiling and transformation.
- Processed customer, order, and payment datasets.
- Rejected-record CSV files.
- ETL run summary.
- Date dimension CSV.
- Azure Blob Storage raw and processed data.
- Azure Data Factory pipeline with five Copy Data activities.
- Azure SQL database with dimension, fact, and audit tables.
- SQL scripts for table creation, validation, and analytical queries.
- Power BI report containing three interactive pages.
- Project README and supporting documentation.

## Project Folder Structure

```text
PROJECT-E-COM ORDERS/
│
├── Source_Profiling.ipynb
│
├── orders.csv
├── customers.csv
├── payments.csv
│
├── processed/
│   ├── processed_orders.csv
│   ├── processed_customers.csv
│   ├── processed_payments.csv
│   ├── rejected_orders.csv
│   ├── rejected_payments.csv
│   └── etl_run_summary.csv
│
└── README.md
```

*Note: The `dim_date.csv` file is also generated by the notebook and uploaded to the Azure Blob Storage processed folder. Add SQL scripts, Power BI files, and screenshots to the repository if they are maintained in separate folders.*

## Key Learning Outcomes

- Hands-on experience with Python and Pandas for data profiling and ETL.
- Understanding data validation, cleaning, and transformation.
- Practical experience with Azure Blob Storage.
- Building and executing batch pipelines using Azure Data Factory.
- Creating dimension, fact, and audit tables in Azure SQL Database.
- Writing SQL queries for data validation and business analysis.
- Developing Power BI data models, DAX measures, and interactive dashboards.
- Understanding an end-to-end batch data engineering workflow.

## Author

**Vibhuti Goyal**

Aspiring Data Engineer | Python | SQL | Power BI | Azure
