# AZ-104 Lab 02b — Guía de limpieza de recursos

🌐 **Idioma:** [English](cleanup.md) | **Español**  
📘 **Guía del laboratorio:** [README.es.md](README.es.md)

## Resumen

Para evitar cargos innecesarios en Azure y mantener limpia la suscripción, todos los controles de gobernanza y recursos de prueba desplegados durante el Lab 02b deben eliminarse en un orden específico. Debido a que el Grupo de Recursos `az104-rg2` está protegido por un bloqueo de tipo `Delete` (`rg-lock`), **primero debe retirarse el bloqueo** antes de eliminar el Grupo de Recursos y su cuenta de almacenamiento hija (`az104st02b2026`).

## Recursos eliminados

| Recurso / Control | Nombre | Alcance |
| :--- | :--- | :--- |
| **Bloqueo de recursos (`Delete`)** | `rg-lock` | `az104-rg2` |
| **Asignación de Azure Policy (`Modify`)** | `Inherit the Cost Center tag and its value from the resource group if missing` | `Azure subscription 1/az104-rg2` |
| **Cuenta de almacenamiento** | `az104st02b2026` | `az104-rg2` |
| **Grupo de recursos** | `az104-rg2` | `Azure subscription 1` |

---

## Pasos de limpieza (Azure CLI / Cloud Shell)

### 1. Eliminar el bloqueo `Delete`
```bash
az lock delete \
  --name rg-lock \
  --resource-group az104-rg2
