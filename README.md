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

