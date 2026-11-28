# AZ-104 Lab 02b — Manage Governance via Azure Policy

🌐 **Language:** **English** | [Español](README.es.md)  
🧹 **Cleanup Guide:** [cleanup.md](cleanup.md)

## Overview

This lab implements governance controls in Microsoft Azure using **Resource Tags**, **Azure Policy** (`Deny` and `Modify` effects with Managed Identity remediation), and **Resource Locks** (`Delete` lock inheritance) scoped to a dedicated Resource Group (`az104-rg2`).

## Architecture & Lab Scope

| Parameter | Value |
| :--- | :--- |
| **Subscription** | `Azure subscription 1` |
| **Resource Group** | `az104-rg2` (`East US`) |
| **Standard Tag** | `Cost Center: 000` |
| **Test Resource** | `az104st02b2026` (Storage Account, `Standard_LRS`, `East US`) |
| **Resource Lock** | `rg-lock` (`Delete` lock applied at Resource Group scope) |

---

## Lab Tasks & Evidence

### Task 1 — Create Resource Group and Apply Governance Tag
Created the resource group `az104-rg2` in `East US` and assigned the tag `Cost Center: 000` to establish a baseline for cost tracking and policy inheritance.

![Resource Group Tags](screenshots/lab02b_01_rg_tags.jpg)

---

### Task 2 — Enforce Tagging with Azure Policy (`Deny` Effect)
Assigned the built-in policy definition **`Require a tag and its value on resources`** scoped specifically to `Azure subscription 1/az104-rg2`:

- **Assignment Name:** `Require Cost Center tag and its value on resources`
- **Parameters:** `Tag Name = Cost Center`, `Tag Value = 000`
- **Custom Non-Compliance Message:** `Resource must have the Cost Center tag with value 000.`

![Require Tag Policy Assigned](screenshots/lab02b_02_policy_require_tag_assigned.jpg)

#### Validation Test (Blocked Deployment)
Attempted to deploy Storage Account `az104st02b2026` inside `az104-rg2` without any tags. Azure Policy intercepted the deployment at validation time and returned the custom non-compliance message.

![Policy Deny Validation Error](screenshots/lab02b_03_policy_deny_validation.jpg)

---

### Task 3 — Automate Tag Inheritance (`Modify` Effect + Remediation)
Removed the previous `Deny` policy assignment and assigned the built-in policy **`Inherit a tag from the resource group if missing`** scoped to `Azure subscription 1/az104-rg2`:

- **Assignment Name:** `Inherit the Cost Center tag and its value from the resource group if missing`
- **Parameters:** `Tag Name = Cost Center`
- **Remediation:** Enabled remediation task with a **System-assigned Managed Identity** (`East US`).

![Inherit Tag Policy Assigned](screenshots/lab02b_04_policy_inherit_tag_assigned.jpg)

#### Validation Test (Automatic Tag Injection)
Deployed Storage Account `az104st02b2026` (`Standard_LRS`, `East US`) inside `az104-rg2` without specifying `--tags`. Azure Policy automatically evaluated the `Modify` rule during provisioning and inherited `Cost Center: 000` from the parent Resource Group.

```bash
az storage account create \
  --name az104st02b2026 \
  --resource-group az104-rg2 \
  --location eastus \
  --sku Standard_LRS
