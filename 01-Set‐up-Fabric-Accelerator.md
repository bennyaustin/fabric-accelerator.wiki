# Deploy the Fabric Accelerator

1. **Fork the Repository:** [github.com/bennyaustin/fabric-accelerator](https://github.com/bennyaustin/fabric-accelerator/wiki/github.com/bennyaustin/fabric-accelerator)

1. **Create a Service Principal:** Create or reuse an existing Service Principal. The Service Principal requires Contributor and User Access Administrator roles to the subscription. Take note of the Application (client) ID and the secret, as they will be used later <sup>[1](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal)</sup>.

1. **Fabric Connection to Wide World Importers:** This accelerator uses Wide World Importer database as a sample data source. 
> * If you don't already have it, install Wide World Importers<sup>[2](https://learn.microsoft.com/en-us/sql/samples/wide-world-importers-oltp-install-configure?view=sql-server-ver16#azure-sql-database)</sup> as Azure SQL database. An S0 DTU on Standard tier with 50GB would be sufficient.
> * Grant the Service Principal created earlier _db_owner_ permission to Wide World Importers using this SQL script
> ```sql
> CREATE USER [<service_principal>] FROM EXTERNAL PROVIDER
> GO
> EXEC sp_addrolemember 'db_owner', [<service_principal>]
> GO
> ```
> * From the Fabric portal, create connection to Wide World Importers. Authenticate using Service Principal method. Take note of the Connection ID, you will need this later. Grant _Owner_ permission to the Service Principal.

4. **Fabric Tenant Settings:** Login to Fabric portal as Fabric administrator and enable the following tenant settings: <sup>[3](https://learn.microsoft.com/en-us/fabric/admin/about-tenant-settings#how-to-get-to-the-tenant-settings)</sup>
> 1. Microsoft Fabric: Users can create Fabric Items
> 1. Workspace settings: Create Workspaces
> 1. Developer settings: Service principals can create workspaces, connections, and deployment pipelines
> 1. Developer settings: Service principals can call Fabric public APIs
> 1. Admin API settings: Service principals can access read-only admin APIs
> 1. Admin API settings: Service principals can access admin APIs used for updates

5. **GitHub Repository Secrets:** In your forked repository, create the following repository secrets: <sup>[4](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets#creating-secrets-for-a-repository)</sup>

> - **ACTION_SPN_CLIENTID**: Client/Application ID of the Service Principal.
> - **ACTION_SPN_SECRET**: Service Principal Secret.
> - **AZURE_RG**: Resource Group where the Fabric capacity in Azure will be provisioned. 
> - **SUBSCRIPTION_ID**: ID of the Azure Subscription where the resources will be provisioned.
> - **TENANT_ID**: ID of the Entra Tenant where the resources will be provisioned.

