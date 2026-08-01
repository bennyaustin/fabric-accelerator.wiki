The accelerator features pre-built data factory pipelines for both ingestion and transformation. These pipelines can be easily deployed with configuration updates to the [ELT Framework](https://github.com/bennyaustin/elt-framework/wiki) metadata and connection strings.

# Ingestion Pipelines - Source to Bronze
Ingestion pipelines transfer data as-is from source systems to the OneLake bronze layer. Our design philosophy encourages the creation of generic data factory pipelines for various data sources, which can be reused and scaled using metadata from the ELT Framework.

## [a] [SQL Server Ingestion Pipelines](https://github.com/bennyaustin/fabric-accelerator/tree/ad889c7e642789eb18eccc96b72a67c3863997a8/workspace/pipeline/reusable/azure-sql/Master%20ELT%20ASQL.DataPipeline)
This generic pipeline connects to a SQL Server and ingests data from tables, views, and queries, supporting both full and delta loads. The SQL Server instance can be either cloud-based or on-premise. Data is stored in the OneLake bronze layer as parquet files. The pipeline utilizes metadata from the ELT Framework to manage source queries for both full and incremental loads, as well as file, folder, and partition management of parquet files in the OneLake bronze layer. It also creates the necessary metadata for subsequent transformation pipelines.

Ingestion is handled through two pipelines:
* **Master ELT ASQL:** A parent pipeline that orchestrates ingestion for a SQL Server source by invoking an inner pipeline for each table, view, or query.
* **Ingest ASQL Table:** A pipeline responsible for ingesting individual SQL Server tables into OneLake.

### [Master ELT ASQL Pipeline](https://github.com/bennyaustin/fabric-accelerator/tree/dbd0ebfa8701c5ae88d568ebd1ae53950c73a19e/workspace/pipeline/reusable/azure-sql/Master%20ELT%20ASQL.DataPipeline)
This diagram illustrates the process flow for the Master ELT ASQL pipeline, which serves as the primary orchestration layer for SQL Server sources and triggers a child pipeline for each table, view, or query.

![Master ELT ASQL](https://github.com/bennyaustin/fabric-accelerator/blob/dbd0ebfa8701c5ae88d568ebd1ae53950c73a19e/images/pipelines/Master_ELT_ASQL.png "Master ELT ASQL")

|Parameter|Description|Default Value|
|---------|-----------|-------------|
|SourceSystemName|SourceSystemName from ELT.IngestDefinition|WWI|
|StreamName|(Optional) StreamName from ELT.IngestDefinition. If left blank, it will ingest all streams from the source; otherwise, it will only ingest the specified stream|Null|
|DelayTransformation|This flag indicates whether the Level 1 Transformation of data is executed during this ingestion process or postponed to be run as a separate job. A value of 1 means the transformation is delayed, while a value of 0 means there is no delay|0|
|BronzeObjectID|Fabric object Id of the Bronze Lakehouse| e.g. c6c5024f-de55-45ca-a79a-decbe16235e3 |
|BronzeWorkspaceID|Fabric Workspace Id of Bronze Lakehouse| e.g. 8d8d00a7-0e8a-4e3b-8c0e-8dcafac7adec|
|SilverObjectID|Fabric object Id of the Silver Lakehouse| e.g. c6c5024f-de55-45ca-a79a-decbe16235e3|
|SilverWorkspaceID|Fabric Workspace Id of Silver Lakehouse| e.g. 8d8d00a7-0e8a-4e3b-8c0e-8dcafac7adec|
|GoldObjectID|Fabric object Id of the Gold Data Warehouse| e.g. 7e2bbf6b-43fb-498c-90e3-56199c8c3b5e|
|GoldWorkspaceID|Fabric Workspace Id of Gold Data Warehouse| e.g. 8d8d00a7-0e8a-4e3b-8c0e-8dcafac7adec|
|GoldDWEndpoint|SQL end point of Gold Data Warehouse| e.g. guid.datawarehouse.fabric.microsoft.com|

### [Ingest ASQL Table Pipeline](https://github.com/bennyaustin/fabric-accelerator/tree/dbd0ebfa8701c5ae88d568ebd1ae53950c73a19e/workspace/pipeline/reusable/azure-sql/Ingest%20ASQL%20Table.DataPipeline) 
This diagram illustrates the process flow for the Ingest ASQL Table pipeline, which performs the actual ingestion of individual SQL Server tables into OneLake.

![Ingest ASQL Table](https://github.com/bennyaustin/fabric-accelerator/blob/dbd0ebfa8701c5ae88d568ebd1ae53950c73a19e/images/pipelines/Ingest_ASQL_Table.png  "Ingest ASQL Table")

## [b] [MirrorDB Ingestion Pipelines](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/pipeline/reusable/mirrordb/Master%20ELT%20MirrorDB.DataPipeline)
These generic pipelines support the Fabric Accelerator ELT framework for Mirrored Databases. Since mirroring already replicates source data into OneLake, the data effectively lands in the bronze layer, eliminating the need for a separate ingestion process.

Rather than creating another copy of the data, these pipelines manage the metadata required to orchestrate downstream transformations. This includes tracking mirrored data changes through high-watermark management and generating the metadata needed to drive transformations into the silver and gold layers. This creates a consistent ELT pattern.

Aligned with Fabric's One Copy architecture, this pattern enables organizations to build governed data products directly from existing OneLake assets without re-ingestion or duplication. While initially focused on Mirrored Databases, the same approach can be extended to other OneLake-native sources, including Fabric SQL Databases, Lakehouses, Warehouses, Data Mesh domains, and OneLake Shortcuts owned and managed by other teams across the organization.

Ingestion is handled through two pipelines:
* **[Master ELT MirrorDB](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/pipeline/reusable/mirrordb/Master%20ELT%20MirrorDB.DataPipeline):** A parent pipeline that orchestrates a Mirror database source by invoking an inner pipeline for each table.

|Parameter|Description|Default Value|
|---------|-----------|-------------|
|SourceSystemName|SourceSystemName from ELT.IngestDefinition|WWI-mirror|
|StreamName|(Optional) StreamName from ELT.IngestDefinition. If left blank, it will ingest all streams from the source; otherwise, it will only ingest the specified stream|Null|
|DelayTransformation|This flag indicates whether the Level 1 Transformation of data is executed during this ingestion process or postponed to be run as a separate job. A value of 1 means the transformation is delayed, while a value of 0 means there is no delay|0|
|BronzeObjectID|Fabric object Id of the Bronze Lakehouse| e.g. c6c5024f-de55-45ca-a79a-decbe16235e3 |
|BronzeWorkspaceID|Fabric Workspace Id of Bronze Lakehouse| e.g. 8d8d00a7-0e8a-4e3b-8c0e-8dcafac7adec|
|SilverObjectID|Fabric object Id of the Silver Lakehouse| e.g. c6c5024f-de55-45ca-a79a-decbe16235e3|
|SilverWorkspaceID|Fabric Workspace Id of Silver Lakehouse| e.g. 8d8d00a7-0e8a-4e3b-8c0e-8dcafac7adec|
|GoldObjectID|Fabric object Id of the Gold Data Warehouse| e.g. 7e2bbf6b-43fb-498c-90e3-56199c8c3b5e|
|GoldWorkspaceID|Fabric Workspace Id of Gold Data Warehouse| e.g. 8d8d00a7-0e8a-4e3b-8c0e-8dcafac7adec|
|GoldDWEndpoint|SQL end point of Gold Data Warehouse| e.g. guid.datawarehouse.fabric.microsoft.com|

* **[Ingest MirrorDB Table](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/pipeline/reusable/mirrordb/Ingest%20MirrorDB%20Table.DataPipeline):** A pipeline responsible for managing the ELT metadata for individual Mirror database tables.

## [c] File Ingestion Pipelines
This generic pipeline ingests data from files dropped in OneLake or any HDFS-compliant storage. This feature is planned for a future release.

## [d] REST API Ingestion Pipelines
This generic pipeline ingests data from REST APIs, landing the data as JSON in the OneLake bronze layer. This feature is planned for a future release.

***

# Transformation Pipelines
Transformation pipelines process data from the OneLake bronze layer, cleansing, enriching, curating, and applying business rules to make the data available in the silver and gold layers of OneLake through Level 1 and Level 2 transformations, respectively.

## [a] [Level 1 Transformation Pipelines - Bronze to Silver](https://github.com/bennyaustin/fabric-accelerator/tree/ad889c7e642789eb18eccc96b72a67c3863997a8/workspace/pipeline/reusable/level1-transform/Master%20Level1%20Transform.DataPipeline)
Level 1 transformation pipelines are reusable data factory pipelines that take data from the OneLake bronze layer, cleanse, enrich, curate, and land it in the OneLake silver layer while maintaining data granularity. Only one instance of these pipelines is needed in your data platform. Spark notebooks handle the heavy-lifting data transformations and can be switched in and out of this pipeline using metadata from the ELT Framework. This accelerator includes [pre-built spark notebooks](https://github.com/bennyaustin/fabric-accelerator/wiki/05-Reusable-Spark-Notebooks) that can be used with minimal configuration changes in this pipeline. You can also add new spark notebooks and orchestrate them through the ELT Framework configuration.

As with ingestion, transformations are handled through two pipelines:

* **Master Level1 Transform:** A parent orchestration pipeline that coordinates transformations by invoking a child pipeline for each OneLake file, table, or query, moving data from the Bronze layer to the Silver layer.
* **Level1 Transform:** A pipeline that performs dataset-level transformations from Bronze to Silver.
### [Master Level1 Transform Pipeline](https://github.com/bennyaustin/fabric-accelerator/tree/dbd0ebfa8701c5ae88d568ebd1ae53950c73a19e/workspace/pipeline/reusable/level1-transform/Master%20Level1%20Transform.DataPipeline)
This diagram illustrates the process flow for the Master Level1 Transform pipeline, which orchestrates the transformation process by triggering a child pipeline for each OneLake file, table, or query in the Bronze layer.
![Master Level1 Transform Pipeline](https://github.com/bennyaustin/fabric-accelerator/blob/dbd0ebfa8701c5ae88d568ebd1ae53950c73a19e/images/pipelines/Master_Level1_Transform.png "Master Level1 Transform Pipeline")

### [Level1 Transform Pipeline](https://github.com/bennyaustin/fabric-accelerator/tree/dbd0ebfa8701c5ae88d568ebd1ae53950c73a19e/workspace/pipeline/reusable/level1-transform/Level1%20Transform.DataPipeline)
This diagram illustrates the process flow for the Level1 Transform pipeline, which performs dataset‑level transformations from the Bronze layer to the Silver layer.
![Level1 Transform Pipeline](https://github.com/bennyaustin/fabric-accelerator/blob/dbd0ebfa8701c5ae88d568ebd1ae53950c73a19e/images/pipelines/Level1_Transform.png "Level1 Transform Pipeline")

## [b] [Level 2 Transformation Pipelines - Silver to Gold](https://github.com/bennyaustin/fabric-accelerator/tree/ad889c7e642789eb18eccc96b72a67c3863997a8/workspace/pipeline/reusable/level2-transform/Master%20Level2%20Transform.DataPipeline)
Level 2 transformation pipelines are reusable data factory pipelines that take data from the OneLake silver layer, and occasionally from the bronze layer, and apply custom business rules to land the data in the OneLake gold layer. The original data granularity is usually lost in this layer due to the application of business rules. Typical transformations include aggregation, consolidation, merging data from different source systems, snapshots, and star schema. Only one instance of these pipelines is needed in your data platform. Either spark notebooks or stored procedures handle the heavy-lifting business rules data transformations and can be switched in and out of this pipeline using metadata from the ELT Framework.

As with ingestion and Level 1 transformations, Level 2 transformations are implemented using a two‑pipeline pattern:

* **Master Level 2 Transform:** The parent orchestration pipeline that coordinates business rule transformations by invoking a child pipeline for each OneLake file, table, or query, promoting data from the Silver layer to the Gold layer.
* **Level 2 Transform:** The child pipeline that applies business rule transformations from Silver to Gold layer.

### [Master Level2 Transform Pipeline](https://github.com/bennyaustin/fabric-accelerator/tree/dbd0ebfa8701c5ae88d568ebd1ae53950c73a19e/workspace/pipeline/reusable/level2-transform/Master%20Level2%20Transform.DataPipeline)
This diagram illustrates the process flow for the Master Level 2 Transform pipeline, which acts as the parent orchestration layer coordinating business rule transformations by invoking a child pipeline for each OneLake file, table, or query, promoting data from the Silver layer to the Gold layer.
![Master Level2 Transform Pipeline](https://github.com/bennyaustin/fabric-accelerator/blob/dbd0ebfa8701c5ae88d568ebd1ae53950c73a19e/images/pipelines/Master_Level2_Transform.png "Master Level2 Transform Pipeline")

### [Level2 Transform Pipeline](https://github.com/bennyaustin/fabric-accelerator/tree/dbd0ebfa8701c5ae88d568ebd1ae53950c73a19e/workspace/pipeline/reusable/level2-transform/Level2%20Transform.DataPipeline)
This diagram illustrates the Level 2 Transform process flow, where the child pipeline applies business rule transformations to promote data from the Silver layer to the Gold layer.

![Level2 Transform Pipeline](https://github.com/bennyaustin/fabric-accelerator/blob/dbd0ebfa8701c5ae88d568ebd1ae53950c73a19e/images/pipelines/Level2_Transform.png "Level2 Transform Pipeline")

# Utility Pipelines

## [wwi-elt-framework](https://github.com/bennyaustin/fabric-accelerator/tree/ad889c7e642789eb18eccc96b72a67c3863997a8/workspace/pipeline/elt-framework/wwi-elt-framework.DataPipeline)
A pipeline that serves as a useful reference for populating ELT Framework metadata. In this instance preparing metadata for all tables in Wide World Importers (WWI) SQL database.

|Variable|Description|Default Value|
|---------|-----------|-------------|
|NotebookID_L1Transform-Generic-Fabric|Fabric object id of notebook - L1Transform-Generic-Fabric| e.g. 3e035f81-2c25-416b-9009-b7ba22e444ab|
