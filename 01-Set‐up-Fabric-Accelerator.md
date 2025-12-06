# Deploy the Fabric Accelerator

1. **Fork the Repository:** [github.com/bennyaustin/fabric-accelerator](https://github.com/bennyaustin/fabric-accelerator/wiki/github.com/bennyaustin/fabric-accelerator)

1. **Create a Service Principal**: Create or reuse an existing Service Principal. The Service Principal requires Contributor and User Access Administrator roles to the subscription. Take note of the Application (client) ID and the secret, as they will be used later <sup>[1](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal)</sup>.

1. **Wide World Importers**: This accelerator uses Wide World Importer database as a sample data source. 
> * If you don't already have it, install Wide World Importers<sup>[2](https://learn.microsoft.com/en-us/sql/samples/wide-world-importers-oltp-install-configure?view=sql-server-ver16#azure-sql-database)</sup> as Azure SQL database. An S0 DTU on Standard tier with 50GB would be sufficient.
> * Grant the Service Principal created earlier _db_owner_ permission to Wide World Importers using this SQL script
> ```sql
> CREATE USER [<service_principal>] FROM EXTERNAL PROVIDER
> GO
> EXEC sp_addrolemember 'db_owner', [<service_principal>]
> GO
> ```
> * From the Fabric portal, create connection to Wide World Importers. Authenticate using Service Principal method. Take note of the Connection ID, you will need this later. Grant _Owner_ permission to the Service Principal.