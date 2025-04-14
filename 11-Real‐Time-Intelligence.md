# 1. Fabric Events Monitoring and Alerting

Fabric items created to implement [observability](https://github.com/bennyaustin/fabric-accelerator/wiki/10-Monitoring-and-Alerts-using-Fabric-Events) in data platforms using Fabric Events

## 1.1 EventStream [es_fabricEvents](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/es_fabricEvents.Eventstream)

|Connector|Data source|Destination|
|---------|-----------|--------------------|
|Fabric Workspace Item Events| The default workspace for this accelerator|KQL Database [kdb_fabricEvents](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/kdb_fabricEvents.KQLDatabase), Kusto table **workspaceEvent**|
|Fabric Job Events|Master ETL ASQL data pipeline<br> Optimize DeltaLake Tables Spark notebook|KQL Database [kdb_fabricEvents](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/kdb_fabricEvents.KQLDatabase), Kusto table **jobEvent**|
|Fabric OneLake Events|lh_bronze lakehouse<br>lh_silver lakehouse<br>dw_gold datawarehouse|KQL Database [kdb_fabricEvents](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/kdb_fabricEvents.KQLDatabase), Kusto table **storageEvent**|

## 1.2 KQL Database [kdb_fabricEvents](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/kdb_fabricEvents.KQLDatabase)
KQL database is located in Eventhouse [eh_fabricAccelerator](https://github.com/bennyaustin/fabric-accelerator/tree/main/workspace/eh_fabricAccelerator.Eventhouse). The medallion layers for this RTI workload is implemented here.

|Connector|Data source|Bronze (Kusto table)|Update Policy Function|Silver(Kusto table)|Gold (kusto materialized view)|
|---------|-----------|--------------------|---------------------|------------------|-----------------------------|
|Fabric Workspace Item Events| The default workspace for this accelerator|workspaceEvent|expandWorkspaceEvents()|workspaceEventsExpanded|dailyAggWorkspaceEvents|
|Fabric Job Events|Master ETL ASQL data pipeline<br> Optimize DeltaLake Tables Spark notebook|jobEvent|expandJobEvents()|jobEventsExpanded|dailyAggJobEvents|
|Fabric OneLake Events|lh_bronze lakehouse<br>lh_silver lakehouse<br>dw_gold datawarehouse|storageEvent|expandStorageEvents()|storageEventsExpanded|dailyAggStorageEvents|