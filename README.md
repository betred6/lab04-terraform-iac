# Lab 04 — Infrastructure as Code with Terraform

Deployed Azure infrastructure from a single Terraform configuration file in Azure Cloud Shell — no portal clicking. Built a resource group, virtual network, and subnet, then added a Network Security Group to the live environment and watched Terraform change only the new resource. Tore everything down with one command.

## Business Problem

Clicking through the Azure portal does not scale: manual builds are slow, inconsistent between environments, and impossible to review or roll back. Infrastructure as Code fixes this — the environment is described in a version-controlled text file, reviewed with `terraform plan` before anything changes, and recreated identically anywhere. This is how production Azure environments are managed at scale.

## What Was Built

| Resource | Name | Details |
|---|---|---|
| Resource Group | `rg-lab04-tf-betre` | East US |
| Virtual Network | `vnet-terraform` | 10.0.0.0/16 |
| Subnet | `snet-backend` | 10.0.1.0/24 (251 available IPs) |
| Network Security Group | `nsg-web` | Added in Phase 5 to the live environment |

Provider: `hashicorp/azurerm` ~> 3.0, run in Azure Cloud Shell (Bash).

## Workflow

1. `terraform init` — downloaded the azurerm provider plugin
2. `terraform plan` — preview: **3 to add, 0 to change, 0 to destroy**
3. `terraform apply` — **Apply complete! Resources: 3 added**
4. Verified in the portal: resource group, VNet, and `snet-backend` subnet
5. Added the `nsg-web` NSG block to `main.tf`, then `terraform plan` showed **1 to add, 0 to change, 0 to destroy** — Terraform isolated only the new resource and left the running environment untouched
6. `terraform apply` — **1 added, 0 changed, 0 destroyed**
7. `terraform destroy` — **Destroy complete! Resources: 4 destroyed**

## Screenshots

Resource group with the Terraform-deployed VNet:

![Resource group](screenshots/01-resource-group.png)

Subnet `snet-backend` (10.0.1.0/24):

![Subnet](screenshots/02-subnet.png)

Destroy plan (4 to destroy) and completion:

![Destroy complete](screenshots/03-destroy-complete.png)

## Key Lessons Learned

- **Terraform is declarative** — the file describes *what* should exist, not the steps. References between resources (e.g. the VNet using the resource group's location) create dependencies, and Terraform resolves creation order automatically.
- **The state file is Terraform's memory.** `terraform.tfstate` records everything Terraform created. Plan compares the config against state, which is why adding the NSG showed only 1 to add instead of rebuilding all 4 resources.
- **Always run plan before apply.** Plan is read-only and shows exactly what will change — in a real project this prevents accidentally modifying or destroying live resources.
- **Destroy from the project folder.** Running `terraform destroy` from the home directory destroyed 0 resources because there was no state file there. The command must run where `main.tf` and the state live (`~/terraform-lab`).
- **Use `terraform destroy`, not portal deletion.** Deleting in the portal leaves the state file believing resources still exist, and the next plan errors. Destroy keeps state and Azure in sync.

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `Destroy complete! Resources: 0 destroyed` | Ran destroy outside the project folder — no state file found | `cd ~/terraform-lab` and run destroy there |
| `terrafrom: command not found` | Typo | `terraform` |
| Resource group already exists | Name collision from a previous attempt | Use a unique name or delete the old group first |

## Production Notes / What I Would Do Differently

- Store state remotely (Azure Storage backend) with locking, so a team shares one source of truth instead of a local state file in Cloud Shell.
- Split config into `variables.tf` / `outputs.tf` and use variables for names, location, and CIDR ranges instead of hardcoding.
- Add actual NSG rules and associate the NSG with the subnet — here it was created empty to demonstrate incremental change.
- Pin the exact provider version and commit `.terraform.lock.hcl`; never commit state files.

## Cleanup

All 4 resources destroyed with `terraform destroy` on Dec 13, 2026. No Azure cost running.
