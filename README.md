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

🔄 End-to-End Data Flow
Source Systems
      ↓
Azure Data Factory / Databricks
      ↓
ADLS Gen2
      ↓
Bronze Parquet
      ↓
Databricks + PySpark
      ↓
Silver Parquet
      ↓
Databricks Transformations
      ↓
Gold Parquet
      ↓
Gold Tables registered through Unity Catalog
      ↓
Databricks SQL
      ↓
Power BI Semantic Model
      ↓
Healthcare Analytics Dashboard

🛠️ Technology Stack
CategoryTechnologyCloud PlatformMicrosoft AzureOrchestrationAzure Data FactoryStorageAzure Data Lake Storage Gen2ProcessingAzure DatabricksProgrammingPython / PySparkData FormatParquetCurated DataGold-layer Databricks TablesData Governance / CatalogUnity CatalogAnalyticsPower BIVersion ControlGit / GitHub
📥 Data Sources
The project integrates healthcare information from multiple source types.

1. Azure SQL Database
Healthcare transactional data is sourced from an Azure SQL database.
Examples include:


EMR-related data

Patient information

Encounter information

Transactional healthcare data
2. CSV Files
Healthcare datasets available as CSV files are ingested from the landing zone and processed through the pipeline.
Examples include datasets related to:


Claims

CPT codes

Healthcare reference information
3. APIs
External healthcare APIs are used for additional reference information.
Examples include:


NPI information

ICD information
🥉 Bronze Layer
The Bronze layer stores ingested data in its raw or minimally processed form.

Key characteristics

Data is stored as Parquet files in ADLS Gen2.

Source data is preserved for downstream processing.

Data from SQL, CSV and API sources can be brought into the lake.

The Bronze layer acts as the initial landing/staging layer.
🥈 Silver Layer
The Silver layer contains processed Parquet datasets created from the Bronze data.
Transformations performed in this stage include:


Data cleansing

Data standardization

Data type handling

Duplicate handling

Null handling

Business-rule-based transformations

Data preparation for Gold-layer processing
Important implementation detail
In this project, Silver data is stored as Parquet files.
We did not create Databricks/Unity Catalog tables for the Silver layer.
The Silver layer serves as an intermediate processed data layer before the final Gold transformations.
🥇 Gold Layer
The Gold layer contains curated, analytics-ready healthcare datasets.
The Gold layer consists of:


Curated Parquet data

Databricks tables created for downstream consumption
The Databricks tables are registered through Unity Catalog and provide the structured interface used by Power BI.

Why Gold tables were created
Power BI consumes the curated Gold datasets through Databricks SQL.
Therefore, the Gold layer provides the final structured interface between the data engineering layer and the analytics/reporting layer.
⭐ Gold Data Model
The Gold layer follows a dimensional modeling approach using fact and dimension datasets.

Dimension Tables
The project includes dimensions such as:

Dim_Patient
dim_provider
dim_department
dim_payor
dim_cpt
dim_icd
dim_date
Fact Tables
The project includes healthcare business facts such as:

fact_claim
fact_encounter
fact_transaction
These datasets provide the foundation for Power BI analytics.
🔁 SCD Type 2
Slowly Changing Dimension Type 2 logic is implemented where historical tracking is required.
The approach allows changes to dimension records to be tracked over time rather than simply overwriting previous values.
The implementation uses:


Record comparison

Hash-based change detection where applicable

Delta merge logic during transformation

Current/previous record handling

Historical record preservation
This enables the Gold layer to maintain historical versions of changing dimension records.
⚙️ Azure Data Factory
Azure Data Factory is used as the orchestration layer.
ADF is responsible for coordinating data movement and pipeline execution between source systems and the Azure Data Lake.
The repository contains ADF-related components such as:

dataset/
factory/
linkedService/
pipeline/

The project uses ADF for structured pipeline orchestration while Databricks handles the transformation-heavy processing.
🔥 Azure Databricks & PySpark
Azure Databricks is used as the primary data processing environment.
PySpark is used for:


Reading Parquet datasets

Data cleansing

Data transformation

Joins

Deduplication

Data standardization

Dimension processing

Fact-table generation

Historical data handling

Gold-layer preparation
Databricks also contains the project notebooks used to implement the transformation logic.
🗂️ Unity Catalog
Unity Catalog is used to manage the Databricks table layer.
In this project, Unity Catalog provides the structured table interface for the Gold layer.
The implementation uses:

ADLS Gen2
    ↓
Gold Parquet Data
    ↓
Databricks Gold Tables
    ↓
Unity Catalog
    ↓
Databricks SQL
    ↓
Power BI

