# ELT Framework
The [Extract Load Transform (ELT) framework](https://github.com/bennyaustin/elt-framework) is a metadata-driven orchestration tool designed for modern cloud data platforms. It simplifies ingestion and transformation pipelines, ensuring a consistent development experience and ease of maintenance. The framework supports batch ingestion and is extensively tested with Microsoft Fabric and Azure managed services like Azure Databricks and Azure Synapse. It uses an ANSI-compatible [control database](https://github.com/bennyaustin/elt-framework/tree/main/elt-framework/ControlDB) as the metadata repository.

# Key Features of ELT Framework
* **Configurable and Extendable:** Easily adapt the framework to meet specific needs.

* **Data Source Agnostic:** Ingest data from various sources such as databases, Delta Lake, REST API, flat files, JSON, XML, without storing connection strings as metadata.

* **Delta and Full Loads:** Support for both incremental and full data loads.

* **Re-run and Retry Capability:** Automatically handle failures without manual intervention.

* **In-built Audit Tracking:** Track data processing activities with built-in audit capabilities.

* **Extended Audit Capability:** Enhance audit tracking with Azure PaaS services like Diagnostic Logging.

* **Eliminates Manual Data Patching:** Streamline data processing by removing the need for manual interventions.

* **Data Lineage Support:** Maintain data lineage throughout the data lifecycle.

* **Level 1 and Level 2 Transformations:** Support for one-to-many and many-to-many transformations.

* **On-demand Pipeline and Transformation Management:** Enable or disable pipelines and transformations as needed.

To know more about ELT Framework, visit [ELT Framework Wiki](https://github.com/bennyaustin/elt-framework/wiki)

***
# Deploy controlDB

1. **Fork the Repository**: Start deploying controlDB objects by cloning or forking the repository from [github.com/bennyaustin/elt-framework](https://github.com/bennyaustin/elt-framework).

2. **Run the ControlDB Deployment**: The GitHub Action [bennyaustin/elt-framework/blob/main/.github/workflows/ControlDB-deployment.yml](https://github.com/bennyaustin/elt-framework/blob/main/.github/workflows/ControlDB-deployment.yml) executes the workflow to deploy controlDB objects.

**Pre-Requisites** 
* Create a blank Fabric SQL database as controlDB<sup>[1](https://learn.microsoft.com/en-us/fabric/database/sql/create)</sup>.
* Create <sup>[2](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal)</sup> or reuse an existing Service Principal. Take note of the Application (client) ID and the secret, they will be required later.
* Grant _db_owner_ permission to the Service Principal
```sql
CREATE USER [<service_principal>] FROM EXTERNAL PROVIDER
GO
EXEC sp_addrolemember 'db_owner', [<service_principal>]
GO
```

This GitHub Action requires the following repository secrets:

1. **CLIENT_ID**: Client/Application ID of the Service Principal.
1. **CLIENT_SECRET**: Service Principal Secret.
1. **SUBSCRIPTION_ID**: Azure Subscription ID of controlDB
1. **TENANT_ID**: Entra Tenant ID of controlDB
1. **CONTROLDB_CONNECTIONSTRING**: controlDB connection string in service principal authentication format<sup>[3](https://learn.microsoft.com/en-us/fabric/database/sql/connect#find-sql-connection-string)</sup>.
```
Data Source=<Fabric SQL Server>.database.fabric.microsoft.com,1433;Initial Catalog=<controlDB Name>;Multiple Active Result Sets=False;Connect Timeout=30;Encrypt=True;Trust Server Certificate=False;Authentication=Active Directory Service Principal;User Id=<Service Principal Client/Application ID>;Password=<Service Principal Secret>

```
Now, hit the Run Workflow on GitHub action [ControlDB-deployment.yml](https://github.com/bennyaustin/elt-framework/actions/workflows/ControlDB-deployment.yml) to deploy database objects.
