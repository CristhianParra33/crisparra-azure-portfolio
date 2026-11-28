# AZ-104 Lab 02b — Resource Cleanup Guide

🌐 **Language:** **English** | [Español](cleanup.es.md)  
📘 **Lab Guide:** [README.md](README.md)

## Overview

To prevent unnecessary Azure charges and keep the subscription clean, all governance controls and test resources deployed during Lab 02b must be removed in a specific order. Because the `az104-rg2` Resource Group is protected by a `Delete` lock (`rg-lock`), **the lock must be removed first** before deleting the Resource Group and its child Storage Account (`az104st02b2026`).

## Resources Removed

| Resource / Control | Name | Scope |
| :--- | :--- | :--- |
| **Resource Lock (`Delete`)** | `rg-lock` | `az104-rg2` |
| **Azure Policy Assignment (`Modify`)** | `Inherit the Cost Center tag and its value from the resource group if missing` | `Azure subscription 1/az104-rg2` |
| **Storage Account** | `az104st02b2026` | `az104-rg2` |
| **Resource Group** | `az104-rg2` | `Azure subscription 1` |

---

## Cleanup Steps (Azure CLI / Cloud Shell)

### 1. Remove the Delete Lock
```bash
az lock delete \
  --name rg-lock \
  --resource-group az104-rg2
