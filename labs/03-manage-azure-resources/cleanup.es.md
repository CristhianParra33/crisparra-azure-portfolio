# AZ-104 Lab 03 — Guía de limpieza de recursos

🌐 **Idioma:** [English](cleanup.md) | **Español**  
📘 **Guía del laboratorio:** [README.es.md](README.es.md)

## Resumen

Para evitar cargos continuos de almacenamiento en Azure por los cinco Discos Administrados (Managed Disks) aprovisionados y mantener limpia la suscripción, se eliminaron el Grupo de Recursos `az104-rg3` junto con todos sus recursos hijos tras la validación, además de los archivos temporales de plantillas creados en Azure Cloud Shell.

## Recursos eliminados

| Recurso | Nombre | Alcance / Ubicación |
| :--- | :--- | :--- |
| **Discos administrados (`Standard_LRS`, 32 GiB)** | `az104-disk1` a `az104-disk4` | `az104-rg3` (`East US`) |
| **Disco administrado (`StandardSSD_LRS`, 32 GiB)** | `az104-disk5` | `az104-rg3` (`East US`) |
| **Grupo de recursos** | `az104-rg3` | `Azure subscription 1` (`East US`) |
| **Directorio de trabajo en Cloud Shell** | `~/lab03` (`template.json`, `parameters.json`, `azuredeploydisk.bicep`) | Azure Cloud Shell |

---

## Pasos de limpieza (Azure CLI / Cloud Shell)

### 1. Eliminar el Grupo de Recursos (y los 5 Discos Administrados)
```bash
az group delete \
  --name az104-rg3 \
  --yes \
  --no-wait
```

### 2. Eliminar archivos locales temporales de plantillas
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

## Pasos de limpieza (alternativa desde Azure Portal)
1. Abre **Resource groups** en el portal de Azure.
2. Selecciona **`az104-rg3`** → **Overview** → **Delete resource group**.
3. Escribe `az104-rg3` para confirmar y haz clic en **Delete**.

---

## Verificación

Confirma mediante Azure CLI que el Grupo de Recursos ya no existe (`false`):
```bash
az group exists --name az104-rg3
```

![Verificación de limpieza de grupos de recursos](screenshots/lab03_06_cleanup.jpg)
