# NYC Taxi Data Engineering Pipeline using Azure Databricks

## Overview

This project demonstrates the design and implementation of an end-to-end cloud-based data engineering pipeline using Azure Data Factory, Azure Data Lake Storage Gen2, Azure Databricks, Delta Lake, and Power BI.

The pipeline ingests NYC Taxi trip data from public APIs and reference datasets, stores raw data in a cloud data lake, transforms it through a Medallion Architecture (Bronze, Silver, Gold), and delivers analytics-ready datasets for reporting and business intelligence.

---

## Architecture

![Architecture](images/architecture.png)

### Data Flow

1. Extract NYC Taxi trip data from public APIs.
2. Load raw datasets into Azure Data Lake Storage Gen2 (Bronze Layer).
3. Transform and cleanse data using Azure Databricks and PySpark (Silver Layer).
4. Create curated business-ready datasets (Gold Layer).
5. Connect Power BI for reporting and visualization.

---

## Tech Stack

| Category            | Technologies                 |
| ------------------- | ---------------------------- |
| Programming         | Python, SQL                  |
| Big Data Processing | Apache Spark, PySpark        |
| Cloud Platform      | Microsoft Azure              |
| Data Storage        | Azure Data Lake Storage Gen2 |
| Data Engineering    | Azure Data Factory           |
| Data Processing     | Azure Databricks             |
| Data Format         | Parquet                      |
| Data Lakehouse      | Delta Lake                   |
| Reporting           | Power BI                     |

---

## Project Architecture

### Bronze Layer

Raw ingestion layer containing:

* NYC Taxi API data
* Taxi Zone Lookup dataset
* Trip Type dataset

Purpose:

* Preserve source data
* Enable reproducibility
* Support auditing and lineage tracking

![Bronze Layer](images/bronze_layer.png)

---

### Silver Layer

Transformation layer where:

* Missing values are handled
* Data types are standardized
* Invalid records are removed
* Lookup tables are joined
* Business rules are applied

Purpose:

* Improve data quality
* Prepare datasets for analytics

![Silver Layer](images/silver_layer.png)

---

### Gold Layer

Business-ready curated layer containing:

* Trip analytics
* Revenue insights
* Location-based aggregations
* Operational KPIs

Purpose:

* Support BI dashboards
* Enable business reporting

![Gold Layer](images/gold_layer.png)

## Analysis

![Analysis](images/analysis.png)

---

## Dataset

### NYC Green Taxi Trip Records

Contains:

* Pickup and dropoff timestamps
* Passenger counts
* Trip distance
* Fare amount
* Payment type
* Vendor information

### Supporting Datasets

* Taxi Zone Lookup
* Trip Type Lookup

---

## Key Features

* End-to-End ETL Pipeline
* Medallion Architecture
* Azure Data Lake Integration
* PySpark Transformations
* Delta Lake Processing
* Data Quality Validation
* Scalable Cloud Storage
* Analytics-Ready Gold Layer

---

## Data Quality Checks

Implemented validation checks including:

* Null value detection
* Duplicate record handling
* Data type validation
* Schema consistency checks
* Referential integrity verification

---

## Folder Structure

```text
.
├── Datasets
│   ├── taxi_zone_lookup.csv
│   └── trip_type.csv
│
├── Extracted NYC Taxi API Data
│   ├── green_tripdata_2023-01.parquet
│   ├── green_tripdata_2023-02.parquet
│   └── ...
│
├── Notebooks
│   ├── Silver Notebook Transformation.ipynb
│   └── Gold Notebook Transformations.ipynb
│
└── README.md
```

---

## Business Value

This project demonstrates how modern data engineering solutions can:

* Consolidate data from multiple sources
* Improve data quality
* Enable scalable analytics
* Support decision-making through dashboards
* Implement enterprise-grade data lake architectures

---

## Future Enhancements

* Real-time streaming ingestion using Kafka
* Delta Live Tables
* CI/CD deployment pipelines
* Data lineage monitoring
* Automated alerting and observability
* Unity Catalog governance

---

## Author

Sudheer V

Master's in Data Science & Business Analytics specialization in data engineering

