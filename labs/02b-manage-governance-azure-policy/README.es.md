# AZ-104 Lab 02b — Administrar la gobernanza con Azure Policy

🌐 **Idioma:** [English](README.md) | **Español**  
🧹 **Guía de limpieza:** [cleanup.es.md](cleanup.es.md)

## Resumen

Este laboratorio implementa controles de gobernanza en Microsoft Azure mediante **etiquetas de recursos (Tags)**, **Azure Policy** (efectos `Deny` y `Modify` con remediación mediante Identidad Administrada) y **bloqueos de recursos (Resource Locks)** con herencia de bloqueo `Delete`, aplicados sobre un Grupo de Recursos dedicado (`az104-rg2`).

## Arquitectura y alcance del laboratorio

| Parámetro | Valor |
| :--- | :--- |
| **Suscripción** | `Azure subscription 1` |
| **Grupo de recursos** | `az104-rg2` (`East US`) |
| **Etiqueta estándar** | `Cost Center: 000` |
| **Recurso de prueba** | `az104st02b2026` (Storage Account, `Standard_LRS`, `East US`) |
| **Bloqueo de recursos** | `rg-lock` (bloqueo `Delete` aplicado a nivel de Resource Group) |

---

## Tareas del laboratorio y evidencias

### Tarea 1 — Crear el Grupo de Recursos y aplicar etiqueta de gobernanza
Se creó el grupo de recursos `az104-rg2` en `East US` y se asignó la etiqueta `Cost Center: 000` como línea base para el seguimiento de costos y la herencia de políticas.

![Etiquetas del Grupo de Recursos](screenshots/lab02b_01_rg_tags.jpg)

---

### Tarea 2 — Exigir etiquetado con Azure Policy (efecto `Deny`)
Se asignó la definición integrada **`Require a tag and its value on resources`** con alcance específico en `Azure subscription 1/az104-rg2`:

- **Nombre de asignación:** `Require Cost Center tag and its value on resources`
- **Parámetros:** `Tag Name = Cost Center`, `Tag Value = 000`
- **Mensaje personalizado de incumplimiento:** `Resource must have the Cost Center tag with value 000.`

![Política Require Tag asignada](screenshots/lab02b_02_policy_require_tag_assigned.jpg)

#### Prueba de validación (despliegue bloqueado)
Se intentó desplegar la cuenta de almacenamiento `az104st02b2026` dentro de `az104-rg2` sin etiquetas. Azure Policy interceptó el despliegue durante la validación y devolvió el mensaje personalizado de incumplimiento.

![Error de validación Policy Deny](screenshots/lab02b_03_policy_deny_validation.jpg)

---

### Tarea 3 — Automatizar la herencia de etiquetas (efecto `Modify` + Remediación)
Se eliminó la asignación `Deny` anterior y se asignó la política integrada **`Inherit a tag from the resource group if missing`** sobre `Azure subscription 1/az104-rg2`:

- **Nombre de asignación:** `Inherit the Cost Center tag and its value from the resource group if missing`
- **Parámetros:** `Tag Name = Cost Center`
- **Remediación:** Tarea de remediación habilitada con **System-assigned Managed Identity** en `East US`.

![Política Inherit Tag asignada](screenshots/lab02b_04_policy_inherit_tag_assigned.jpg)

#### Prueba de validación (inyección automática de etiqueta)
Se desplegó la cuenta de almacenamiento `az104st02b2026` (`Standard_LRS`, `East US`) dentro de `az104-rg2` sin especificar `--tags`. Azure Policy evaluó automáticamente la regla `Modify` durante el aprovisionamiento y heredó `Cost Center: 000` desde el Grupo de Recursos padre.

```bash
az storage account create \
  --name az104st02b2026 \
  --resource-group az104-rg2 \
  --location eastus \
  --sku Standard_LRS
