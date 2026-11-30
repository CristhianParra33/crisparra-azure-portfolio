# Lab 04 – Implementar Redes Virtuales (AZ-104)

🌐 **Idioma:** [English](./README.md) | Español  
🧹 **Guía de limpieza:** [cleanup.md](./cleanup.md) | [cleanup.es.md](./cleanup.es.md)

## Resumen

Este laboratorio implementa una arquitectura base de redes virtuales segmentadas en Microsoft Azure mediante **Azure CLI (Cloud Shell)**. Cubre el diseño de redes virtuales (VNets) y subredes, microsegmentación con Application Security Groups (ASGs) y Network Security Groups (NSGs), así como resolución de nombres con **Azure DNS Público y Privado**.

## Arquitectura y Recursos Aprovisionados

Todos los recursos se desplegaron en la región **`eastus`** (las zonas DNS son recursos globales) dentro del grupo de recursos **`az104-rg4`**:

| Nombre del Recurso | Tipo | Configuración / Detalles Clave |
| :--- | :--- | :--- |
| `az104-rg4` | Resource Group | Región: `eastus` |
| `CoreServicesVnet` | Virtual Network | Espacio de direcciones `10.20.0.0/16` (`SharedServicesSubnet`: `10.20.10.0/24`, `DatabaseSubnet`: `10.20.20.0/24`) |
| `ManufacturingVnet` | Virtual Network | Espacio de direcciones `10.30.0.0/16` (`SensorSubnet1`: `10.30.20.0/24`, `SensorSubnet2`: `10.30.21.0/24`) |
| `asg-web` | Application Security Group | Agrupación lógica destino para cargas de trabajo web |
| `myNSGSecure` | Network Security Group | Asociado a `SharedServicesSubnet`; regla de entrada `AllowASG` (Prioridad `100`, TCP `80,443` → `asg-web`) |
| `contoso-lab04.com` | Public DNS Zone | Registro `A` `www` → `10.1.1.4` (TTL `3600`), validado mediante `nslookup` |
| `private.contoso-lab04.com` | Private DNS Zone | Vinculada a `ManufacturingVnet` (`manufacturing-link`, autorregistro deshabilitado); registro `A` `sensorvm` → `10.1.1.4` |

---

## Implementación Paso a Paso (Azure CLI / Cloud Shell)

### 0. Inicializar Variables y Grupo de Recursos

```bash
RG="az104-rg4"
LOC="eastus"
DOMAIN="contoso-lab04.com"
PRIVATE_DOMAIN="private.contoso-lab04.com"

az group create --name $RG --location $LOC
```

---

### Tarea 1: Crear `CoreServicesVnet` y sus Subredes

Se aprovisiona la red virtual de servicios centrales (`10.20.0.0/16`) con dos subredes `/24`. Azure reserva 5 direcciones IP por subred (`.0`, `.1`, `.2`, `.3` y `.255`), dejando **251 IPs disponibles** en cada subred.

```bash
az network vnet create \
  --resource-group $RG \
  --name CoreServicesVnet \
  --location $LOC \
  --address-prefix 10.20.0.0/16 \
  --subnet-name SharedServicesSubnet \
  --subnet-prefix 10.20.10.0/24

az network vnet subnet create \
  --resource-group $RG \
  --vnet-name CoreServicesVnet \
  --name DatabaseSubnet \
  --address-prefix 10.20.20.0/24
```

![Subredes de CoreServicesVnet](./screenshots/lab04_01_coreservices_vnet_subnets.jpg)

---

### Tarea 2: Crear `ManufacturingVnet` y sus Subredes

Se aprovisiona la red virtual de manufactura (`10.30.0.0/16`) con dos subredes dedicadas para sensores (`10.30.20.0/24` y `10.30.21.0/24`), replicando la topología de la plantilla IaC del laboratorio mediante Azure CLI.

```bash
az network vnet create \
  --resource-group $RG \
  --name ManufacturingVnet \
  --location $LOC \
  --address-prefix 10.30.0.0/16 \
  --subnet-name SensorSubnet1 \
  --subnet-prefix 10.30.20.0/24

az network vnet subnet create \
  --resource-group $RG \
  --vnet-name ManufacturingVnet \
  --name SensorSubnet2 \
  --address-prefix 10.30.21.0/24
```

![Subredes de ManufacturingVnet](./screenshots/lab04_02_manufacturing_vnet_template.jpg)

---

### Tarea 3: Configurar ASG (`asg-web`) y NSG (`myNSGSecure`)

