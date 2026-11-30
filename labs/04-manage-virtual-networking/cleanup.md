# Lab 04 – Resource Cleanup Guide

🌐 **Language:** English | [Español](./cleanup.es.md)  
⬅️ **Back to Lab:** [README.md](./README.md)

## Objective

Delete all networking and DNS resources deployed during Lab 04 to avoid ongoing subscription charges (specifically from Azure Public DNS and Private DNS hosted zones).

## Cleanup Commands (Azure CLI)

1. Delete the resource group asynchronously:

```bash
az group delete --name az104-rg4 --yes --no-wait
```

2. Wait 1–2 minutes and verify that the resource group no longer exists:

```bash
az group exists --name az104-rg4
az group list --query "[].{Name:name, Location:location, Status:properties.provisioningState}" -o table
```

Expected output: `false` for `az104-rg4`.

> **Note:** `NetworkWatcherRG` is automatically provisioned by Azure when virtual networks are created in a region and carries no base cost when idle; it can safely remain in the subscription.

## Verification Evidence

![Lab 04 Cleanup Verification](./screenshots/lab04_06_cleanup.jpg)
