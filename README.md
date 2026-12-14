# CI/CD Azure DevOps Pipelines with Terraform

Deploy parameterized Linux App Service infrastructure to Azure through Azure DevOps build and release definitions backed by Terraform templates.

## Introduction

This repository connects Azure DevOps CI/CD exports with Terraform infrastructure templates. It provides several Azure hosting layouts for development, quality assurance, staging, production, and optional back-end/front-end deployments.

The build definition prepares a selected Terraform template, replaces project metadata tokens, and publishes it as a build artifact. The release definition downloads that artifact, installs Terraform 0.12.9, and runs `init`, `plan`, and `apply -auto-approve` through an Azure Resource Manager service connection.

## Key Features

- Seven Terraform templates for different App Service and database layouts.
- 2, 3, or 4 App Service environments for standard deployments.
- Separate back-end and front-end App Services in the BE/FE template.
- Optional Azure Database for MySQL in the `1DB` variants.
- Azure DevOps build-time token replacement with `#{Proyecto}#`, `#{Solicitante}#`, and `#{Fecha}#`.
- Build artifact publication and tag-triggered release deployment.
- Azure resource tags for project, requester, and creation date.

> [!NOTE]
> The repository uses Terraform 0.12 syntax and AzureRM provider syntax from approximately 2019. Validate compatibility before using it with current Terraform or Azure tooling.

> [!WARNING]
> One or more `1DB` templates contain a literal database administrator password and example database connection values. Replace all sample credentials before deployment and never commit real secrets.

## Architecture and Execution Flow

![Azure DevOps and Terraform pipeline architecture](iac-ado-pipeline.png)

```mermaid
flowchart LR
    T[Terraform template] -->|Copy as main.tf| B[Azure DevOps build definition]
    B -->|Replace #{...}# tokens| P[Prepared artifact]
    P -->|Publish TerraformBuild artifact| R[Azure DevOps release definition]
    R -->|terraform init| I[Initialized configuration]
    I -->|terraform plan| PL[Deployment plan]
    PL -->|terraform apply -auto-approve| A[Azure resources]
```

### Build pipeline

The build definition named `TerraformBuild` runs on a Windows 2019 hosted agent:

1. Adds the `TerraformBuild` build tag.
2. Sets `Fecha` to the current date in `yyyy/MM/dd` format.
3. Replaces tokens in `main.tf`.
4. Copies `main.tf` to `$(Build.ArtifactStagingDirectory)/TerraformCopiedFiles`.
5. Publishes the folder as the `TerraformBuild` build artifact.

### Release pipeline

The release definition named `TerraformRelease` creates a `TerraformIaC` environment and can trigger when a build tagged `TerraformBuild` is available.

It then:

1. Downloads the artifact containing `main.tf`.
2. Installs Terraform 0.12.9.
3. Runs `terraform init`.
4. Runs `terraform plan`.
5. Runs `terraform apply -auto-approve`.

## Installation and Setup

### Prerequisites

- An Azure subscription.
- An Azure DevOps organization and project.
- Azure DevOps permissions for build definitions, release definitions, agent queues, and service connections.
- An Azure Resource Manager service connection for Terraform.
- Permission to create resource groups, storage accounts, App Service plans, App Services, and MySQL servers where applicable.
- Terraform 0.12.9 for the original release workflow, or a compatible and reviewed replacement.

### Prepare a Terraform template

Choose a template from [IAC-TFM-FILES](IAC-TFM-FILES/) based on the required App Service count and database option.

The build definition expects the selected Terraform file to be named `main.tf`.

```powershell
Copy-Item ".\IAC-TFM-FILES\TFM-LNX-2AS-0DB.tf" ".\main.tf"
```

The build variables and tokens are:

| Variable or token | Purpose | Source |
| --- | --- | --- |
| `Proyecto` / `#{Proyecto}#` | Project name used in Azure resource names and tags | Build variable |
| `Solicitante` / `#{Solicitante}#` | Requester name used in Azure resource tags | Build variable |
| `Fecha` / `#{Fecha}#` | Creation date used in Azure resource tags | Set by the build pipeline |

The `Proyecto` build variable defaults to `devops`, while `Solicitante` and `Fecha` are present in the exported build definition.

### Import the Azure DevOps definitions

1. Import or recreate [TerraformBuild.json](IAC-ADO-PIPELINES/TerraformBuild.json) as a build definition.
2. Update the repository, default branch, and agent pool references for your Azure DevOps project.
3. Set `Proyecto` for the deployment topology.
4. Ensure the build pipeline processes a file named `main.tf`.
5. Import or recreate [TerraformRelease.json](IAC-ADO-PIPELINES/TerraformRelease.json) as a release definition.
6. Configure the Azure Resource Manager service connection used by the Terraform tasks.
7. Use the `TerraformBuild` artifact and `TerraformBuild` build tag as the release inputs.

> [!IMPORTANT]
> Update or replace any Azure DevOps organization, project, repository, queue, and service connection identifiers copied from the exported JSON files.

### Run Terraform locally

Copy a template to `main.tf`, replace the `#{...}#` tokens, and authenticate with Azure before running:

```bash
terraform init
terraform plan
terraform apply
```

The repository does not provide a backend configuration or `.tfvars` files. Any remote state, variable, or authentication configuration must be supplied externally.

