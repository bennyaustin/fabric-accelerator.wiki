# Fabric Accelerator Architecture
The Fabric Accelerator uses a medallion architecture. The medallion layers can be configured as files, a lakehouse, or a data warehouse, allowing for seamless switching through configuration. In this setup, the bronze layer consists of files, the silver layer is a lakehouse, and the gold layer is a data warehouse.

![Architecture Diagram](https://github.com/bennyaustin/fabric-accelerator/blob/main/images/Architecture.png)