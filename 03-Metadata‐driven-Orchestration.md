# ELT Framework
The [Extract Load Transform (ELT) framework](https://github.com/bennyaustin/elt-framework) is a metadata-driven orchestration tool designed for modern cloud data platforms. It simplifies ingestion and transformation pipelines, ensuring a consistent development experience and ease of maintenance. The framework supports batch ingestion and is extensively tested with Microsoft Fabric and Azure managed services like Azure Databricks and Azure Synapse. It uses an ANSI-compatible [control database](https://github.com/bennyaustin/elt-framework/tree/main/elt-framework/ControlDB) as the metadata repository.

# Key Features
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

***
# Deploy controlDB

1. **Clone or Fork the Repository**: Start by cloning or forking the repository from [github.com/bennyaustin/elt-framework](https://github.com/bennyaustin/elt-framework).

2. **Run the ControlDB Deployment**: The GitHub Action [bennyaustin/elt-framework/blob/main/.github/workflows/ControlDB-deployment.yml](https://github.com/bennyaustin/elt-framework/blob/main/.github/workflows/ControlDB-deployment.yml) triggers the IaC Bicep scripts to deploy cloud resources. Hit the _Run Workflow_ on Provision Fabric Data Platform action to trigger the workflow.


**Pre-Requisite:** Create a Service Principal with Contributor and User Access Administrator roles to the subscription <sup>[1](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal)</sup>.

This GitHub Action requires the following repository secrets:

- **ACTION_SPN_CLIENTID**: Client/Application ID of the Service Principal.
- **ACTION_SPN_SECRET**: Service Principal Secret.
- **AZURE_RG**: Resource Group where the Fabric capacity in Azure will be provisioned. 
- **SUBSCRIPTION_ID**: ID of the Azure Subscription where the resources will be provisioned. The Service Principal requires Contributor and User Access Administrator roles to this subscription.
- **TENANT_ID**: ID of the Entra Tenant where the resources will be provisioned.

Hit the Run Workflow on GitHub action [ControlDB-deployment.yml](https://github.com/bennyaustin/elt-framework/actions/workflows/ControlDB-deployment.yml) to deploy database objects.


***
For more details, visit [ELT Framework Wiki](https://github.com/bennyaustin/elt-framework/wiki)