## Project Structure

| Path | Description |
| --- | --- |
| [IAC-ADO-PIPELINES](IAC-ADO-PIPELINES/) | Exported Azure DevOps build and release JSON definitions. |
| [IAC-ADO-PIPELINES/TerraformBuild.json](IAC-ADO-PIPELINES/TerraformBuild.json) | Build pipeline that tags, tokenizes, copies, and publishes Terraform. |
| [IAC-ADO-PIPELINES/TerraformRelease.json](IAC-ADO-PIPELINES/TerraformRelease.json) | Release pipeline that installs Terraform and deploys Azure resources. |
| [IAC-TFM-FILES](IAC-TFM-FILES/) | Parameterized AzureRM Terraform templates. |
| [iac-ado-pipeline.png](iac-ado-pipeline.png) | Architecture image for the Azure DevOps/Terraform flow. |
| [AGENTS](AGENTS/) | Repository-specific README generation instructions. |
| [README-OLD.md](README-OLD.md) | The repository's previous short overview. |

<details>
<summary>Terraform template catalog</summary>

| Template | App Services | Database |
| --- | --- | --- |
| [TFM-LNX-2AS-0DB.tf](IAC-TFM-FILES/TFM-LNX-2AS-0DB.tf) | Development and production | None |
| [TFM-LNX-2AS-1DB.tf](IAC-TFM-FILES/TFM-LNX-2AS-1DB.tf) | Development and production | Azure Database for MySQL |
| [TFM-LNX-3AS-0DB.tf](IAC-TFM-FILES/TFM-LNX-3AS-0DB.tf) | Development, staging, and production | None |
| [TFM-LNX-3AS-1DB.tf](IAC-TFM-FILES/TFM-LNX-3AS-1DB.tf) | Development, staging, and production | Azure Database for MySQL |
| [TFM-LNX-4AS-0DB.tf](IAC-TFM-FILES/TFM-LNX-4AS-0DB.tf) | Development, QA, staging, and production | None |
| [TFM-LNX-4AS-1DB.tf](IAC-TFM-FILES/TFM-LNX-4AS-1DB.tf) | Development, QA, staging, and production | Azure Database for MySQL |
| [TFM-LNX-4AS-BEFE-0DB.tf](IAC-TFM-FILES/TFM-LNX-4AS-BEFE-0DB.tf) | Development and production, split into back-end and front-end | None |

</details>

## Core Functionality and Usage Examples

### Shared Azure resources

Every Terraform template creates these core resource types:

| Terraform resource | Purpose |
| --- | --- |
| `azurerm_resource_group.main` | Resource group in `eastus` with project metadata tags. |
| `azurerm_storage_account.main` | Standard, locally redundant storage account. |
| `azurerm_app_service_plan.main` | Linux App Service plan using `Free` tier and `F1` size. |
| `azurerm_app_service.*` | Environment-specific Linux App Services using LocalGit SCM. |

The App Service templates use a 32-bit worker process and set the .NET framework version to `v4.0`.

### Optional MySQL resources

The `1DB` templates add:

| Terraform resource | Purpose |
| --- | --- |
| `azurerm_mysql_server.main` | MySQL 5.7 server with SSL enforcement and Basic `B_Gen5_2` sizing. |
| `azurerm_mysql_configuration.main` | Sets `interactive_timeout` to `600`. |

The database-enabled App Service templates add SQL Server connection-string blocks to the environment-specific App Services.

### Example build variables

```json
{
  "Proyecto": "devops",
  "Solicitante": "Example Requester",
  "Fecha": ""
}
```

`Fecha` is populated by the build pipeline before the token replacement task runs.

## Troubleshooting and FAQ

<details>
<summary>Terraform cannot find main.tf</summary>

The templates use descriptive filenames and do not include a file named `main.tf`. Copy or rename the selected template to `main.tf`, as required by the build and release JSON exports.

</details>

<details>
<summary>Token values remain unreplaced</summary>

Verify that `Proyecto`, `Solicitante`, and `Fecha` are available to the build pipeline. Confirm that the replacement task uses `#{` as the prefix and `}#` as the suffix.

</details>

<details>
<summary>The Azure release task cannot authenticate</summary>

Reconfigure `ConnectedServiceNameARM` in the Terraform init, plan, and apply tasks. Confirm that the selected service connection can manage every resource declared by the template.

</details>

<details>
<summary>A Terraform task fails due to provider or syntax changes</summary>

The templates require Terraform `>= 0.12.9` and AzureRM provider `>= 1.6.0`. Modernize provider registration and resource arguments before running them with current Terraform versions.

</details>

<details>
<summary>The MySQL password or connection string is exposed</summary>

Remove the literal password and example connection data, use a secret variable or secret-management service, and rotate credentials that may have been deployed.

</details>

## Contributing

When adding or changing a template:

- Preserve the existing `TFM-LNX-*` naming convention.
- Document the App Service environments and database option in this README.
- Keep build-time tokens consistent across resource names and tags.
- Add no real subscription IDs, service connection IDs, credentials, or requester data.
- Validate with the intended Terraform and AzureRM versions.

## License

No license file is present in the repository, so a license cannot be verified. Use or redistribution requires agreement with the repository owner.
