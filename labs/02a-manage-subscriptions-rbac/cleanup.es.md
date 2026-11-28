[🇺🇸 English](cleanup.md) | **🇲🇽 Español**

# Lab 02a — Verificación de Limpieza de Recursos

Para restaurar la jerarquía de Azure y mantener limpio el tenant de Microsoft Entra ID tras finalizar el laboratorio:

1. Se eliminó la asignación del rol **`Virtual Machine Contributor`** al grupo **`helpdesk`** en el alcance `az104-mg1`.
2. Se eliminó la definición del rol personalizado **`Custom Support Request`**.
3. Se movió la suscripción de vuelta al **Tenant Root Group**.
4. Se eliminó el management group **`az104-mg1`**.
5. Se eliminó el grupo de seguridad **`helpdesk`** en Microsoft Entra ID.

## Captura de Verificación
![Verificación de limpieza de management groups](screenshots/lab02a_05_cleanup.jpg)

## Comandos de Limpieza en Azure CLI
```bash
# 1. Eliminar asignación de rol y definición del rol personalizado
az role assignment delete \
  --assignee "<helpdesk-group-object-id>" \
  --role "Virtual Machine Contributor" \
  --scope "/providers/Microsoft.Management/managementGroups/az104-mg1"

az role definition delete \
  --name "Custom Support Request" \
  --custom-role-only true

# 2. Regresar la suscripción al Tenant Root Group y eliminar el management group
az account management-group subscription add \
  --name "<tenant-root-group-id>" \
  --subscription "<subscription-id>"

az account management-group delete \
  --name "az104-mg1"

# 3. Eliminar el grupo de seguridad helpdesk
az ad group delete \
  --group "helpdesk"
```
