The accelerator includes pre-built data factory pipelines for ingestion and transformation. These data factory pipelines can be readily deployed with configuration updates to ELT Framework metadata and connection strings.

## Ingestion Pipelines - Source to Bronze
Ingestion pipelines land the data as-is from source systems to OneLake bronze layer. The design thinking we would like to promote is to build generic data factory pipelines for a kind of data source that can be reused and scaled using metadata from ELT Framework.

### SQL Server Ingestion Pipelines
A generic pipeline that connects to a SQL Server and ingests data from tables, views and queries in either a full or delta load. The SQL Server instance can be in cloud or on-premise. Data is landed in bronze layer of OneLake as parquet files. The pipeline works with the metadata provided by ELT Framework that supplies the source queries for both full and increment load, file, folder and partition management of parquet files in OneLake bronze layer, creates the metadata required by subsequent transformation pipelines

### File Ingestion Pipelines
A generic pipeline to ingest data from a file dropped in OneLake or any HDFS compliant storage. Planned for future release

### REST API Ingestion Pipelines
A generic pipeline to ingest data from REST APIs landing data as JSON in OneLake bronze layer. Planned for future release

## Transformation Pipelines

Transformation pipelines works on the data from OneLake bronze layer, cleanse, enrich, curate and apply business rules and makes the data available in silver and gold layers of OneLake through Level 1 and Level 1 transforms respectively.

### Level 1 Transformation Pipelines - Bronze to Silver

Level 1 transformation pipelines are reusable data factory pipelines that takes data in bronze layer of OneLake as input then cleanse, enrich, curate and land the data in silver layer of onelake maintaining the granularity of the data. You only need one instance of these pipelines in your data platform. The spark notebooks do the heavy-lifting data transformations. The spark notebooks can be switched in and out of this pipeline when used with the metadata from ELT Framework, so you only ever need one instance of Level 1 Transformation pipelines for your data platform.
This accelerator includes pre-built spark notebooks that you can readily use with minimum configuration changes. You can also add new spark notebooks and orchestrate them though the ELT Framework configuration.

### Level 2 Transformation Pipelines - Silver to Gold

Level 1 transformation pipelines are reusable data factory pipelines that takes data from silver and occasionally from bronze layer of OneLake as input then apply custom business rules to land the data in gold layer of onelake. The granularity of the original data is usually lost in this layer by application of business rules. Typical transformations in this layer are aggregation, consolidation, mash/merge data different source systems, snapshots and star schema. You only need one instance of these pipelines in your data platform. Either spark notebooks or stored procedures do the heavy-lifting business rules data transformations. The spark notebooks or stored procedures can be switched in and out of this pipeline when used with the metadata from ELT Framework, so you only ever need one instance of Level 2 Transformation pipelines for your data platform.