This approach was used instead of relying on DBFS mounting for the project environment.
📊 Power BI Analytics
Power BI is used as the final reporting and visualization layer.
The Power BI semantic model connects to the curated Gold-layer Databricks tables.
The report provides healthcare analytics across areas such as:


Claims

Encounters

Transactions

Patients

Providers

Departments

Payers
The dashboard includes KPIs and visualizations designed to support healthcare data analysis and reporting.

Power BI capabilities explored

Data modeling

Relationships

Measures / DAX

KPI cards

Healthcare analytics visuals

Report-level analysis

Row-Level Security (RLS)

Scheduled refresh

Performance optimization
🔐 Row-Level Security
Row-Level Security was implemented and tested in Power BI using a user-access mapping approach.
A user access mapping associates users with specific departments.
Example:

Email                DepartmentID
---------------------------------
user1@company.com    DEPT001
user2@company.com    DEPT002
user3@company.com    DEPT003

The RLS implementation allows users to see only the data associated with their permitted department.
The security behavior was tested in Power BI to verify that department-level filtering works correctly.
🔄 Power BI Scheduled Refresh
The Power BI semantic model was published to Power BI Service.
The Databricks cloud connection credentials were configured successfully, and scheduled refresh was enabled in Power BI Service.
The refresh configuration uses the appropriate India time zone:

(UTC+05:30) Chennai, Kolkata, Mumbai, New Delhi


The refresh schedule is configured in Power BI Service, allowing the semantic model to retrieve updated data from the Databricks Gold layer.
🚀 Performance Optimization
Performance optimization concepts were explored during the project, particularly around:


Efficient joins

Reducing unnecessary data movement

Partitioning considerations

Data skewness

Broadcast joins

Repartitioning

Avoiding unnecessary transformations

Optimizing Power BI data models
These techniques were evaluated based on the transformation and reporting requirements rather than being applied indiscriminately.
🧪 Data Quality & Validation
Data quality checks were considered throughout the pipeline.
Examples include:


Duplicate detection

Null handling

Data type validation

Record-count validation

Source-to-target validation

Key consistency

Transformation validation
These checks help ensure that data moving from ingestion through the curated Gold layer remains reliable for reporting.
🔀 Git & GitHub Version Control
The project is maintained using Git and GitHub.
Databricks Git integration was used to version-control the transformation notebooks.
The project followed a safe Git workflow when updating the Databricks implementation:

Databricks Changes
       ↓
Feature Branch
       ↓
Commit & Push
       ↓
Pull Request
       ↓
Review / Conflict Check
       ↓
Merge into main

The Power BI report is also maintained in the GitHub repository.
📁 Repository Structure
azure-healthcare-etl/
│
├── API extracts/
│
├── Bronze/
│
├── Gold/
│
├── PowerBI/
│   └── healthcare_etl.pbix
│
├── Setup/
│
├── dataset/
│
├── factory/
│
├── linkedService/
│
├── pipeline/
│
├── silver/
│
└── publish_config.json

🔗 End-to-End Pipeline Summary
The complete solution can be summarized as:

Azure SQL
CSV Files
APIs
   │
   ▼
Azure Data Factory
   │
   ▼
ADLS Gen2
   │
   ▼
Bronze - Parquet
   │
   ▼
Azure Databricks + PySpark
   │
   ▼
Silver - Parquet
   │
   ▼
Gold Transformations
   │
   ├── Dimension Tables
   └── Fact Tables
   │
   ▼
Gold Parquet + Databricks Tables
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

📈 Project Outcomes
The project demonstrates an end-to-end implementation of a modern Azure data engineering workflow covering:


Multi-source healthcare data ingestion

Cloud-based data lake architecture

Medallion-style data processing

PySpark-based transformations

Dimensional data modeling

SCD Type 2 historical tracking

Data quality validation

Unity Catalog-based Gold tables

Power BI analytics

Row-Level Security

Scheduled semantic-model refresh

Git/GitHub version control
📚 Key Learning Areas
Through this project, the following areas were explored and implemented:


Azure Data Factory

ADLS Gen2

Azure Databricks

PySpark

Parquet

Dimensional Modeling

Fact and Dimension Design

SCD Type 2

Unity Catalog

Databricks SQL

Power BI

DAX

Row-Level Security

Scheduled Refresh

Git & GitHub

### This is the **README content** I'd use as our base.

One thing I deliberately did **not** include: **Machine Learning / claim prediction**, because you confirmed we didn't implement ML.

Also, I kept the Silver/Gold distinction exactly as you clarified:

**Bronze → Parquet**  
**Silver → Parquet only**  
**Gold → Parquet + Databricks tables → Unity Catalog → Power BI**

Next, we should **put this into `README.md` in GitHub** and then add the architecture diagram/screenshots afterward.
