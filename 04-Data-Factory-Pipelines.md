The accelerator features pre-built data factory pipelines for both ingestion and transformation. These pipelines can be easily deployed with configuration updates to the [ELT Framework](https://github.com/bennyaustin/elt-framework/wiki) metadata and connection strings.

# Ingestion Pipelines - Source to Bronze
Ingestion pipelines transfer data as-is from source systems to the OneLake bronze layer. Our design philosophy encourages the creation of generic data factory pipelines for various data sources, which can be reused and scaled using metadata from the ELT Framework.

## [a] [SQL Server Ingestion Pipelines](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/Master%20ELT%20ASQL.DataPipeline)
This generic pipeline connects to a SQL Server and ingests data from tables, views, and queries, supporting both full and delta loads. The SQL Server instance can be either cloud-based or on-premise. Data is stored in the OneLake bronze layer as parquet files. The pipeline utilizes metadata from the ELT Framework to manage source queries for both full and incremental loads, as well as file, folder, and partition management of parquet files in the OneLake bronze layer. It also creates the necessary metadata for subsequent transformation pipelines.

|Parameter|Description|Default Value|
|---------|-----------|-------------|
|SourceSystemName|SourceSystemName from ELT.IngestDefinition|WWI|
|StreamName|StreamName from from ELT.IngestDefinition. Leave it blank to fetch all streams within the source|Null|
|DelayTransformation|Flag to indicate whether the Level 1 Transformation of data is either run as part of this ingestion or delayed and run as another job. 1=Delay, 0=No Delay|0|
|BronzeObjectID|Fabric object Id of the Bronze Lakehouse| e.g. c6c5024f-de55-45ca-a79a-decbe16235e3 |
|BronzeWorkspaceID|Fabric Workspace Id of Bronze Lakehouse| e.g. 8d8d00a7-0e8a-4e3b-8c0e-8dcafac7adec|
|SilverObjectID|Fabric object Id of the Silver Lakehouse||
|SilverWorkspaceID|Fabric Workspace Id of Silver Lakehouse||
|GoldObjectID|Fabric object Id of the Gold Data Warehouse||
|GoldWorkspaceID|Fabric Workspace Id of Gold Data Warehouse||
|GoldDWEndpoint|SQL end point of Gold Data Warehouse||

## [b] File Ingestion Pipelines
This generic pipeline ingests data from files dropped in OneLake or any HDFS-compliant storage. This feature is planned for a future release.

## [c] REST API Ingestion Pipelines
This generic pipeline ingests data from REST APIs, landing the data as JSON in the OneLake bronze layer. This feature is planned for a future release.

***

# Transformation Pipelines
Transformation pipelines process data from the OneLake bronze layer, cleansing, enriching, curating, and applying business rules to make the data available in the silver and gold layers of OneLake through Level 1 and Level 2 transformations, respectively.

## [a] [Level 1 Transformation Pipelines - Bronze to Silver](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/Master%20Level1%20Transform.DataPipeline)
Level 1 transformation pipelines are reusable data factory pipelines that take data from the OneLake bronze layer, cleanse, enrich, curate, and land it in the OneLake silver layer while maintaining data granularity. Only one instance of these pipelines is needed in your data platform. Spark notebooks handle the heavy-lifting data transformations and can be switched in and out of this pipeline using metadata from the ELT Framework. This accelerator includes [pre-built spark notebooks](https://github.com/bennyaustin/fabric-accelerator/wiki/05-Reusable-Spark-Notebooks) that can be used with minimal configuration changes in this pipeline. You can also add new spark notebooks and orchestrate them through the ELT Framework configuration.

## [b] [Level 2 Transformation Pipelines - Silver to Gold](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/Master%20Level2%20Transform.DataPipeline)
Level 2 transformation pipelines are reusable data factory pipelines that take data from the OneLake silver layer, and occasionally from the bronze layer, and apply custom business rules to land the data in the OneLake gold layer. The original data granularity is usually lost in this layer due to the application of business rules. Typical transformations include aggregation, consolidation, merging data from different source systems, snapshots, and star schema. Only one instance of these pipelines is needed in your data platform. Either spark notebooks or stored procedures handle the heavy-lifting business rules data transformations and can be switched in and out of this pipeline using metadata from the ELT Framework.

# Utility Pipelines

## [wwi-elt-framework](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/wwi-elt-framework.DataPipeline)
A pipeline that serves as a useful reference for populating ELT Framework metadata. In this instance preparing metadata for all tables in Wide World Importers (WWI) SQL database.