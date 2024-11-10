# Steps to set-up the Fabric Accelerator

1. Clone or Fork the repository [github.com/bennyaustin/fabric-accelerator](github.com/bennyaustin/fabric-accelerator)
2. Provision Fabric Capacity and related cloud resources by running GitHub Action Workflow [iac-fabric-dataplatform.yml](https://github.com/bennyaustin/fabric-accelerator/blob/main/.github/workflows/iac-fabric-dataplatform.yml). Follow instructions in [Infrastructure as Code (IaC) Bicep](https://github.com/bennyaustin/fabric-accelerator/wiki/07-IaC-Bicep) to configure and run the GitHub Action Workflow.
3. Create a workspace from your Fabric portal - [fabric.microsoft.com](fabric.microsoft.com). [Assign](https://learn.microsoft.com/en-us/fabric/get-started/workspaces#license-mode) Fabric capacity created in step 2 to your workspace 
4. [Connect Git repo](https://learn.microsoft.com/en-us/fabric/cicd/git-integration/git-get-started?tabs=github%2CGitHub%2Ccommit-to-git#connect-a-workspace-to-a-git-repo) to your workspace. Set your preferred branch and Git folder as *workspace*. Connect and Sync.
5. From your Fabric workspace, Sync Updates to get the latest version of the accelerator artifacts
6. Update connection string from Settings --> Manage Connections and Gateways

# Steps to Set Up the Fabric Accelerator

1. **Clone or Fork the Repository**: Start by cloning or forking the repository from [github.com/bennyaustin/fabric-accelerator](github.com/bennyaustin/fabric-accelerator).
2. **Provision Fabric Capacity**: Run the GitHub Action Workflow [iac-fabric-dataplatform.yml](https://github.com/bennyaustin/fabric-accelerator/blob/main/.github/workflows/iac-fabric-dataplatform.yml) to provision Fabric Capacity and related cloud resources. Follow the instructions in [Infrastructure as Code (IaC) Bicep](https://github.com/bennyaustin/fabric-accelerator/wiki/07-IaC-Bicep) to configure and execute the workflow.
3. **Create a Workspace**: From your Fabric portal at [fabric.microsoft.com](fabric.microsoft.com), create a new workspace. Assign the Fabric capacity created in step 2 to your workspace <sup>[1](https://learn.microsoft.com/en-us/fabric/get-started/workspaces#license-mode)</sup>.
4. **Connect Git Repository**: Connect your workspace to a Git repository <sup>[2](https://learn.microsoft.com/en-us/fabric/cicd/git-integration/git-get-started?tabs=github%2CGitHub%2Ccommit-to-git#connect-a-workspace-to-a-git-repo)</sup>. Set your preferred branch and Git folder as *workspace*, then connect and sync.
5. **Sync Updates**: From your Fabric workspace, sync updates to get the latest version of the accelerator artifacts.
6. **Update Connection String**: Update the connection string by navigating to Settings --> Manage Connections and Gateways.

