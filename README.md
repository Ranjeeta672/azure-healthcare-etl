# Azure Healthcare ETL & Analytics Platform

## 📌 Project Overview

This project is an end-to-end healthcare data engineering and analytics solution built on Microsoft Azure.

The solution integrates healthcare data from multiple sources, processes the data through a Bronze-Silver-Gold architecture, applies data cleansing, transformation, historical tracking and data quality logic using Azure Databricks and PySpark, and delivers curated Gold-layer datasets for healthcare analytics through Power BI.

The project was designed as a practical implementation rather than a direct replication of a tutorial. The architecture and implementation were adapted wherever required based on the available Azure and Databricks environment.

---

## 🎯 Business Objective

Healthcare organizations receive data from multiple systems and formats such as transactional databases, CSV files and external APIs.

The objective of this project is to build a scalable data pipeline that:

- Ingests healthcare data from multiple sources.
- Stores raw data in a centralized Azure Data Lake.
- Processes and standardizes healthcare datasets.
- Separates data processing into Bronze, Silver and Gold layers.
- Handles historical changes where required using SCD Type 2.
- Performs data quality and validation checks.
- Creates analytics-ready healthcare fact and dimension datasets.
- Provides curated data to Power BI for reporting and analysis.
- Uses GitHub for source-code version control.

---

# 🏗️ Architecture

```text
                    HEALTHCARE DATA SOURCES
                            │
             ┌──────────────┼──────────────┐
             │              │              │
         Azure SQL       CSV Files       APIs
             │              │              │
             └──────────────┼──────────────┘
                            │
                            ▼
                  Azure Data Factory
                            │
                            ▼
                     ADLS Gen2
                            │
                            ▼
                  ┌─────────────────┐
                  │  BRONZE LAYER   │
                  │ Parquet Files   │
                  └────────┬────────┘
                           │
                           ▼
                   Azure Databricks
                      + PySpark
                           │
                           ▼
                  ┌─────────────────┐
                  │  SILVER LAYER   │
                  │ Parquet Files   │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │   GOLD LAYER    │
                  │ Parquet +       │
                  │ Databricks      │
                  │ Tables          │
                  └────────┬────────┘
                           │
                           ▼
                    Unity Catalog
                           │
                           ▼
                   Databricks SQL
                           │
                           ▼
                       Power BI
                           │
                           ▼
                Healthcare Analytics
```

# 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Cloud Platform | Microsoft Azure |
| Orchestration | Azure Data Factory |
| Storage | Azure Data Lake Storage Gen2 |
| Processing | Azure Databricks |
| Programming | Python / PySpark |
| Data Format | Parquet |
| Curated Data | Gold-layer Databricks Tables |
| Data Governance / Catalog | Unity Catalog |
| Analytics | Power BI |
| Version Control | Git / GitHub |

# 📥 Data Sources

The project integrates healthcare information from multiple source types.

## 1. Azure SQL Database

Healthcare transactional data is sourced from an Azure SQL database.

Examples include:

- EMR-related data
- Patient information
- Encounter information
- Transactional healthcare data

## 2. CSV Files

Healthcare datasets available as CSV files are ingested from the landing zone and processed through the pipeline.

Examples include datasets related to:

- Claims
- CPT codes
- Healthcare reference information

## 3. APIs

External healthcare APIs are used for additional reference information.

Examples include:

- NPI information
- ICD information

## 🥉 Bronze Layer

The Bronze layer stores ingested data in its raw or minimally processed form.

### Key Characteristics

- Data is stored as **Parquet files** in ADLS Gen2.
- Source data is preserved for downstream processing.
- Data from SQL, CSV and API sources can be brought into the lake.
- The Bronze layer acts as the initial landing/staging layer.

---

## 🥈 Silver Layer

The Silver layer contains processed Parquet datasets created from the Bronze data.

Transformations performed in this stage include:

- Data cleansing
- Data standardization
- Data type handling
- Duplicate handling
- Null handling
- Business-rule-based transformations
- Data preparation for Gold-layer processing

The Silver layer primarily serves as the refined processing layer before the data is consumed by the Gold layer.

---

## 🥇 Gold Layer

The Gold layer contains curated, analytics-ready healthcare datasets.

The project uses **Parquet data along with Databricks-managed tables** for the Gold layer.

