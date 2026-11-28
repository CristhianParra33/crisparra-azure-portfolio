**🇺🇸 English** | [🇲🇽 Español](cleanup.es.md)
# Lab 01 — Resource Cleanup Verification

To keep the Microsoft Entra ID tenant clean after completing the lab:

1. Deleted the **`IT Lab Administrators`** security group.
2. Deleted **`az104-user1`** and **`External Guest`** from **Users | All users**.

## Verification Screenshot
![Entra ID directory cleanup](screenshots/lab01_04_cleanup.jpg)

## Azure CLI Cleanup Commands
```bash
az ad group delete --group "IT Lab Administrators"
az ad user delete --id "az104-user1@<your-domain>.onmicrosoft.com"
az ad user delete --id "<guest-user-object-id>"
```
