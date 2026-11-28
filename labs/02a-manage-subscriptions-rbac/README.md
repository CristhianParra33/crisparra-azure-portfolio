**🇺🇸 English** | [🇲🇽 Español](README.es.md)
# Lab 02a — Manage Subscriptions and RBAC (AZ-104)

## Objective
Configure **Azure Management Groups** to organize subscription governance, delegate access using **built-in RBAC roles**, create a **custom RBAC role** with explicit permission exclusions, and audit role changes through the **Activity Log**.

## Tasks Completed
1. **Implement Management Groups (`az104-mg1`):** Verified global Azure resource access management in Microsoft Entra ID, created the `az104-mg1` management group under the Tenant Root Group, and moved the subscription into it.
2. **Assign a built-in Azure role (`Virtual Machine Contributor`):** Assigned the `Virtual Machine Contributor` role to the `helpdesk` security group scoped to `az104-mg1`.
3. **Create a custom RBAC role (`Custom Support Request`):** Cloned the built-in `Support Request Contributor` role, excluded `Microsoft.Support/register/action` via `NotActions`, and restricted `AssignableScopes` to `az104-mg1`.
4. **Audit changes with Activity Log:** Verified both `Create role assignment` and `Create or update custom role definition` operations succeeded at the management group scope.
5. **Cleanup:** Removed the role assignment, deleted the custom role definition, moved the subscription back to the Tenant Root Group, deleted `az104-mg1`, and removed the `helpdesk` group.

---

## Evidence (Sanitized Screenshots)

### 1. Management Group Created & Subscription Moved (`az104-mg1`)
![Management group hierarchy with subscription](screenshots/lab02a_01_management_group_subscription.jpg)

### 2. Built-in Role Assignment (`Virtual Machine Contributor` -> `helpdesk`)
![Virtual Machine Contributor assigned to helpdesk](screenshots/lab02a_02_vm_contributor_assignment.jpg)

### 3. Custom RBAC Role JSON Definition (`Custom Support Request`)
![Custom Support Request JSON definition](screenshots/lab02a_03_custom_role_json.jpg)

### 4. Governance & RBAC Audit in Activity Log
![Activity Log audit showing role assignment and custom role creation](screenshots/lab02a_04_activity_log_audit.jpg)

---

## Azure CLI Equivalent Commands

```bash
# 1. Create management group and move subscription
az account management-group create \
  --name "az104-mg1" \
  --display-name "az104-mg1"

az account management-group subscription add \
  --name "az104-mg1" \
  --subscription "<subscription-id>"

# 2. Assign built-in Virtual Machine Contributor role to helpdesk group
az role assignment create \
