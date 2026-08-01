# 1. Fabric Events Monitoring and Alerting

Fabric items created to implement [observability](https://github.com/bennyaustin/fabric-accelerator/wiki/10-Monitoring-and-Alerts-using-Fabric-Events) in data platforms using Fabric Events
![Observability](https://github.com/bennyaustin/fabric-accelerator/blob/main/images/Observability.png)

## 1.1 EventStream [es_fabricEvents](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/rti/eventstream/es_fabricEvents.Eventstream)

|Connector|Data source|Destination|
|---------|-----------|--------------------|
|Fabric Workspace Item Events| The default workspace for this accelerator|KQL Database [kdb_fabricEvents](https://github.com/bennyaustin/fabric-accelerator/tree/d32f315487a92659fcb80716505d211db81a096f/workspace/rti/eventhouse/kdb_fabricEvents.KQLDatabase), Kusto table **workspaceEvent**|
|Fabric Job Events|[Master ETL ASQL](https://github.com/bennyaustin/fabric-accelerator/tree/d32f315487a92659fcb80716505d211db81a096f/workspace/pipeline/reusable/azure-sql/Master%20ELT%20ASQL.DataPipeline) data pipeline<br> 
[Master ELT MirrorDB](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/pipeline/reusable/mirrordb/Master%20ELT%20MirrorDB.DataPipeline) data pipeline<br>
[Optimize DeltaLake Tables](https://github.com/bennyaustin/fabric-accelerator/tree/d32f315487a92659fcb80716505d211db81a096f/workspace/notebook/reusable/delta-lake/Optimize%20Delta%20Lake%20Tables.Notebook) Spark notebook<br>
[L1Transform-Generic-Fabric](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/notebook/reusable/level1-transform/L1Transform-Generic-Fabric.Notebook) Spark notebook
|KQL Database [kdb_fabricEvents](https://github.com/bennyaustin/fabric-accelerator/tree/d32f315487a92659fcb80716505d211db81a096f/workspace/rti/eventhouse/kdb_fabricEvents.KQLDatabase), Kusto table **jobEvent**|
|Fabric OneLake Events|[lh_bronze](https://github.com/bennyaustin/fabric-accelerator/tree/d32f315487a92659fcb80716505d211db81a096f/workspace/lakehouse/lh_bronze.Lakehouse) lakehouse<br>[lh_silver](https://github.com/bennyaustin/fabric-accelerator/tree/d32f315487a92659fcb80716505d211db81a096f/workspace/lakehouse/lh_silver.Lakehouse) lakehouse<br>[dw_gold](https://github.com/bennyaustin/fabric-accelerator/tree/d32f315487a92659fcb80716505d211db81a096f/workspace/warehouse/dw_gold.Warehouse/gold) datawarehouse|KQL Database [kdb_fabricEvents](https://github.com/bennyaustin/fabric-accelerator/tree/d32f315487a92659fcb80716505d211db81a096f/workspace/rti/eventhouse/kdb_fabricEvents.KQLDatabase), Kusto table **storageEvent**|

## 1.2 KQL Database [kdb_fabricEvents](https://github.com/bennyaustin/fabric-accelerator/tree/d32f315487a92659fcb80716505d211db81a096f/workspace/rti/eventhouse/kdb_fabricEvents.KQLDatabase)
The medallion layers for this RTI workload are implemented in this KQL database, which is located in Eventhouse [eh_fabricAccelerator](https://github.com/bennyaustin/fabric-accelerator/tree/d32f315487a92659fcb80716505d211db81a096f/workspace/rti/eventhouse/eh_fabricAccelerator.Eventhouse). 

|Bronze (Kusto table)|Update Policy Function|Silver(Kusto table)|Gold (kusto materialized view)|
|--------------------|---------------------|------------------|-----------------------------|
|workspaceEvent|expandWorkspaceEvents()|workspaceEventsExpanded|dailyAggWorkspaceEvents|
|jobEvent|expandJobEvents()|jobEventsExpanded|dailyAggJobEvents|
|storageEvent|expandStorageEvents()|storageEventsExpanded|dailyAggStorageEvents|

## 1.3 Real-Time Dashboard [fabricEventsDashboard](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/rti/dashboard/fabricEventsDashboard.KQLDashboard)
Data Activator alerts for notification are triggered from tiles in this dashboard.