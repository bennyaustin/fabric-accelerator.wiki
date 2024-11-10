# Provisioning Cloud Resources

Bicep scripts to provision cloud resources available at [iac/bicep](https://github.com/bennyaustin/fabric-accelerator/tree/main/iac/bicep). The [main.bicep](https://github.com/bennyaustin/fabric-accelerator/blob/main/iac/bicep/main.bicep) calls these modules

* [fabric-capacity](https://github.com/bennyaustin/fabric-accelerator/blob/main/iac/bicep/modules/fabric-capacity.bicep) creates a Fabric SKU in Azure.
* [sqldb](https://github.com/bennyaustin/fabric-accelerator/blob/main/iac/bicep/modules/sqldb.bicep) module creates a Azure SQL database for managing the ELT Framework metadata
* [keyvault](https://github.com/bennyaustin/fabric-accelerator/blob/main/iac/bicep/modules/keyvault.bicep) module creates a keyvault and manages access policies
* [purview](https://github.com/bennyaustin/fabric-accelerator/blob/main/iac/bicep/modules/purview.bicep) module creates a reference to a new or existing Microsoft Purview instance for Data Governance purposes. 
* [audit](https://github.com/bennyaustin/fabric-accelerator/blob/main/iac/bicep/modules/audit.bicep) module creates an Azure DataLake Storage Gen2 Storage account and a Log Analytics workspace for auditing purposes.

# GitHub Action
The GitHub action [workflows/iac-fabric-dataplatform.yml](https://github.com/bennyaustin/fabric-accelerator/blob/main/.github/workflows/iac-fabric-dataplatform.yml) triggers the IaC bicep. 

**Pre-Requisite:** 
Create a Service Principal with contributor access to resource group <sup>[1](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal)</sup>

This GitHub action requires these Repository Secrets

Git repository ->Settings ->Security-> Secrets and Variables -> Actions-> Repository Secrets

* ACTION_SPN_CLIENTID - Client/Application ID of Service Principal. 
* ACTION_SPN_SECRET - Service Principal Secret
* AZURE_RG - Resource Group where the cloud resources will be provisioned. The Service Principal requires a contributor access to this resource group.
* SUBSCRIPTION_ID - ID of Azure Subscription where the resources will be provisioned
* TENANT_ID - ID of Entra Tenant where the resources will be provisioned
