# Hospital Management Data Pipeline

A medallion architecture data pipeline for hospital management analytics built on Databricks. This pipeline ingests, transforms, and analyzes hospital operational data including patient records, appointments, treatments, billing, and doctor information.

## Architecture

This project follows the **medallion architecture** pattern with three layers:

* **Bronze Layer**: Raw data ingestion with minimal transformation
* **Silver Layer**: Cleaned and validated data with proper data types
* **Gold Layer**: Business-level aggregates and analytics-ready datasets

## Dataset

**Source**: [Hospital Management Dataset from Kaggle](https://www.kaggle.com/datasets/kanakbaghel/hospital-management-dataset)

**Tables**:
* `patients.csv` - Patient demographics and information
* `doctors.csv` - Doctor profiles and specializations
* `appointments.csv` - Appointment scheduling data
* `treatments.csv` - Treatment records and procedures
* `billing.csv` - Billing and payment information

## Pipeline Structure

### 0. Ingestion (`0_ingestion`)
Downloads the hospital management dataset from Kaggle and loads raw CSV files into Unity Catalog volume:
* **Catalog**: `hospital_catalog`
* **Volume**: `hospital_management_vol`

### 1. Bronze Layer (`1_bronze`)
Reads raw CSV files and creates Delta tables with:
* All columns preserved as strings
* Metadata columns: `_ingestion_timestamp`, `_source_file`
* **Schema**: `hospital_catalog.bronze`

### 2. Silver Layer (`2_silver`)
Cleans and validates bronze data:
* Proper data type conversions
* Data quality checks and validations
* **Schema**: `hospital_catalog.silver`

### 3. Gold Layer (`3_golden`)
Creates business-level aggregations and analytics:
* Key performance metrics
* Patient, doctor, and appointment analytics
* **Schema**: `hospital_catalog.gold`

### 4. Analytics Dashboard
**Hospital Management Gold Layer Analytics** - Interactive dashboard for exploring hospital operations metrics and trends.

## Quick Start

1. **Run ingestion**: Execute `0_ingestion` notebook to download and load data
2. **Process bronze layer**: Run `1_bronze` to create raw Delta tables
3. **Transform to silver**: Run `2_silver` for cleaned data
4. **Build gold layer**: Run `3_golden` for analytics aggregations
5. **View dashboard**: Open the analytics dashboard for insights

## Unity Catalog Structure

```
hospital_catalog/
├── bronze/          # Raw ingested data
├── silver/          # Cleaned and validated data
└── gold/            # Analytics-ready aggregations
```
