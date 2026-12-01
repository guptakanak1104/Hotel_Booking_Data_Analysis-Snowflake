# Hotel Booking Data Analysis 

## Project Overview

This project focuses on analyzing hotel booking data using Snowflake SQL. It involves loading raw hotel booking data, performing data cleaning and validation, transforming datasets, and preparing structured data for analysis and visualization.

The project follows a Bronze, Silver, and Gold layered architecture to organize data at different stages of processing, ensuring data quality and consistency before using it for reporting and analysis.

An interactive dashboard is also developed using Snowflake Snowsight to explore and present insights from the processed hotel booking data.

## Project Objectives

- Load raw hotel booking CSV files into Snowflake.
- Organize data using Bronze, Silver, and Gold layers.
- Clean and transform raw datasets using SQL.
- Identify and handle missing and inconsistent values.
- Validate email formats, pricing, booking dates, and booking statuses.
- Prepare structured datasets for analytical purposes.
- Create interactive dashboards using Snowflake Snowsight.

## Tech Stack

- **Cloud Data Platform:** Snowflake
- **Query Language:** SQL
- **Data Visualization:** Snowflake Snowsight
- **Data Loading:** CSV, Snowflake Stages, COPY INTO
- **Data Architecture:** Medallion Architecture (Bronze, Silver, Gold)

## Project Workflow

### 1. Data Loading
- Loaded raw hotel booking CSV files into Snowflake.
- Created stages for handling file ingestion.
- Used COPY INTO to load data into Snowflake tables.

### 2. Data Cleaning & Validation
Performed data quality checks to identify and handle:
- Missing values.
- Invalid email addresses.
- Negative or invalid pricing.
- Incorrect booking date ranges.
- Inconsistent booking status values and spelling errors.
- Corrupted and inconsistent fields.

### 3. Data Transformation
- Performed end-to-end transformations using Snowflake SQL.
- Organized processed data into Bronze, Silver, and Gold layers.
- Created structured datasets suitable for reporting and analysis.

### 4. Dashboard Development
- Developed an interactive dashboard using Snowflake Snowsight.
- Used processed datasets to present hotel booking information.
- Enabled data exploration through visual reporting.

## Key Skills Demonstrated

- SQL querying and data transformation.
- Data cleaning and preprocessing.
- Data validation and quality checks.
- Data loading and staging.
- Data organization using Medallion Architecture.
- Dashboard development and data visualization.
- Working with cloud-based data platforms.

