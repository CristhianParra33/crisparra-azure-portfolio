# Cris Parra — Azure Administrator Portfolio (AZ-104)

🌐 **Language:** **English** | [Español](README.es.md)

Hands-on Microsoft Azure administration labs and projects aligned with the **AZ-104** exam objectives.  
Each lab documents architecture, implementation steps, sanitized portal/CLI evidence, operational troubleshooting notes, and full resource cleanup to control cloud costs.

## Core Skills Covered
- **Identity & Access:** Microsoft Entra ID, RBAC, Management Groups, Subscriptions
- **Governance & Compliance:** Azure Policy (`Deny` / `Modify` + Managed Identity remediation), Resource Tags, Resource Locks
- **Compute & Networking:** Virtual Networks (VNets), Subnets, NSGs, ASGs, Azure DNS (Public & Private), Linux VMs, Nginx
- **Storage & Deployment:** Storage Accounts (Blob/File), Managed Disks, ARM Templates, Azure PowerShell, Azure CLI, Bicep
- **Operations & Cost Control:** Azure Monitor, Alerts, Log Analytics, automated cleanup

## Labs Index

| Lab | Topic | Documentation | Cleanup | Status |
| :--- | :--- | :--- | :--- | :---: |
| **Lab 01** | Entra ID Identities | [EN](./labs/01-entra-id-identities/README.md) · [ES](./labs/01-entra-id-identities/README.es.md) | [Guide](./labs/01-entra-id-identities/cleanup.md) | ✅ |
| **Lab 02a** | Manage Subscriptions and RBAC | [EN](./labs/02a-manage-subscriptions-rbac/README.md) · [ES](./labs/02a-manage-subscriptions-rbac/README.es.md) | [Guide](./labs/02a-manage-subscriptions-rbac/cleanup.md) | ✅ |
| **Lab 02b** | Manage Governance via Azure Policy | [EN](./labs/02b-manage-governance-azure-policy/README.md) · [ES](./labs/02b-manage-governance-azure-policy/README.es.md) | [Guide](./labs/02b-manage-governance-azure-policy/cleanup.md) | ✅ |
| **Lab 03** | Manage Azure Resources (ARM, PowerShell, CLI & Bicep) | [EN](./labs/03-manage-azure-resources/README.md) · [ES](./labs/03-manage-azure-resources/README.es.md) | [Guide](./labs/03-manage-azure-resources/cleanup.md) | ✅ |
| **Lab 04** | Implement Virtual Networking (VNets, NSG/ASG & Azure DNS) | [EN](./labs/04-manage-virtual-networking/README.md) · [ES](./labs/04-manage-virtual-networking/README.es.md) | [Guide](./labs/04-manage-virtual-networking/cleanup.md) | ✅ |
| **Extra Lab** | Linux VM + Nginx + Azure Monitor + Alerts | [EN](./labs/Extra-linux-nginx-monitor-alerts/README.md) | — | ✅ |

## Repository Standards
- **Security & Privacy:** All screenshots and outputs are sanitized (no secrets, credentials, subscription IDs, tenant IDs, or personal identifiers).
- **Cost Discipline:** Every lab environment is decommissioned and verified after completion.
