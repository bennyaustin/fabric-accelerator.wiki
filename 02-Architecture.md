# Architecture Diagram
The accelerator uses a medallion architecture for both the cold and hot paths. 
* **Hot Path:** The medallion layers in the hot path consist of KQL database tables. Streaming data first lands as raw Kusto tables in the bronze layer, is processed by update policies into silver tables, and is then served to the analytics gold layer via materialized views.
* **Cold Path:** The medallion layers in the cold path can be configured as files, Lakehouse, or Data Warehouse in OneLake. To demonstrate Fabric's seamless integration between different storage types in OneLake, this accelerator uses files for the bronze layer, Lakehouse for the silver layer, and Data Warehouse for the gold layer. You can easily reconfigure the medallion layers in any combination of files, Lakehouses, and Data Warehouses.

![Architecture Diagram](https://github.com/bennyaustin/fabric-accelerator/blob/main/images/Architecture.png)

# Hot Path
The medallion layers in the hot path consist of KQL database tables. Streaming data first lands as raw Kusto tables in the bronze layer, is processed by update policies into silver tables, and is then served to the analytics gold layer via materialized views.

![Hot Path](https://github.com/bennyaustin/fabric-accelerator/blob/main/images/HotPath.png)

# Cold Path
The medallion layers in the cold path can be configured as files, Lakehouse, or Data Warehouse in OneLake. To demonstrate Fabric's seamless integration between different storage types in OneLake, this accelerator uses files for the bronze layer, Lakehouse for the silver layer, and Data Warehouse for the gold layer. You can easily reconfigure the medallion layers in any combination of files, Lakehouses, and Data Warehouses.

![Cold Path](https://github.com/bennyaustin/fabric-accelerator/blob/main/images/ColdPath.png)
1. The Data Factory pipelines ingest data from both cloud and on-premises sources into OneLake bronze layer. The on-premises sources need an [OPDG](https://learn.microsoft.com/en-us/fabric/data-factory/how-to-access-on-premises-data). 
2. Data lands in the bronze layer in OneLake as files, where possible in parquet format as-is, without any transformation.
3. The Spark notebooks then transform the raw data from the bronze layer. The curated data is then stored in silver layer of OneLake as Lakehouse tables. Here, the data is cleansed, flattened, and standardized while maintaining its grain. The bronze data can be transformed into one-to-one or one-to-many Lakehouse table(s).
4. The Data Warehouse stored procedures apply business rules to data from the Lakehouse tables in the silver layer. It lands the data as DW tables in the gold layer of OneLake. Here, typical activities include applying custom business rules, creating snapshots, merging data from multiple tables, and creating hub-spoke star schema. A Lakehouse table from the silver layer can be transformed into one-to-one, one-to-many, or many-to-one DW tables in the gold layer.
5. Semantic models built on the gold layer DW tables serve as the analytics layer. This analytics layer is  sometimes referred as the diamond layer. Here the relationships between tables are established.
6. The orchestration of this fabric accelerator is underpinned by the [ELT Framework](https://github.com/bennyaustin/elt-framework), a metadata-driven orchestration tool that streamlines ingestion and transformation pipelines. 
7. The ELT framework uses an Azure SQL serverless database for [metadata](https://github.com/bennyaustin/elt-framework/tree/main/elt-framework/ControlDB), mirrored into the Fabric workspace. Semantic models built from ELT metadata offer real-time reporting via direct lake Semantic Models.
8. Power BI serves as the analytics layer, supported by PBI Copilot for self-service capabilities.