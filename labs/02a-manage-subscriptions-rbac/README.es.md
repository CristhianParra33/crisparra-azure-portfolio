[🇺🇸 English](README.md) | **🇲🇽 Español**

# Lab 02a — Administración de Suscripciones y RBAC (AZ-104)

## Objetivo
Configurar **Azure Management Groups** para organizar la gobernanza de suscripciones, delegar acceso mediante **roles RBAC integrados**, crear un **rol RBAC personalizado** con exclusiones explícitas de permisos y auditar los cambios de roles a través del **Activity Log**.

## Tareas Completadas
1. **Implementar Management Groups (`az104-mg1`):** Se verificó la administración global de acceso a recursos de Azure en Microsoft Entra ID, se creó el management group `az104-mg1` bajo el Tenant Root Group y se movió la suscripción dentro de él.
2. **Asignar un rol integrado de Azure (`Virtual Machine Contributor`):** Se asignó el rol `Virtual Machine Contributor` al grupo de seguridad `helpdesk` con alcance en `az104-mg1`.
3. **Crear un rol RBAC personalizado (`Custom Support Request`):** Se clonó el rol integrado `Support Request Contributor`, se excluyó `Microsoft.Support/register/action` mediante `NotActions` y se restringió `AssignableScopes` a `az104-mg1`.
4. **Auditar cambios con Activity Log:** Se verificó que tanto `Create role assignment` como `Create or update custom role definition` se registraran en estado `Succeeded` a nivel del management group.
5. **Limpieza:** Se eliminó la asignación de rol, se borró la definición del rol personalizado, se regresó la suscripción al Tenant Root Group, se eliminó `az104-mg1` y se borró el grupo `helpdesk`.

---

## Evidencia (Capturas Sanitizadas)

### 1. Management Group Creado y Suscripción Movida (`az104-mg1`)
![Jerarquía de management group con suscripción](screenshots/lab02a_01_management_group_subscription.jpg)

### 2. Asignación de Rol Integrado (`Virtual Machine Contributor` -> `helpdesk`)
![Rol Virtual Machine Contributor asignado a helpdesk](screenshots/lab02a_02_vm_contributor_assignment.jpg)

### 3. Definición JSON del Rol Personalizado (`Custom Support Request`)
![Definición JSON de Custom Support Request](screenshots/lab02a_03_custom_role_json.jpg)

### 4. Auditoría de Gobernanza y RBAC en Activity Log
![Auditoría de Activity Log con asignación de rol y creación de rol personalizado](screenshots/lab02a_04_activity_log_audit.jpg)

---

## Comandos Equivalentes en Azure CLI

```bash
# 1. Crear management group y mover la suscripción
az account management-group create \
  --name "az104-mg1" \
  --display-name "az104-mg1"

az account management-group subscription add \
  --name "az104-mg1" \
  --subscription "<subscription-id>"

# 2. Asignar el rol integrado Virtual Machine Contributor al grupo helpdesk
az role assignment create \
  --assignee "<helpdesk-group-object-id>" \
  --role "Virtual Machine Contributor" \
  --scope "/providers/Microsoft.Management/managementGroups/az104-mg1"

# 3. Crear rol RBAC personalizado desde definición JSON
az role definition create \
  --role-definition custom-support-request.json
```

---

## Puntos Clave y Notas para el Examen AZ-104
* **Jerarquía y Herencia de Alcances (Scopes) en RBAC:** Los permisos asignados en un Management Group (`az104-mg1`) se heredan automáticamente hacia todas las suscripciones, grupos de recursos y recursos hijos.
* **`Actions` vs. `NotActions`:** `NotActions` resta operaciones específicas de `Actions` (por ejemplo, `Microsoft.Support/*` menos `Microsoft.Support/register/action`). No funciona como un bloqueo absoluto (*deny*); si otro rol concede la acción excluida, el acceso sigue permitido.
* **Límites de Roles Personalizados:** Un rol personalizado requiere al menos una entrada en `AssignableScopes` (management group, suscripción o grupo de recursos) y no permite combinar alcances de management group con `DataActions`.
* **Auditoría en Activity Log:** Las operaciones del plano de control, como asignaciones RBAC y creación de roles personalizados, se registran automáticamente en Azure Activity Log (con retención predeterminada de 90 días).

## Limpieza de Recursos
Todas las asignaciones de roles, roles personalizados, management groups y grupos de prueba fueron eliminados tras la validación. Consulta [cleanup.es.md](cleanup.es.md) para ver la verificación.
