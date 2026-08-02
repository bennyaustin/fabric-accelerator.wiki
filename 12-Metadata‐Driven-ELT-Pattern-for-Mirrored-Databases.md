## Fabric Accelerator and Mirrored Databases
>Ingest once, reuse everywhere. Build data products directly on OneLake without creating another copy of the data.

Microsoft Fabric Mirroring provides low-cost, low-latency replication of operational data into OneLake, enabling near real-time analytics without complex ingestion pipelines. As the catalog of supported source systems continues to grow, data practitioners can increasingly adopt a OneLake-native approach, treating mirrored data as the bronze layer and focusing engineering effort on creating trusted data products.

Fabric Accelerator supports a new OneLake-Native ELT Pattern for Microsoft Fabric Mirrored Databases. Because mirrored data already lands in OneLake, no separate ingestion process is required. Instead, the Fabric Accelerator metadata framework has been enhanced to orchestrate and automate transformations through the silver and gold layers while maintaining the same governance, quality, and engineering rigor as traditional ingestion-based pipelines.

Aligned with Fabric's **One Copy** architecture, this pattern enables organizations to build trusted data products directly from shared OneLake assets without re-ingesting or duplicating data. While initially focused on Mirrored Databases, the same approach can be applied to other OneLake-native sources, including Fabric SQL Databases, Lakehouses, Warehouses, Data Mesh domains, and OneLake Shortcuts managed by teams across the organization.

## Key Benefits
* Eliminates unnecessary ingestion for OneLake-native sources
* Reduces data duplication and movement
* Accelerates delivery of silver and gold data products
* Enables reuse of shared enterprise data assets
* Extends Fabric's One Copy principle across data engineering workloads
* Provides a consistent metadata-driven approach regardless of data origin

## Fabric Accelerator Implementation for Mirrored Databases
1. This accelerator uses the publicly available **[Wide World Importers](https://learn.microsoft.com/en-us/sql/samples/wide-world-importers-oltp-install-configure?view=sql-server-ver17#azure-sql-database)** Azure SQL Database as the source for Fabric Mirroring. Deploy in your Azure tenant and ensure the database meets the [pre-requisites](https://learn.microsoft.com/en-us/fabric/mirroring/azure-sql-database-tutorial), including the required compute tier for mirroring. Once deployed, follow the [set-up guide](https://github.com/bennyaustin/fabric-accelerator/wiki/01-Set%E2%80%90up-Fabric-Accelerator) to complete the configuration and deployment.
1. The setup deploys the following Fabric items
  * **WideWorldImporters-mirror** database in mirror folder of your workspace. 
  * The deployment initializes and starts the mirroring. It will create 3 schemas - **Application, Purchasing and Sales** and the following tables
    * Application.PaymentMethods
    * Application.People
    * Application.TransactionTypes
    * Purchasing.PurchaseOrders
    * Purchasing.SupplierTransactions
    * Sales.CustomerTransactions
    * Sales.Orders
  * Fabric Connection **<WORKSPACE_NAME>-WWI-mirror** pointing to the mirrored database WideWorldImporters-mirror
  * Pipelines - **Master ELT MirrorDB** and **Ingest MirrorDB Table**. These pipelines [manage ELT metadata](https://github.com/bennyaustin/fabric-accelerator/wiki/04-Data-Factory-Pipelines#b-mirrordb-ingestion-pipelines) and do not re-ingest the data 
  * ELT Metadata for this mirrored database is created during the initial setup. The metadata is available in controlDB tables **ELT.IngestDefinition, ELT.L1TransformDefinition, ELT.L2TransformDefinition** identified by SourceSystemName=**'WWI-mirror'**. **Please note you will need to update the ELT.L1TransformDefinition table and column ComputeName to the item id of your L1Transform-Generic-Fabric notebook** before running the pipelines.
  * Sample stored procedures in Gold Datawarehouse with a mirror_ prefix

3. Ensure the mirroring is running. It takes few minutes for the data to be mirrored to OneLake. If any issues, check the [troubleshooting guide](https://learn.microsoft.com/en-us/fabric/mirroring/azure-sql-database-troubleshoot) first. There is a known issue highlighted in the troubleshooting guide that impacts API/CI-CD based deployments like Fabric Accelerator that needs to remediated manually for now. In the section [T-SQL queries for troubleshooting](https://learn.microsoft.com/en-us/fabric/mirroring/azure-sql-database-troubleshoot#t-sql-queries-for-troubleshooting), point 4 is relevant here. Grant Read, Write permissions to Azure SQL Managed Identity manually
![Manage Permission](https://github.com/bennyaustin/fabric-accelerator/blob/main/images/mirroring/Manage%20Permissions.png "Manage Permission")

4. Run the ELT Pipelines with appropriate parameters- [Master ELT MirrorDB](https://github.com/bennyaustin/fabric-accelerator/wiki/04-Data-Factory-Pipelines#b-mirrordb-ingestion-pipelines), [Master Level1 Transform](https://github.com/bennyaustin/fabric-accelerator/wiki/04-Data-Factory-Pipelines#a-level-1-transformation-pipelines---bronze-to-silver) and [Master Level2 Transform](https://github.com/bennyaustin/fabric-accelerator/wiki/04-Data-Factory-Pipelines#a-level-1-transformation-pipelines---bronze-to-silver)
5. Validate the result
Confirm that:
- Mirrored source data is accessible.
- The expected Silver Delta tables are populated.
- ELT control tables contain successful instances.
- Gold snapshot tables are populated.
- Pipeline and notebook events appear in the observability experience.





