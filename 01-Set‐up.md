# Steps to Set-up the Fabric Accelerator

1. **Clone or Fork the Repository**: Start by cloning or forking the repository from [github.com/bennyaustin/fabric-accelerator](github.com/bennyaustin/fabric-accelerator).
2. **Provision Fabric Capacity**: Run the GitHub Action Workflow [iac-fabric-dataplatform.yml](https://github.com/bennyaustin/fabric-accelerator/blob/main/.github/workflows/iac-fabric-dataplatform.yml) to provision Fabric Capacity and related cloud resources. Follow the instructions in [Infrastructure as Code (IaC) Bicep](https://github.com/bennyaustin/fabric-accelerator/wiki/07-IaC-Bicep) to configure and execute the workflow.
3. **Create a Workspace**: From your Fabric portal at [fabric.microsoft.com](fabric.microsoft.com), create a new workspace. Assign the Fabric capacity created in step 2 to your workspace <sup>[1](https://learn.microsoft.com/en-us/fabric/get-started/workspaces#license-mode)</sup>.
4. **Connect Git Repository**: Connect your workspace to your Git repository <sup>[2](https://learn.microsoft.com/en-us/fabric/cicd/git-integration/git-get-started?tabs=github%2CGitHub%2Ccommit-to-git#connect-a-workspace-to-a-git-repo)</sup>. Set your preferred branch and Git folder as *workspace*, then connect and sync.
5. **Sync Updates**: From your Fabric workspace, sync updates to get the latest version of the accelerator artifacts in these workspace folders -  **lakehouse, notebook, pipeline, warehouse**.

6. **Update Connection String**: Update the data source connection string by navigating to Settings --> Manage Connections and Gateways.

