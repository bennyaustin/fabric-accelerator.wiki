# Deploy the Fabric Accelerator

1. **Fork the Repository:** [github.com/bennyaustin/fabric-accelerator](https://github.com/bennyaustin/fabric-accelerator/wiki/github.com/bennyaustin/fabric-accelerator)

1. **Create a Service Principal:** Create or reuse an existing Service Principal. The Service Principal requires Contributor and User Access Administrator roles to the subscription. Take note of the Application (client) ID, Object ID and the secret, as they will be used later <sup>[1](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal)</sup>.

1. **Fabric Connection to Wide World Importers:** This accelerator uses Wide World Importer database as a sample as well as mirroring data source. 
> * If you don't already have it, install Wide World Importers<sup>[2](https://learn.microsoft.com/en-us/sql/samples/wide-world-importers-oltp-install-configure?view=sql-server-ver16#azure-sql-database)</sup> as Azure SQL database. A serverless compute tier with 0.5-1 vCore and 3GB of storage would be sufficient.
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
> 1. OneLake settings: Users can access data stored in OneLake with apps external to Fabric (mirroring requirement)

5. **GitHub Repository Secrets:** In your forked repository, create the following repository secrets: <sup>[4](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets#creating-secrets-for-a-repository)</sup>

> - **ACTION_SPN_CLIENTID**: Client/Application ID of the Service Principal.
> - **ACTION_SPN_SECRET**: Service Principal Secret.
> - **AZURE_RG**: Resource Group where the Fabric capacity in Azure will be provisioned. 
> - **SUBSCRIPTION_ID**: ID of the Azure Subscription where the resources will be provisioned.
> - **TENANT_ID**: ID of the Entra Tenant where the resources will be provisioned.

6. **Deploy Fabric Accelerator:** From your forked repository, navigate to Actions and select the **Deploy Fabric Accelerator** workflow. Click the [deploy-fabric-accelerator.yml](https://github.com/bennyaustin/fabric-accelerator/blob/main/.github/workflows/deploy-fabric-accelerator.yml). Edit and update the following env variables to look like the one below:
> *   FABRIC_CAPACITY_NAME: Name of the Fabric capacity. Specify an existing capacity or provide a name for a new one to be created during deployment.
> *   FABRIC_CAPACITY_LOCATION: Fabric Capacity region
> *   FABRIC_CAPACITY_SKU: Default is F2. Recommended F4.
> *   FABRIC_CAPACITY_ADMIN_ID: The _Object ID_ of the Service Principal. If using an existing Fabric capacity, add the Service Principal as Capacity Administrator
> *   RESOURCE_GROUP: Resource Group of the Fabric capacity.
> *   WORKSPACE_NAME: Workspace where the Fabric Accelerator will be deployed.
> *   WORKSPACE_ADMIN_ID: _Object ID_ of an Entra user or Security Group to be granted administrator rights for WOKSPACE_NAME
> *   WORKSPACE_ADMIN_TYPE: Specify _user_ or _group_ depending on type of WORKSPACE_ADMIN_ID
> *   FABRIC_SQL_DB_NAME: Name of ELT metadata database. Default: controldb-fabric-accelerator.
> *   BRONZE_LH: Bronze Lakehouse Name. Default: bronze_fabric_accelerator
> *   SILVER_LH: Silver Lakehouse Name. Default: silver_fabric_accelerator
> *   GOLD_DW: Gold Datawarehouse Name. Default: gold_fabric_accelerator
> *   WIDE_WORLD_IMPORTERS_CONNECTION_ID: Connect ID of Wide WOrld Importers from Step3

```yml
env:
  FABRIC_CAPACITY_NAME: fabricaccelerator
  FABRIC_CAPACITY_LOCATION: australiaeast
  FABRIC_CAPACITY_SKU: F2
  FABRIC_CAPACITY_ADMIN_ID: f307cb4e-10d6-440b-b3c1-6face6aca616
  RESOURCE_GROUP: rg-fabric-accelerator
  WORKSPACE_NAME: FabricAccelerator
  WORKSPACE_ADMIN_ID: 688ad7c8-d7bb-4f32-884a-05601c9762a2
  WORKSPACE_ADMIN_TYPE: user # valid values: user, group
  FABRIC_SQL_DB_NAME: controldb-fabric-accelerator
  BRONZE_LH: bronze_fabric_accelerator
  SILVER_LH: silver_fabric_accelerator
  GOLD_DW: gold_fabric_accelerator
  WIDE_WORLD_IMPORTERS_CONNECTION_ID: a0a57e51-5032-4e46-b0f0-493c9d2f51c9
```
Click _Run Workflow_ to start the deployment. It typically completes in 15–20 minutes. After completion, go to the workspace and enable high concurrency for notebooks<sup>[5](https://learn.microsoft.com/en-us/fabric/data-engineering/configure-high-concurrency-session-notebooks)</sup> and pipelines running multiple notebooks<sup>[6](https://learn.microsoft.com/en-us/fabric/data-engineering/configure-high-concurrency-session-notebooks-in-pipelines)</sup>

7. **Deploy controlDB objects:** Follow the instructions in [Deploy controlDB](https://github.com/bennyaustin/fabric-accelerator/wiki/03-Metadata%E2%80%90driven-Orchestration#deploy-controldb) to deploy ELT Framework database objects.

**The baseline deployment of the Fabric Accelerator is now complete.** 

You can now explore the features and extend them as needed. To get a good feel of how all these hang together, it's highly recommended to take a [quick look at the accelerator](09-Exploring-the-Accelerator) before taking the plunge.

Check out the video for an [overview](https://youtu.be/xuCPuezUm7E) of Fabric Accelerator.
