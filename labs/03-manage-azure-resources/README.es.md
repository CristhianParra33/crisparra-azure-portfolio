# AZ-104 Lab 03 — Administrar recursos de Azure con ARM Templates, PowerShell, CLI y Bicep

🌐 **Idioma:** [English](README.md) | **Español**  
🧹 **Guía de limpieza:** [cleanup.es.md](cleanup.es.md)

## Resumen

Este laboratorio demuestra Infraestructura como Código (IaC) y administración multiherramienta de recursos en Microsoft Azure mediante el aprovisionamiento de cinco **Discos Administrados (Managed Disks)** dentro de un único Grupo de Recursos (`az104-rg3`) utilizando cinco enfoques distintos: **Plantilla ARM exportada**, **Despliegue de plantilla ARM**, **Azure PowerShell**, **Azure CLI** y **Azure Bicep**.

## Arquitectura y alcance del laboratorio

| Parámetro | Valor |
| :--- | :--- |
| **Suscripción** | `Azure subscription 1` |
| **Grupo de recursos** | `az104-rg3` (`East US`) |
| **Modo de despliegue** | `Incremental` |
| **Discos 1–4 (`az104-disk1` a `az104-disk4`)** | `32 GiB` · `Standard_LRS` (Standard HDD) |
| **Disco 5 (`az104-disk5`)** | `32 GiB` · `StandardSSD_LRS` (Standard SSD vía Bicep) |

---

## Tareas del laboratorio y evidencias

### Tarea 1 — Aprovisionar disco inicial y exportar plantilla ARM (`az104-disk1`)
Se creó el grupo de recursos `az104-rg3` (`East US`) y se desplegó `az104-disk1` (`32 GiB`, `Standard_LRS`); posteriormente se inspeccionó y exportó su definición declarativa en JSON desde **Automation → Export template** en el portal de Azure.

```bash
az group create --name az104-rg3 --location eastus -o table

az disk create \
  --resource-group az104-rg3 \
  --name az104-disk1 \
  --location eastus \
  --size-gb 32 \
  --sku Standard_LRS
```

![Exportación de plantilla ARM para az104-disk1](screenshots/lab03_01_disk1_export_template.jpg)

---

### Tarea 2 — Desplegar disco administrado con plantilla ARM parametrizada (`az104-disk2`)
Se crearon los archivos reutilizables `template.json` y `parameters.json` separando la estructura del recurso de sus valores de entrada, se desplegó `az104-disk2` (`arm-deploy-disk2`) y se validó el registro de implementación en **az104-rg3 → Settings → Deployments**.

```bash
az deployment group create \
  --name arm-deploy-disk2 \
  --resource-group az104-rg3 \
  --template-file template.json \
  --parameters parameters.json
```

![Estado del despliegue de plantilla ARM para az104-disk2](screenshots/lab03_02_portal_arm_deployment_disk2.jpg)

---

### Tarea 3 — Desplegar plantilla ARM mediante Azure PowerShell (`az104-disk3`)
Se actualizó `parameters.json` para apuntar a `az104-disk3`, se ejecutó un despliegue incremental con `New-AzResourceGroupDeployment` (`ps-deploy-disk3`) desde Azure Cloud Shell (PowerShell) y se verificaron los tres discos existentes con `Get-AzDisk`.

```powershell
New-AzResourceGroupDeployment `
  -Name 'ps-deploy-disk3' `
  -ResourceGroupName 'az104-rg3' `
  -TemplateFile './template.json' `
  -TemplateParameterFile './parameters.json'

Get-AzDisk -ResourceGroupName 'az104-rg3' |
  Select-Object Name, Location, DiskSizeGB, @{N='SKU';E={$_.Sku.Name}} |
  Format-Table -AutoSize
```

![Despliegue ARM con PowerShell para az104-disk3](screenshots/lab03_03_powershell_deployment_disk3.jpg)

---

### Tarea 4 — Desplegar plantilla ARM mediante Azure CLI (`az104-disk4`)
Se reutilizó el mismo `template.json` actualizando el parámetro para `az104-disk4`, se ejecutó `az deployment group create` (`cli-deploy-disk4`) y se confirmaron los cuatro discos aprovisionados mediante `az disk list`.

```bash
az deployment group create \
  --name cli-deploy-disk4 \
  --resource-group az104-rg3 \
  --template-file ./template.json \
  --parameters ./parameters.json

az disk list \
  --resource-group az104-rg3 \
  --query '[].{Name:name, Location:location, SKU:sku.name}' \
  -o table
```

![Despliegue ARM con Azure CLI para az104-disk4](screenshots/lab03_04_cli_deployment_disk4.jpg)

---

### Tarea 5 — Desplegar disco administrado con Azure Bicep (`az104-disk5`)
Se definió `azuredeploydisk.bicep` con `skuName = 'StandardSSD_LRS'` y `diskSizeGB = 32`, se desplegó `az104-disk5` (`bicep-deploy-disk5`) y se validaron los cinco discos administrados en `az104-rg3`, confirmando el cambio de SKU en `az104-disk5`.

```bicep
param managedDiskName string = 'az104-disk5'
param location string = resourceGroup().location
param skuName string = 'StandardSSD_LRS'
param diskSizeGB int = 32

resource managedDisk 'Microsoft.Compute/disks@2023-04-02' = {
  name: managedDiskName
  location: location
  sku: {
    name: skuName
  }
  properties: {
    creationData: {
      createOption: 'Empty'
    }
    diskSizeGB: diskSizeGB
  }
}
```

```bash
az deployment group create \
  --name bicep-deploy-disk5 \
  --resource-group az104-rg3 \
  --template-file ./azuredeploydisk.bicep

az disk list \
  --resource-group az104-rg3 \
  --query '[].{Name:name, Location:location, SizeGB:(diskSizeGB || diskSizeGb), SKU:sku.name}' \
  -o table
```

![Despliegue con Azure Bicep para az104-disk5](screenshots/lab03_05_bicep_deployment_disk5.jpg)

---

## Puntos clave para AZ-104
- **Reutilización declarativa:** Separar `template.json` de `parameters.json` permite despliegues repetibles entre ambientes (Dev/QA/Prod) sin modificar la definición principal de los recursos.
- **Modo de despliegue Incremental vs. Complete:** El modo `Incremental` (predeterminado) conserva intactos los recursos existentes en el Grupo de Recursos que no figuren en la plantilla; el modo `Complete` elimina cualquier recurso del Grupo de Recursos que no esté declarado en la plantilla.
- **ARM JSON vs. Bicep:** Bicep se compila de forma transparente a ARM JSON estándar durante el despliegue (`az deployment group create` / `New-AzResourceGroupDeployment`), ofreciendo una sintaxis más limpia, validación nativa de tipos y menor mantenimiento.
- **Contexto en Cloud Shell:** Las sesiones efímeras de Cloud Shell pueden reiniciar los archivos locales al cambiar de intérprete desde la barra superior; ejecutar comandos `az` directamente dentro de PowerShell (o guardar las plantillas en almacenamiento persistente) conserva los archivos de trabajo entre tareas.

## Limpieza
Los cinco discos administrados y el grupo de recursos `az104-rg3` fueron eliminados tras la validación. Consulta [cleanup.es.md](cleanup.es.md) para ver la evidencia y los comandos de verificación.