Se crea un Application Security Group (`asg-web`) y un Network Security Group (`myNSGSecure`), se asocia el NSG a `SharedServicesSubnet` y se añade una regla de entrada con prioridad `100` para permitir tráfico HTTP/HTTPS (`80,443` TCP) únicamente hacia las interfaces asociadas a `asg-web`, anulando la regla predeterminada `DenyAllInBound` (`65500`).

```bash
az network asg create \
  --resource-group $RG \
  --name asg-web \
  --location $LOC

az network nsg create \
  --resource-group $RG \
  --name myNSGSecure \
  --location $LOC

az network vnet subnet update \
  --resource-group $RG \
  --vnet-name CoreServicesVnet \
  --name SharedServicesSubnet \
  --network-security-group myNSGSecure

az network nsg rule create \
  --resource-group $RG \
  --nsg-name myNSGSecure \
  --name AllowASG \
  --priority 100 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --source-address-prefixes '*' \
  --source-port-ranges '*' \
  --destination-asgs asg-web \
  --destination-port-ranges 80 443
```

![Regla de entrada NSG AllowASG](./screenshots/lab04_03_nsg_asg_rule.jpg)

---

### Tarea 4: Configurar Azure DNS Público y Validar Resolución

Se crea la zona DNS pública (`contoso-lab04.com`), se agrega el registro `A` para `www` apuntando a `10.1.1.4` y se valida la resolución directamente contra el servidor de nombres autoritativo de Azure DNS usando `nslookup`.

```bash
az network dns zone create \
  --resource-group $RG \
  --name $DOMAIN

az network dns record-set a add-record \
  --resource-group $RG \
  --zone-name $DOMAIN \
  --record-set-name www \
  --ipv4-address 10.1.1.4 \
  --ttl 3600

NS=$(az network dns zone show \
  --resource-group $RG \
  --name $DOMAIN \
  --query "nameServers[0]" -o tsv)

nslookup www.$DOMAIN $NS
```

![Zona DNS Pública y validación con nslookup](./screenshots/lab04_04_public_dns_nslookup.jpg)

---

### Tarea 5: Configurar Azure DNS Privado y Vínculo de Red Virtual

Se crea la zona DNS privada (`private.contoso-lab04.com`), se vincula a `ManufacturingVnet` (`manufacturing-link`) con el autorregistro deshabilitado y se crea un registro estático `A` (`sensorvm` → `10.1.1.4`) para resolución interna.

```bash
az network private-dns zone create \
  --resource-group $RG \
  --name $PRIVATE_DOMAIN

az network private-dns link vnet create \
  --resource-group $RG \
  --zone-name $PRIVATE_DOMAIN \
  --name manufacturing-link \
  --virtual-network ManufacturingVnet \
  --registration-enabled false

az network private-dns record-set a add-record \
  --resource-group $RG \
  --zone-name $PRIVATE_DOMAIN \
  --record-set-name sensorvm \
  --ipv4-address 10.1.1.4

az network private-dns link vnet list \
  --resource-group $RG \
  --zone-name $PRIVATE_DOMAIN -o table
```

![Zona DNS Privada y vínculo a ManufacturingVnet](./screenshots/lab04_05_private_dns_zone.jpg)

---

## Limpieza y Control de Costos

Tras validar todas las configuraciones, se eliminó el grupo de recursos `az104-rg4` para evitar cargos recurrentes por las zonas de Azure DNS Público y Privado. Los comandos completos y la verificación se encuentran en [cleanup.es.md](./cleanup.es.md).

![Confirmación de limpieza de recursos](./screenshots/lab04_06_cleanup.jpg)

---

## Aprendizajes Clave (AZ-104)

* **Cálculo de IPs en subredes:** Cada subred en Azure reserva 5 direcciones IP (`.0` red, `.1` puerta de enlace predeterminada, `.2`/`.3` mapeo de Azure DNS y `.255` broadcast), por lo que una subred `/24` ofrece `251` direcciones utilizables.
* **Desacoplamiento NSG + ASG:** Usar Application Security Groups como destino en reglas de NSG elimina la dependencia de IPs fijas y facilita la microsegmentación a escala.
* **Evaluación de reglas NSG:** Las reglas se evalúan en orden ascendente de prioridad (`100`–`4096`); la primera coincidencia detiene la evaluación. Las reglas por defecto (`65000`, `65001`, `65500`) no se pueden eliminar, solo sobrescribir.
* **DNS Público vs. Privado:** Las zonas públicas requieren delegar los registros NS en el registrador del dominio para resolverse en Internet (aunque se pueden probar directamente contra `ns1-xx.azure-dns.com`), mientras que las zonas privadas resuelven internamente únicamente para las VNets vinculadas.
