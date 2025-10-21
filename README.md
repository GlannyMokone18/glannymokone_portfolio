```markdown
# End-to-End Earthquake Data Engineering Pipeline with Microsoft Fabric

## Project Overview
# This project implements a complete data engineering pipeline using Microsoft Fabric's unified analytics platform.
# The solution follows medallion architecture principles to process earthquake data from raw API ingestion to Power BI visualization.
# Key focus areas include: data ingestion, transformation, orchestration, and business intelligence.

## Architecture & Data Flow
# The pipeline implements a three-layer medallion architecture for progressive data refinement:

# 1. BRONZE LAYER - Raw Data Ingestion
#    - Source: USGS Earthquake API (JSON format)
#    - Storage: Delta tables in OneLake
#    - Process: Incremental data loads preserving raw format

# 2. SILVER LAYER - Data Cleaning & Validation
#    - Input: Bronze layer Delta tables
#    - Processing: Data quality checks, schema enforcement, nested JSON parsing
#    - Output: Cleaned, validated datasets ready for analysis

# 3. GOLD LAYER - Business Semantics & Aggregation
#    - Input: Silver layer tables
#    - Processing: Business logic, aggregations, star schema modeling
#    - Output: Power BI-optimized datasets for reporting

# 4. VISUALIZATION LAYER - Power BI Dashboard
#    - Connection: Direct query to Gold layer tables
#    - Output: Interactive reports with maps, time series, and KPIs

## Technologies Used
# Primary Platform: Microsoft Fabric
# Data Engineering: Spark Engine with PySpark
# Orchestration: Data Factory Pipelines
# Storage: OneLake with Delta format
# Visualization: Power BI
# Programming: Python 3.x

## Repository Structure
# /
# ├── notebooks/               # Data processing notebooks
# │   ├── 01_bronze_processing.ipynb
# │   ├── 02_silver_processing.ipynb
# │   └── 03_gold_processing.ipynb
# ├── pipeline/                # Data Factory pipeline definitions
# │   └── earthquake_pipeline.json
# ├── powerbi/                 # Power BI assets and documentation
# │   └── earthquake_report.pbix
# └── documentation/           # Project documentation
#     └── data_dictionary.md

## Core Pipeline Notebooks

### 1. Bronze Layer Processing
# Purpose: Initial data ingestion from USGS API to raw storage
# Key Activities:
#   - API Connection: Configure USGS API parameters and authentication
#   - Data Extraction: Pull earthquake data in JSON format
#   - Incremental Load: Implement bronze-to-bronze append logic
#   - Raw Storage: Write to Delta tables preserving source structure
#   - Error Handling: API failure retries and logging

### 2. Silver Layer Processing  
# Purpose: Data cleaning, validation, and standardization
# Key Activities:
#   - Schema Validation: Enforce data types and constraints
#   - Data Quality: Null checks, range validation, duplicate detection
#   - JSON Parsing: Flatten nested structures and arrays
#   - Standardization: Consistent formatting and naming conventions
#   - Enrichment: Derived columns and calculated fields

### 3. Gold Layer Processing
# Purpose: Business-level aggregations and modeling
# Key Activities:
#   - Business Logic: Apply domain-specific calculations
#   - Aggregations: Daily counts, regional summaries, magnitude distributions
#   - Dimensional Modeling: Create fact and dimension tables
#   - Performance Optimization: Partitioning and indexing for Power BI
#   - Data Mart Preparation: Final dataset structuring

## Data Schema
# The processed dataset maintains the following core structure:

# TABLE: earthquake_events
# | Column            | Data Type  | Description                         |
# |-------------------|------------|-------------------------------------|
# | id                | STRING     | Unique event identifier            |
# | latitude          | DOUBLE     | Epicenter latitude coordinate      |
# | longitude         | DOUBLE     | Epicenter longitude coordinate     |
# | elevation         | DOUBLE     | Event elevation in meters          |
# | title             | STRING     | Descriptive event title            |
# | place_description | STRING     | Human-readable location description|
# | sig               | BIGINT     | Significance score                 |
# | mag               | DOUBLE     | Earthquake magnitude value         |
# | magType           | STRING     | Magnitude calculation method       |
# | time              | TIMESTAMP  | Event occurrence timestamp         |
# | updated           | TIMESTAMP  | Last update timestamp              |

# TABLE: earthquake_aggregations (Gold Layer)
# | Column            | Data Type  | Description                         |
# |-------------------|------------|-------------------------------------|
# | date_key          | DATE       | Date partition key                 |
# | region            | STRING     | Geographic region                  |
# | event_count       | INTEGER    | Number of events in period         |
# | avg_magnitude     | DOUBLE     | Average magnitude for period       |
# | max_magnitude     | DOUBLE     | Maximum magnitude for period       |

## Getting Started

### Prerequisites
# - Microsoft Fabric workspace with active capacity
# - Permissions: Fabric Administrator or Contributor role
# - Python 3.8+ with PySpark knowledge
# - Basic understanding of Power BI report development

### Installation & Execution

# STEP 1: Environment Setup
#   - Create new Fabric workspace in Azure portal
#   - Configure Lakehouse with proper permissions
#   - Set up Data Factory pipeline environment

# STEP 2: Repository Setup
git clone https://github.com/GlannyMokone18/Earthquake-End-to-End.git
cd Earthquake-End-to-End

# STEP 3: Notebook Deployment
#   - Upload all .ipynb files to Fabric Data Engineering workspace
#   - Configure Spark compute properties and dependencies
#   - Validate notebook connectivity to Lakehouse

# STEP 4: Pipeline Orchestration
#   - Create new Data Factory pipeline
#   - Add notebook activities in sequence: Bronze -> Silver -> Gold
#   - Configure pipeline parameters and variables
#   - Set up schedule trigger (recommended: daily execution)

# STEP 5: Power BI Development
#   - Connect Power BI Desktop to Gold layer tables
#   - Develop data model with proper relationships
#   - Create measures and calculations for KPIs
#   - Build interactive reports with maps and time series

# STEP 6: Monitoring & Maintenance
#   - Set up pipeline monitoring and alerting
#   - Configure error handling and retry policies
#   - Establish data quality monitoring dashboard

## Pipeline Orchestration
# The Data Factory pipeline coordinates the entire workflow:

# Pipeline: Earthquake_Data_Pipeline
# Activities:
#   - NotebookActivity_Bronze: Executes bronze layer processing
#   - NotebookActivity_Silver: Executes after bronze completion
#   - NotebookActivity_Gold: Executes after silver completion
#   - ValidationActivity: Data quality checks between layers

# Triggers:
#   - Schedule: Daily execution at 02:00 UTC
#   - Manual: On-demand execution capability

## Power BI Dashboard Features
# The final dashboard provides:
#   - Global earthquake distribution map
#   - Time series analysis of seismic activity
#   - Magnitude distribution charts
#   - Regional comparison analytics
#   - Significant event alerts and details

## Monitoring & Maintenance
# Key monitoring aspects:
#   - Pipeline execution success rates
#   - Data volume trends and anomalies
#   - API response times and error rates
#   - Data freshness indicators
#   - Resource utilization and cost monitoring

## Troubleshooting
# Common issues and solutions:
#   - API Rate Limiting: Implement exponential backoff retry logic
#   - Schema Evolution: Use Delta Lake schema evolution features
#   - Memory Issues: Optimize Spark configurations and partitioning
#   - Authentication: Validate Fabric workspace permissions

## References
# - USGS Earthquake API: https://earthquake.usgs.gov/fdsnws/event/1/
# - Microsoft Fabric Docs: https://learn.microsoft.com/en-us/fabric/
# - Delta Lake Documentation: https://docs.delta.io/latest/index.html

# Project Maintainer: Glanny Mokone
# Last Updated: 2024
# License: MIT
