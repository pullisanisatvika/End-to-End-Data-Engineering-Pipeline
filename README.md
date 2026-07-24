# Data Engineering Project Portfolio

Prepared and organized by **Satvika Pullisani**.

This repository documents my hands-on work on a data engineering camp project. I used this project to practice building and understanding an end-to-end data pipeline using tools for ingestion, orchestration, warehousing, transformation, batch processing, and streaming.

![Project architecture](images/architecture/project-architecture.png)

## Project Goal

The goal of this project was to understand how data moves through a modern data engineering workflow:

1. Ingest raw data
2. Run services in containers
3. Orchestrate pipeline steps
4. Load data into a warehouse
5. Transform data into analytics-ready models
6. Process data in batch and streaming environments

## My Work

This repository is presented as part of my learning work from a camp-based program. My contribution here was in studying, organizing, and working through the implementation across the project modules.

What I focused on:

- Setting up and reviewing the technical project structure
- Working through the pipeline code and configuration
- Understanding how each module fits into the full data flow
- Keeping this repository focused on code and technical project assets

## Step-by-Step Project Walkthrough

### Step 1: Set Up the Local Data Environment

I started with the containerization and infrastructure layer. This part of the project shows how to run supporting services locally and how to define infrastructure in code.

Main work in this step:

- Running PostgreSQL and related services with Docker
- Reviewing the ingestion pipeline structure
- Working with Terraform examples for infrastructure setup

Relevant code:

- `01-docker-terraform/docker-sql/pipeline/`
- `01-docker-terraform/terraform/terraform/`

### Step 2: Build and Understand Workflow Orchestration

After the local environment setup, the next step was orchestration. This section contains pipeline flow definitions that show how tasks can be scheduled and automated.

Main work in this step:

- Reviewing orchestration flow definitions
- Understanding task dependencies in pipeline execution
- Following local and cloud-oriented workflow examples

Relevant code:

- `02-workflow-orchestration/flows/`

### Step 3: Work with Data Warehousing

This stage focuses on storing and querying structured data in a warehouse environment.

Main work in this step:

- Reviewing BigQuery SQL scripts
- Understanding warehouse-oriented query patterns
- Looking at helper scripts used for moving data to cloud storage

Relevant code:

- `03-data-warehouse/`
- `03-data-warehouse/extras/`

### Step 4: Transform Data for Analytics

Once data is available in the warehouse, the next step is transformation. This section uses `dbt` to model raw data into cleaner analytics-ready tables.

Main work in this step:

- Reviewing staging models
- Understanding intermediate transformations
- Working through marts and reporting models

Relevant code:

- `04-analytics-engineering/taxi_rides_ny/`

### Step 5: Explore Batch Data Processing

This part of the project focuses on distributed data processing using Spark.

Main work in this step:

- Reviewing Spark notebooks and scripts
- Understanding schema handling and Spark SQL
- Looking at configuration used for batch processing environments

Relevant code:

- `06-batch/code/`
- `06-batch/setup/config/`

### Step 6: Explore Streaming Data Processing

The final technical area focuses on real-time data movement and streaming systems.

Main work in this step:

- Reviewing Kafka and Redpanda-based examples
- Exploring PySpark and PyFlink streaming jobs
- Understanding producer and consumer patterns

Relevant code:

- `07-streaming/extras/`
- `07-streaming/workshop/`

## Tools and Technologies

This project includes work across the following tools and technologies:

- `Python`
- `SQL`
- `Docker`
- `Terraform`
- `PostgreSQL`
- `dbt`
- `BigQuery`
- `Apache Spark`
- `Kafka`
- `Redpanda`
- `PyFlink`
- `YAML`

## Repository Structure

The repository is organized by technical area:

- `01-docker-terraform` for containerization and infrastructure examples
- `02-workflow-orchestration` for orchestration flows
- `03-data-warehouse` for warehousing queries and ingestion helpers
- `04-analytics-engineering` for the `dbt` analytics project
- `05-data-platforms` for platform-related materials
- `06-batch` for Spark-based batch processing work
- `07-streaming` for streaming examples and workshop code

## Portfolio Note

This repository represents my technical learning and project walkthrough from a camp-based data engineering program. It is presented as a study and implementation portfolio, not as an originally authored course or curriculum.
