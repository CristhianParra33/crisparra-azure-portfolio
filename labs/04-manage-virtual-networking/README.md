# Lab 04 – Implement Virtual Networking (AZ-104)

🌐 **Language:** English | [Español](./README.es.md)  
🧹 **Cleanup Guide:** [cleanup.md](./cleanup.md) | [cleanup.es.md](./cleanup.es.md)

## Overview

This lab implements a segmented virtual networking foundation in Microsoft Azure using **Azure CLI (Cloud Shell)**. It covers Virtual Network (VNet) and subnet segmentation, micro-segmentation with Application Security Groups (ASGs) and Network Security Groups (NSGs), and both **Public** and **Private Azure DNS** name resolution.

## Architecture & Provisioned Resources

All resources were deployed in the **`eastus`** region (DNS zones are global resources) under resource group **`az104-rg4`**:

| Resource Name | Type | Configuration / Key Details |
| :--- | :--- | :--- |
| `az104-rg4` | Resource Group | Region: `eastus` |
| `CoreServicesVnet` | Virtual Network | Address space `10.20.0.0/16` (`SharedServicesSubnet`: `10.20.10.0/24`, `DatabaseSubnet`: `10.20.20.0/24`) |
| `ManufacturingVnet` | Virtual Network | Address space `10.30.0.0/16` (`SensorSubnet1`: `10.30.20.0/24`, `SensorSubnet2`: `10.30.21.0/24`) |
| `asg-web` | Application Security Group | Logical grouping target for web-tier workloads |
| `myNSGSecure` | Network Security Group | Associated with `SharedServicesSubnet`; inbound rule `AllowASG` (Priority `100`, TCP `80,443` → `asg-web`) |
| `contoso-lab04.com` | Public DNS Zone | `A` record `www` → `10.1.1.4` (TTL `3600`), validated via `nslookup` |
| `private.contoso-lab04.com` | Private DNS Zone | Linked to `ManufacturingVnet` (`manufacturing-link`, auto-registration disabled); `A` record `sensorvm` → `10.1.1.4` |

---

## Step-by-Step Implementation (Azure CLI / Cloud Shell)

### 0. Initialize Variables & Resource Group

```bash
RG="az104-rg4"
LOC="eastus"
DOMAIN="contoso-lab04.com"
PRIVATE_DOMAIN="private.contoso-lab04.com"

az group create --name $RG --location $LOC
```

---

### Task 1: Create `CoreServicesVnet` and Subnets

Provision the core services virtual network (`10.20.0.0/16`) with two `/24` subnets. Azure reserves 5 IP addresses per subnet (`.0`, `.1`, `.2`, `.3`, and `.255`), leaving **251 available IPs** in each subnet.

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

![CoreServicesVnet Subnets](./screenshots/lab04_01_coreservices_vnet_subnets.jpg)

---

### Task 2: Create `ManufacturingVnet` and Subnets

Provision the manufacturing virtual network (`10.30.0.0/16`) with two dedicated sensor subnets (`10.30.20.0/24` and `10.30.21.0/24`), reproducing the lab's IaC template topology via Azure CLI.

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

![ManufacturingVnet Subnets](./screenshots/lab04_02_manufacturing_vnet_template.jpg)

---

### Task 3: Configure ASG (`asg-web`) and NSG (`myNSGSecure`)

Create an Application Security Group (`asg-web`) and a Network Security Group (`myNSGSecure`), associate the NSG with `SharedServicesSubnet`, and add an inbound rule at priority `100` to allow HTTP/HTTPS (`80,443` TCP) traffic specifically toward workloads tagged with `asg-web`, overriding the default `DenyAllInBound` rule (`65500`).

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

![NSG Inbound Rule AllowASG](./screenshots/lab04_03_nsg_asg_rule.jpg)

---

### Task 4: Configure Public Azure DNS and Validate Resolution

Create a Public DNS Zone (`contoso-lab04.com`), add an `A` record for `www` pointing to `10.1.1.4`, and verify name resolution directly against the authoritative Azure DNS name server using `nslookup`.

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

![Public DNS Zone and nslookup Validation](./screenshots/lab04_04_public_dns_nslookup.jpg)

---

### Task 5: Configure Private Azure DNS and Virtual Network Link

Create a Private DNS Zone (`private.contoso-lab04.com`), link it to `ManufacturingVnet` (`manufacturing-link`) with auto-registration disabled, and create a static `A` record (`sensorvm` → `10.1.1.4`) for internal name resolution.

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

![Private DNS Zone and VNet Link](./screenshots/lab04_05_private_dns_zone.jpg)

---

## Cleanup & Cost Control

After verifying all configurations, the resource group `az104-rg4` was deleted to prevent ongoing charges from Azure Public and Private DNS zones. Full cleanup commands and verification steps are documented in [cleanup.md](./cleanup.md).

![Cleanup Verification](./screenshots/lab04_06_cleanup.jpg)

---

## Key Technical Takeaways (AZ-104)

* **Subnet IP Math:** Every Azure subnet reserves 5 IP addresses (`.0` network, `.1` default gateway, `.2`/`.3` Azure DNS mapping, `.255` broadcast), so a `/24` subnet yields `251` usable host addresses.
* **NSG + ASG Decoupling:** Using Application Security Groups as rule destinations decouples security rules from static IP addresses, making micro-segmentation easier to maintain at scale.
* **NSG Rule Evaluation:** Rules are processed in ascending priority order (`100`–`4096`); the first matching rule stops evaluation. Default rules (`65000`, `65001`, `65500`) cannot be deleted, only overridden.
* **Public vs. Private DNS:** Public DNS zones require delegating domain NS records at a registrar for global internet resolution (testable directly against Azure's `ns1-xx.azure-dns.com`), while Private DNS zones resolve internally only for linked VNets.
