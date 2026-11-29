# AZ-104 Lab 03 — Manage Azure Resources by Using ARM Templates, PowerShell, CLI & Bicep

🌐 **Language:** **English** | [Español](README.es.md)  
🧹 **Cleanup Guide:** [cleanup.md](cleanup.md)

## Overview

This lab demonstrates Infrastructure as Code (IaC) and multi-tool resource management in Microsoft Azure by provisioning five **Managed Disks** inside a single Resource Group (`az104-rg3`) using five distinct deployment approaches: **Exported ARM Template**, **ARM Template Deployment**, **Azure PowerShell**, **Azure CLI**, and **Azure Bicep**.

## Architecture & Lab Scope

| Parameter | Value |
| :--- | :--- |
| **Subscription** | `Azure subscription 1` |
| **Resource Group** | `az104-rg3` (`East US`) |
| **Deployment Mode** | `Incremental` |
| **Disks 1–4 (`az104-disk1` to `az104-disk4`)** | `32 GiB` · `Standard_LRS` (Standard HDD) |
| **Disk 5 (`az104-disk5`)** | `32 GiB` · `StandardSSD_LRS` (Standard SSD via Bicep) |

---

## Lab Tasks & Evidence

### Task 1 — Provision Initial Disk & Export ARM Template (`az104-disk1`)
Created the resource group `az104-rg3` (`East US`) and deployed `az104-disk1` (`32 GiB`, `Standard_LRS`), then inspected and exported its declarative JSON definition from **Automation → Export template** in the Azure Portal.

```bash
az group create --name az104-rg3 --location eastus -o table

az disk create \
  --resource-group az104-rg3 \
  --name az104-disk1 \
  --location eastus \
  --size-gb 32 \
  --sku Standard_LRS
```

![Export ARM template for az104-disk1](screenshots/lab03_01_disk1_export_template.jpg)

---

### Task 2 — Deploy Managed Disk Using Parameterized ARM Template (`az104-disk2`)
Authored reusable `template.json` and `parameters.json` files separating resource structure from input values, deployed `az104-disk2` (`arm-deploy-disk2`), and verified the deployment record in **az104-rg3 → Settings → Deployments**.

```bash
az deployment group create \
  --name arm-deploy-disk2 \
  --resource-group az104-rg3 \
  --template-file template.json \
  --parameters parameters.json
```

![ARM template deployment status for az104-disk2](screenshots/lab03_02_portal_arm_deployment_disk2.jpg)

---

### Task 3 — Deploy ARM Template via Azure PowerShell (`az104-disk3`)
Updated `parameters.json` to target `az104-disk3`, executed an incremental deployment with `New-AzResourceGroupDeployment` (`ps-deploy-disk3`) in Azure Cloud Shell (PowerShell), and validated all three existing disks with `Get-AzDisk`.

```powershell
New-AzResourceGroupDeployment `
  -Name 'ps-deploy-disk3' `
  -ResourceGroupName 'az104-rg3' `
  -TemplateFile './template.json' `
  -TemplateParameterFile './parameters.json'

Get-AzDisk -ResourceGroupName 'az104-rg3' |
  Select-Object Name, Location, DiskSizeGB, @{N='SKU';E={$_.Sku.Name}} |
  Format-Table -AutoSize
```

![PowerShell ARM deployment for az104-disk3](screenshots/lab03_03_powershell_deployment_disk3.jpg)

---

### Task 4 — Deploy ARM Template via Azure CLI (`az104-disk4`)
Reused the same `template.json` with an updated parameter value for `az104-disk4`, ran `az deployment group create` (`cli-deploy-disk4`), and verified four provisioned disks via `az disk list`.

```bash
az deployment group create \
  --name cli-deploy-disk4 \
  --resource-group az104-rg3 \
  --template-file ./template.json \
  --parameters ./parameters.json

az disk list \
  --resource-group az104-rg3 \
  --query '[].{Name:name, Location:location, SKU:sku.name}' \
  -o table
```

![Azure CLI ARM deployment for az104-disk4](screenshots/lab03_04_cli_deployment_disk4.jpg)

---

### Task 5 — Deploy Managed Disk Using Azure Bicep (`az104-disk5`)
Defined `azuredeploydisk.bicep` with `skuName = 'StandardSSD_LRS'` and `diskSizeGB = 32`, deployed `az104-disk5` (`bicep-deploy-disk5`), and validated all five managed disks in `az104-rg3` confirming the SKU upgrade on `az104-disk5`.

```bicep
param managedDiskName string = 'az104-disk5'
param location string = resourceGroup().location
param skuName string = 'StandardSSD_LRS'
param diskSizeGB int = 32

resource managedDisk 'Microsoft.Compute/disks@2023-04-02' = {
  name: managedDiskName
  location: location
  sku: {
    name: skuName
  }
  properties: {
    creationData: {
      createOption: 'Empty'
    }
    diskSizeGB: diskSizeGB
  }
}
```

```bash
az deployment group create \
  --name bicep-deploy-disk5 \
  --resource-group az104-rg3 \
  --template-file ./azuredeploydisk.bicep

az disk list \
  --resource-group az104-rg3 \
  --query '[].{Name:name, Location:location, SizeGB:(diskSizeGB || diskSizeGb), SKU:sku.name}' \
  -o table
```

![Azure Bicep deployment for az104-disk5](screenshots/lab03_05_bicep_deployment_disk5.jpg)

---

## Key Takeaways for AZ-104
- **Declarative Reusability:** Separating `template.json` from `parameters.json` enables repeatable deployments across environments (Dev/QA/Prod) without editing core resource definitions.
- **Incremental vs. Complete Deployment Mode:** Default `Incremental` deployments leave unchanged resources in the target Resource Group untouched; `Complete` mode deletes any resource in the Resource Group not declared in the template.
- **ARM JSON vs. Bicep:** Bicep compiles transparently into standard ARM JSON during deployment (`az deployment group create` / `New-AzResourceGroupDeployment`) while offering cleaner syntax, native type validation, and easier maintenance.
- **Cloud Shell Context:** Ephemeral Cloud Shell sessions can reset local files when switching shells via the toolbar; executing `az` commands directly inside PowerShell (or keeping templates in persistent storage) preserves working files across tasks.

## Cleanup
All five managed disks and `az104-rg3` were removed after validation. See [cleanup.md](cleanup.md) for verification evidence and commands.
