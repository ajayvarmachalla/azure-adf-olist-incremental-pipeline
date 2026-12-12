# Azure Data Factory – Metadata-Driven Incremental Data Ingestion

## Project Overview

An end-to-end metadata-driven data ingestion project built using Azure Data Factory (ADF) and Azure Data Lake Storage Gen2 (ADLS Gen2).

The solution automates file-level incremental ingestion of nine Brazilian Olist E-Commerce datasets using reusable pipelines, dynamic parameterisation, timestamp-based watermark management and scheduled orchestration.

## Business Problem

Traditional ingestion pipelines repeatedly process unchanged files, resulting in unnecessary data movement, compute consumption and maintenance overhead.

This project addresses these challenges by identifying modified source files and processing only those that require ingestion.

## Project Architecture

![Project Architecture](architecture/olist-adf-architecture.svg)

## Technologies Used

- Azure Data Factory
- Azure Data Lake Storage Gen2
- Azure Resource Manager (ARM)
- Azure REST APIs
- Azure Managed Identity
- JSON and CSV
- GitHub

## Key Features

- Metadata-driven ingestion
- Reusable and parameterised pipelines
- Dynamic dataset configuration
- File-level incremental loading
- Dataset-specific watermark management
- Parent-child pipeline orchestration
- Schedule-based automation
- Pipeline concurrency control
- Retry policies and timeout configuration
- Custom copy failure handling
- Pipeline execution monitoring

## Dataset

The project uses the Brazilian Olist E-Commerce dataset, consisting of nine CSV files.

- Customers
- Orders
- Order items
- Order payments
- Order reviews
- Products
- Sellers
- Geolocation
- Product category name translation

## Storage Architecture

| Container | Purpose |
|---|---|
| Landing | Source CSV files and metadata configuration |
| Bronze | Ingested raw datasets |
| Control | Dataset-specific watermark files |

## Pipeline Implementation

### 1. Basic Ingestion Pipeline

`PL_Ingest_Customers_Bronze`

- Validates source file existence.
- Copies available source files.
- Handles missing source files.

### 2. Metadata-Driven Ingestion

`PL_Metadata_Driven_Ingestion`

- Reads the metadata configuration using Lookup.
- Iterates through nine datasets using ForEach.
- Dynamically configures source and destination datasets.

### 3. Incremental File Loading

`PL_Incremental_File_Load`

- Retrieves the source file's last modified timestamp.
- Reads the previously processed watermark.
- Compares the two timestamps.
- Copies the source file only when it is newer than the stored watermark.
- Skips unchanged files.
- Updates the watermark only after successful copying.

### 4. Master Orchestration

`PL_Master_Orchestration`

- Reads the metadata configuration.
- Iterates through the configured datasets.
- Invokes the reusable incremental child pipeline.
- Passes dynamic file parameters.
- Waits for child pipeline completion.

## Watermark Management

Each dataset maintains an independent CSV watermark file containing its filename and last processed timestamp.

The watermark update process uses Azure REST APIs:

1. Create a temporary watermark file.
2. Append the updated watermark content.
3. Flush the content.
4. Verify that the temporary file is readable.
5. Replace the existing watermark using a POSIX rename operation.

Managed Identity is used to authenticate the watermark REST API operations.

## Error Handling and Reliability

- Two configured retries for the Copy activity.
- Thirty-second retry interval.
- Ten-minute Copy activity timeout.
- Custom failure activity with a dynamic error message.
- Watermark updates dependent on successful copying.
- Pipeline concurrency restricted to prevent overlapping runs within the same pipeline.

## Execution Results

| Metric | Result |
|---|---|
| Configured datasets | 9 |
| Successful scheduled child pipeline runs | 9/9 |
| Scheduled master pipeline duration | 3 minutes 47 seconds |
| Failed pipelines in scheduled test | 0 |
| Modified file ingestion | Successfully tested |
| Unchanged file skipping | Successfully tested |
| Watermark replacement | Successfully tested |

## Execution Evidence

### Master Orchestration Pipeline

![Master Pipeline](screenshots/01-master-orchestration-pipeline.png)

### Incremental Child Pipeline

![Incremental Pipeline](screenshots/02-incremental-child-pipeline.png)

### Scheduled Pipeline Execution

![Scheduled Execution](screenshots/03-scheduled-pipeline-execution.png)

### Bronze Container

![Bronze Container](screenshots/04-bronze-container.png)

### Control Container

![Control Container](screenshots/05-control-container.png)

## Repository Structure

| Directory | Description |
|---|---|
| arm-templates/ | Azure Data Factory ARM deployment templates |
| architecture/ | End-to-end architecture diagram |
| config/ | Metadata and initial watermark configurations |
| screenshots/ | Azure implementation and execution evidence |

## Key Learnings

- Designing reusable Azure Data Factory pipelines.
- Implementing metadata-driven ingestion.
- Understanding pipeline and dataset parameterisation.
- Implementing timestamp-based incremental loading.
- Integrating Azure REST APIs with Managed Identity.
- Managing pipeline dependencies and orchestration.
- Monitoring and troubleshooting pipeline executions.

## Current Limitations

- Incremental loading operates at file level rather than individual record level.
- Watermarks are maintained using CSV files.
- Failure handling is configured, but failure simulation has been deferred.
- Copy and watermark updates are not a single atomic transaction.
- The schedule trigger was stopped after successful testing to avoid unnecessary Azure costs.

## Future Enhancements

- Azure SQL-based watermark management.
- Row-level incremental ingestion.
- Stored procedure integration.
- Centralised audit and error logging.
- Event-based and tumbling window triggers.
- Automated failure and recovery testing.
- Bronze, Silver and Gold transformation layers.

## Author

**Ajay Varma Challa**

Data Engineering Portfolio Project
