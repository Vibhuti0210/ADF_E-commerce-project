# E-Commerce Orders – Batch ETL Pipeline

## 1. Project Overview

The E-Commerce Orders Batch ETL Pipeline is a data engineering project that automates the extraction, transformation, and loading of e-commerce order data.

The project uses three source datasets — Orders, Customers, and Payments — to create a consistent and structured dataset for business analysis.

Python is used for data profiling and transformation, Azure Blob Storage is used to store raw and processed files, Azure Data Factory (ADF) is used to orchestrate batch data ingestion, and Azure SQL Database is used to store the final data.

## 2. Project Objectives

- Read and profile Orders, Customers, and Payments CSV files.
- Identify missing values, duplicate records, and invalid data.
- Clean and standardise dates and status values.
- Validate customer IDs, order IDs, and transaction amounts.
- Join related datasets without duplicating order records.
- Load processed data into Azure SQL Database.
- Maintain an ETL audit table to track execution details.
- Generate SQL queries for business analysis.

## 3. Tools and Technologies

- Python: Data profiling and transformation
- Pandas: Data cleaning and manipulation
- Jupyter Notebook: Python development
- Azure Blob Storage: Raw and processed file storage
- Azure Data Factory: Batch ETL orchestration and data loading
- Azure SQL Database: Structured data storage
- SQL Server Management Studio (SSMS): Database management and SQL queries

## 4. Source Datasets

The project uses three CSV files:

**orders.csv**

- Contains order IDs, customer IDs, order dates, order statuses, and order amounts.
- Total records: 60.
- Total columns: 5.

**customers.csv**

- Contains customer IDs, customer names, regions, and signup dates.
- Total records: 25.
- Total columns: 4.

**payments.csv**

- Contains payment IDs, order IDs, payment amounts, and payment statuses.
- Total records: 54.
- Total columns: 4.

The three source datasets contain 139 records and 13 columns in total.

## 5. Data Profiling and Transformation

Data profiling was performed using Python and Pandas in Jupyter Notebook.

The following activities were completed:

- Checked dataset dimensions and column information.
- Analysed data types and descriptive statistics.
- Checked null values and duplicate records.
- Validated primary IDs and foreign key references.
- Checked negative and zero transaction amounts.
- Validated date formats.
- Standardised date and status formats.
- Joined Orders with Customers and Payments.
- Retained orders without payment records using a left join.
- Created rejected-record datasets with rejection reasons.
- The profiling identified no invalid IDs, null values, duplicate records, or invalid transaction amounts in the supplied source datasets.
- Six orders had no corresponding payment records. These orders were retained and marked as NO PAYMENT RECORD.

