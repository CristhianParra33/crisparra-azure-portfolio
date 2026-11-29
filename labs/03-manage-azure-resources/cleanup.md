# AZ-104 Lab 03 — Resource Cleanup Guide

🌐 **Language:** **English** | [Español](cleanup.es.md)  
📘 **Lab Guide:** [README.md](README.md)

## Overview

To prevent ongoing Azure storage charges for the five provisioned Managed Disks and keep the subscription clean, the `az104-rg3` Resource Group and all child resources were deleted after validation, along with the temporary template files created in Azure Cloud Shell.

## Resources Removed

| Resource | Name | Scope / Location |
| :--- | :--- | :--- |
| **Managed Disks (`Standard_LRS`, 32 GiB)** | `az104-disk1` to `az104-disk4` | `az104-rg3` (`East US`) |
| **Managed Disk (`StandardSSD_LRS`, 32 GiB)** | `az104-disk5` | `az104-rg3` (`East US`) |
| **Resource Group** | `az104-rg3` | `Azure subscription 1` (`East US`) |
| **Cloud Shell Working Directory** | `~/lab03` (`template.json`, `parameters.json`, `azuredeploydisk.bicep`) | Azure Cloud Shell |

---

## Cleanup Steps (Azure CLI / Cloud Shell)

### 1. Delete the Resource Group (and All 5 Managed Disks)
```bash
az group delete \
  --name az104-rg3 \
  --yes \
  --no-wait
```

### 2. Remove Temporary Local Template Files
**PowerShell (Cloud Shell):**
```powershell
Set-Location ~
Remove-Item -Recurse -Force ~/lab03
```

**Bash (Cloud Shell):**
```bash
cd ~ && rm -rf ~/lab03
```

---

## Cleanup Steps (Azure Portal Alternative)
1. Open **Resource groups** in the Azure Portal.
2. Select **`az104-rg3`** → **Overview** → **Delete resource group**.
3. Type `az104-rg3` to confirm and click **Delete**.

---

## Verification

Confirm via Azure CLI that the Resource Group no longer exists (`false`):
```bash
az group exists --name az104-rg3
```

![Resource groups cleanup verification](screenshots/lab03_06_cleanup.jpg)
