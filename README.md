 # End-to-End Earthquake Data Engineering Pipeline with Microsoft Fabric

## Project Overview
This project implements a complete data engineering pipeline using Microsoft Fabric's unified analytics platform. The solution follows medallion architecture principles to process earthquake data from raw API ingestion to Power BI visualization.

## Architecture & Data Flow
The pipeline implements a three-layer medallion architecture for progressive data refinement:

1. Bronze Layer - Raw Data Ingestion
   - Source: USGS Earthquake API (JSON format)
   - Storage: Delta tables in OneLake
   - Process: Incremental data loads preserving raw format

2. Silver Layer - Data Cleaning & Validation
   - Input: Bronze layer Delta tables
   - Processing: Data quality checks, schema enforcement, nested JSON parsing
   - Output: Cleaned, validated datasets ready for analysis

3. Gold Layer - Business Semantics & Aggregation
   - Input: Silver layer tables
   - Processing: Business logic, aggregations, star schema modeling
   - Output: Power BI-optimized datasets for reporting

4. Visualization Layer - Power BI Dashboard
   - Connection: Direct query to Gold layer tables
   - Output: Interactive reports with maps, time series, and KPIs

## Technologies Used
- Primary Platform: Microsoft Fabric
- Data Engineering: Spark Engine with PySpark
- Orchestration: Data Factory Pipelines
- Storage: OneLake with Delta format
- Visualization: Power BI
- Programming: Python 3.x

## Core Pipeline Notebooks

### 1. Bronze Layer Processing
Purpose: Initial data ingestion from USGS API to raw storage

Key Activities:
- API Connection: Configure USGS API parameters
- Data Extraction: Pull earthquake data in JSON format
- Incremental Load: Implement bronze-to-bronze append logic
- Raw Storage: Write to Delta tables preserving source structure
- Error Handling: API failure retries and logging

### 2. Silver Layer Processing
Purpose: Data cleaning, validation, and standardization

Key Activities:
- Schema Validation: Enforce data types and constraints
- Data Quality: Null checks, range validation, duplicate detection
- JSON Parsing: Flatten nested structures and arrays
- Standardization: Consistent formatting and naming conventions

### 3. Gold Layer Processing
Purpose: Business-level aggregations and modeling

Key Activities:
- Business Logic: Apply domain-specific calculations
- Aggregations: Daily counts, regional summaries, magnitude distributions
- Dimensional Modeling: Create fact and dimension tables
- Performance Optimization: Partitioning for Power BI

## Data Schema

TABLE: earthquake_events
| Column            | Data Type  | Description                         |
|-------------------|------------|-------------------------------------|
| id                | STRING     | Unique event identifier            |
| latitude          | DOUBLE     | Epicenter latitude coordinate      |
| longitude         | DOUBLE     | Epicenter longitude coordinate     |
| elevation         | DOUBLE     | Event elevation in meters          |
| title             | STRING     | Descriptive event title            |
| place_description | STRING     | Human-readable location description|
| sig               | BIGINT     | Significance score                 |
| mag               | DOUBLE     | Earthquake magnitude value         |
| magType           | STRING     | Magnitude calculation method       |
| time              | TIMESTAMP  | Event occurrence timestamp         |
| updated           | TIMESTAMP  | Last update timestamp              |

TABLE: earthquake_aggregations (Gold Layer)
| Column            | Data Type  | Description                         |
|-------------------|------------|-------------------------------------|
| date_key          | DATE       | Date partition key                 |
| region            | STRING     | Geographic region                  |
| event_count       | INTEGER    | Number of events in period         |
| avg_magnitude     | DOUBLE     | Average magnitude for period       |
| max_magnitude     | DOUBLE     | Maximum magnitude for period       |

## Getting Started

### Prerequisites
- Microsoft Fabric workspace with active capacity
- Permissions: Fabric Administrator or Contributor role
- Basic understanding of PySpark and Power BI

### Installation & Execution

1. Environment Setup
   - Create new Fabric workspace in Azure portal
   - Configure Lakehouse with proper permissions

2. Repository Setup
   
git clone https://github.com/GlannyMokone18/Earthquake-End-to-End.git
cd Earthquake-End-to-End