The Gold layer includes:

- Curated healthcare datasets
- Fact and dimension datasets
- Business-level transformations
- Aggregated datasets required for analytics
- Analytics-ready data for Power BI

The Gold layer is the primary serving layer for downstream analytics.

---

## 🔐 Unity Catalog

Unity Catalog was implemented for centralized data governance and table management within Azure Databricks.

The project uses Unity Catalog to:

- Manage Databricks tables
- Provide centralized metadata management
- Control access to data assets
- Organize curated Gold-layer datasets
- Provide governed access for downstream analytics

The implementation uses Unity Catalog instead of relying on DBFS mounting, as mounting was not suitable for the implemented Databricks environment.

## 🔄 Data Processing & Transformation

Azure Databricks and PySpark are used for data transformation and processing.

Key processing activities include:

- Reading Parquet datasets from ADLS Gen2
- Data cleansing and standardization
- Schema and datatype handling
- Null and duplicate handling
- Business-rule transformations
- Joining datasets
- Creating derived columns
- Historical data handling
- Creating curated Gold datasets

---

## 🔁 Historical Data Handling

Where applicable, historical changes are handled using **Slowly Changing Dimension (SCD) Type 2** logic.

The implementation maintains historical versions of records rather than simply overwriting previous values.

This enables:

- Historical tracking
- Effective-date-based analysis
- Current-record identification
- Preservation of previous attribute values

---

## 🔄 Azure Data Factory Pipeline

Azure Data Factory is used as the orchestration layer.

The pipeline is responsible for coordinating the movement and processing of healthcare data across the platform.

The overall flow is:
```text
Source Systems
      |
      v
Azure Data Factory
      |
      v
ADLS Gen2 - Bronze
      |
      v
Azure Databricks / PySpark
      |
      v
ADLS Gen2 - Silver
      |
      v
Azure Databricks
      |
      v
Gold Databricks Tables
```

## 📊 Power BI Analytics

Power BI is used as the final reporting and visualization layer.

The Power BI semantic model connects to the curated Gold-layer Databricks tables.

The report provides healthcare analytics across areas such as:

- Claims
- Encounters
- Transactions
- Patients
- Providers
- Departments
- Payers

The dashboard includes KPIs and visualizations designed to support healthcare data analysis and reporting.

### Power BI Capabilities Explored

- Data modeling
- Relationships
- Measures / DAX
- KPI cards
- Healthcare analytics visuals
- Report-level analysis
- Row-Level Security (RLS)
- Scheduled refresh
- Performance optimization

---

## 🔐 Row-Level Security

Row-Level Security was implemented and tested in Power BI using a user-access mapping approach.

A user access mapping associates users with specific departments.

### Example

```text
Email                DepartmentID
---------------------------------
user1@company.com    DEPT001
user2@company.com    DEPT002
user3@company.com    DEPT003
```

## 🔄 Power BI Scheduled Refresh

The Power BI semantic model was published to Power BI Service.

The Databricks cloud connection credentials were configured successfully, and scheduled refresh was enabled in Power BI Service.

The refresh configuration uses the appropriate India time zone:

```text
(UTC+05:30) Chennai, Kolkata, Mumbai, New Delhi
```

## 🚀 End-to-End Workflow
- Healthcare data is collected from Azure SQL, CSV files and external APIs.
- Azure Data Factory orchestrates the ingestion process.
- Raw data is stored in the Bronze layer of ADLS Gen2.
- Azure Databricks and PySpark process and cleanse the data.
- Refined datasets are stored in the Silver layer as Parquet files.
- Business transformations are applied to create curated Gold datasets.
- Gold-layer datasets are maintained as Parquet data and Databricks tables.
- Unity Catalog provides governed access to Databricks tables.
- Databricks SQL provides the SQL serving layer.
- Power BI connects to the curated data for healthcare analytics and reporting.

---

## 📌 Key Features
- End-to-end Azure healthcare data engineering pipeline
- Medallion architecture
- Azure Data Factory orchestration
- ADLS Gen2 data lake
- Azure Databricks and PySpark transformations
- Parquet-based data storage
- SCD Type 2 historical tracking where required
- Unity Catalog-based data governance
- Curated Gold-layer Databricks tables
- Power BI analytics and reporting
- Git/GitHub version control
