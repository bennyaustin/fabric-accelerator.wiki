# Provisioning Cloud Resources

Bicep scripts to provision cloud resources available at [iac/bicep](https://github.com/bennyaustin/fabric-accelerator/tree/main/iac/bicep). The [main.bicep](https://github.com/bennyaustin/fabric-accelerator/blob/main/iac/bicep/main.bicep) calls these modules

* [audit](https://github.com/bennyaustin/fabric-accelerator/blob/main/iac/bicep/modules/audit.bicep) module creates an Azure DataLake Storage Gen2 Storage account and a Log Analytics workspace for auditing purposes.
* [fabric-capacity](https://github.com/bennyaustin/fabric-accelerator/blob/main/iac/bicep/modules/fabric-capacity.bicep) creates a Fabric SKU in Azure.
* [keyvault](https://github.com/bennyaustin/fabric-accelerator/blob/main/iac/bicep/modules/keyvault.bicep) module creates a keyvault and manages access policies
* [purview](https://github.com/bennyaustin/fabric-accelerator/blob/main/iac/bicep/modules/purview.bicep) module creates a reference to a new or existing Microsoft Purview instance for Data Governance purposes. 
* [sqldb](https://github.com/bennyaustin/fabric-accelerator/blob/main/iac/bicep/modules/sqldb.bicep) module creates a Azure SQL database for managing the ELT Framework metadata
