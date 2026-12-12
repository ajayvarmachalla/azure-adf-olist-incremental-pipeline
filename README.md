# Azure Data Factory – Olist Incremental Data Ingestion Pipeline

## Project Overview

An end-to-end, metadata-driven data ingestion solution built using Azure Data Factory (ADF) and Azure Data Lake Storage Gen2 (ADLS Gen2).

The project automates file-level incremental ingestion of nine datasets from the Olist Brazilian E-Commerce dataset using dynamic parameters, watermark management and reusable pipelines.

## Technologies Used

- Azure Data Factory
- Azure Data Lake Storage Gen2
- Azure Resource Manager (ARM)
- Azure REST APIs
- Managed Identity
- JSON
- CSV

## Key Features

- Metadata-driven data ingestion
- Dynamic pipeline and dataset parameterisation
- File-level incremental loading
- Automated watermark management
- Parent-child pipeline orchestration
- Schedule-based automation
- Pipeline concurrency control
- Retry policies and monitoring
- Custom failure handling

## Project Status

Core ingestion and scheduled execution have been successfully tested. Failure simulation is planned as a future improvement.

## Author

Ajay Varma Challa
