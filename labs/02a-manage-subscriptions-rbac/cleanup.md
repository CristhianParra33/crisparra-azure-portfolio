**🇺🇸 English** | [🇲🇽 Español](cleanup.es.md)
# Lab 02a — Resource Cleanup Verification

To restore the Azure hierarchy and keep the Microsoft Entra ID tenant clean after completing the lab:

1. Removed the **`Virtual Machine Contributor`** role assignment from the **`helpdesk`** group at the `az104-mg1` scope.
2. Deleted the **`Custom Support Request`** custom role definition.
3. Moved the subscription back to the **Tenant Root Group**.
4. Deleted the **`az104-mg1`** management group.
5. Deleted the **`helpdesk`** security group in Microsoft Entra ID.

## Verification Screenshot
![Management groups cleanup verification](screenshots/lab02a_05_cleanup.jpg)

## Azure CLI Cleanup Commands
```bash
# 1. Remove role assignment and custom role definition
az role assignment delete \
  --assignee "<helpdesk-group-object-id>" \
  --role "Virtual Machine Contributor" \
  --scope "/providers/Microsoft.Management/managementGroups/az104-mg1"

az role definition delete \
  --name "Custom Support Request" \
  --custom-role-only true

# 2. Move subscription back to Tenant Root Group and delete management group
az account management-group subscription add \
  --name "<tenant-root-group-id>" \
  --subscription "<subscription-id>"

az account management-group delete \
  --name "az104-mg1"

# 3. Delete helpdesk security group
az ad group delete \
  --group "helpdesk"
```
