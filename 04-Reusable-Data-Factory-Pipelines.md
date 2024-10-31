The accelerator includes pre-built data factory pipelines for ingestion and transformation. These data factory pipelines can be readily deployed with configuration updates to ELT Framework metadata and connection strings.

Ingestion Pipelines

SQL Server Ingestion Pipelines
A generic pipeline that connects to a SQL Server and ingests data from tables, views and queries in either a full or delta load. The SQL Server instance can be in cloud or on-premise. Data is landed in bronze layer of OneLake as parquet files. The pipeline works with the metadata provided by ELT Framework that supplies the source queries for both full and increment load, file, folder and partition management of parquet files in OneLake bronze layer, creates the metadata required by subsequent transformation pipelines

File Ingestion Pipelines
A generic pipeline to ingest data from a file dropped in OneLake. Planned for future release

API Ingestion Pipelines
A generic pipeline to ingest data from REST APIs lading data as JSON in OneLake bronze layer. Planned for future release

Transformation Pipelines
Level 1 Transformation Pipelines

Level 2 Transformation Pipelines