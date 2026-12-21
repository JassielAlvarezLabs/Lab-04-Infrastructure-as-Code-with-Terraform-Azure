# Lab 04: Infrastructure as Code with Terraform

Deploying Azure infrastructure from a single configuration file using Terraform instead of the Azure portal. The lab covers the full Terraform lifecycle: init, plan, apply, an incremental change to a live environment, and destroy.

| | |
|---|---|
| **Difficulty** | Intermediate |
| **Time** | ~45 minutes |
| **Cloud** | Microsoft Azure (East US) |
| **Tools** | Terraform, Azure CLI (Command Line Interface), VS Code, PowerShell |

---

## Overview

Infrastructure as Code (IaC) means describing infrastructure in text files instead of clicking through a portal. Terraform reads the file, works out what needs to exist, and builds it.

In this lab I:

1. Wrote a Terraform configuration describing a Resource Group, a Virtual Network (VNet) and a Subnet
2. Deployed all three resources with `terraform init`, `terraform plan` and `terraform apply`
3. Verified the deployment in the Azure portal
4. Added a Network Security Group (NSG) to the running environment, and Terraform created only the new resource
5. Removed everything with `terraform destroy`

> The original lab runs in Azure Cloud Shell. I ran it locally in VS Code with Terraform and the Azure CLI installed on Windows, using `az login` to authenticate.

---

## Architecture

![Architecture diagram](architecture-diagram.png)

**How it works:** `main.tf` describes the resources. Terraform reads it, signs in to Azure through the Azure CLI, and deploys the resources in order (Resource Group, then VNet, then Subnet, then NSG). It saves a record of what exists in `terraform.tfstate`.

---

## Resources Deployed

| Resource | Name | Details |
|---|---|---|
| Resource Group | `rg-lab04-tf-jassiel` | East US |
| Virtual Network | `vnet-terraform` | Address space `10.0.0.0/16` |
| Subnet | `snet-backend` | Address prefix `10.0.1.0/24` |
| Network Security Group | `nsg-web` | Empty NSG, added to the live environment |

---

## Key Concepts

**Declarative infrastructure.** The configuration says *what* should exist ("a resource group called X in East US"), not *how* to build it. Terraform works out the steps.

**Automatic dependency order.** The VNet references `azurerm_resource_group.rg.name` and the Subnet references `azurerm_virtual_network.vnet.name`. From those references, Terraform knows to create the Resource Group first, then the VNet, then the Subnet.

**The state file.** After an apply, Terraform writes `terraform.tfstate`, its record of everything it created. Every plan compares the configuration against this file, which is how Terraform knows to change only what is different.

---

## Repository Structure

```
terraform-lab/
├── main.tf              # Terraform configuration (all resources)
├── .terraform.lock.hcl  # Locks the azurerm provider version
├── .gitignore           # Keeps state files and the provider cache out of Git
├── README.md
├── architecture-diagram.png
└── screenshots/
```

---

## Walkthrough

### Phase 1: Setup

```powershell
winget install Hashicorp.Terraform
winget install Microsoft.AzureCLI
az login
az account show
mkdir terraform-lab
cd terraform-lab
code main.tf
```

### Phase 2: Write the Configuration

The full configuration is in [`main.tf`](main.tf). It defines the azurerm provider (version `~> 3.0`) and the Resource Group, VNet and Subnet.

### Phase 3: Deploy

```powershell
terraform init    # Download the azurerm provider plugin
terraform plan    # Preview: Plan: 3 to add, 0 to change, 0 to destroy
terraform apply   # Build:   Apply complete! Resources: 3 added
```

![terraform init](screenshots/01-init.png)
![terraform plan](screenshots/02-plan.png)
![terraform apply](screenshots/03-apply.png)

### Phase 4: Verify in the Azure Portal

The Resource Group contains `vnet-terraform`, and `snet-backend` appears under the VNet's **Subnets** blade with prefix `10.0.1.0/24`. A subnet is a child of its VNet, so it does not show as its own item in the Resource Group list.

![Resource group in portal](screenshots/04-portal-rg.png)
![Subnet in portal](screenshots/05-portal-subnet.png)

### Phase 5: Add a Resource to a Live Environment

I added this block to the bottom of `main.tf` without changing anything else:

```hcl
resource "azurerm_network_security_group" "nsg" {
  name                = "nsg-web"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}
```

```powershell
terraform plan    # Plan: 1 to add, 0 to change, 0 to destroy
terraform apply   # Apply complete! Resources: 1 added
```

Terraform compared the updated configuration against the state file, saw that the three existing resources were unchanged, and created only the NSG.

![Plan showing 1 to add](screenshots/06-plan-nsg.png)
![NSG in portal](screenshots/07-portal-nsg.png)

### Phase 6: Destroy

```powershell
terraform destroy  # Plan: 0 to add, 0 to change, 4 to destroy
                   # Destroy complete! Resources: 4 destroyed
```

![terraform destroy](screenshots/08-destroy.png)

---

## Troubleshooting and Lessons Learned

| Problem | Cause | Fix |
|---|---|---|
| `resource: The term 'resource' is not recognized...` | HCL code was pasted into the PowerShell terminal instead of the file | Pressed `Ctrl+C` to exit the prompt, ran `code main.tf`, and pasted the code into the editor tab |
| Resource Group already exists | A group with the same name is left over from an earlier attempt | Delete it in the portal or give it a unique name in `main.tf` |
| Apply fails partway through | Temporary Azure API error | Re-run `terraform apply`; it retries only what failed |

**Why `terraform destroy` instead of deleting in the portal:** deleting resources by hand leaves the state file out of sync with Azure. `terraform destroy` removes the resources and updates the state in one step.

---

## Knowledge Check

**What does `terraform init` download, and why?**
The azurerm provider plugin. Terraform needs it to translate the configuration into Azure API calls.

**What is the difference between `plan` and `apply`?**
`plan` is a read-only preview of changes. `apply` carries them out after you confirm with `yes`.

**What is `terraform.tfstate`, and why not delete it?**
It is Terraform's record of the resources it manages. Without it, Terraform loses track of what already exists.

**Why did the plan show 1 to add (not 4) in Phase 5?**
The state file showed the Resource Group, VNet and Subnet already existed and were unchanged, so only the NSG was new.

**Why use `terraform destroy` instead of the portal?**
It keeps the state file and the real environment in sync.

---

## Skills Demonstrated

- Writing Terraform configuration in HCL (HashiCorp Configuration Language)
- Running the Terraform workflow: init, plan, apply and destroy
- Authenticating Terraform to Azure with the Azure CLI
- Azure networking basics: Resource Groups, VNets, Subnets and NSGs
- Making incremental changes to live infrastructure safely
- Keeping state files out of version control with `.gitignore`
