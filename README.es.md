# Cris Parra — Portafolio de Administrador de Azure (AZ-104)

🌐 **Idioma:** [English](README.md) | **Español**

Laboratorios prácticos y proyectos de administración en Microsoft Azure alineados con los objetivos del examen **AZ-104**.  
Cada laboratorio documenta arquitectura, pasos de implementación, evidencias sanitizadas del portal/CLI, notas operativas de troubleshooting y limpieza completa de recursos para controlar costos en la nube.

## Habilidades principales cubiertas
- **Identidad y acceso:** Microsoft Entra ID, RBAC, Management Groups, Suscripciones
- **Gobernanza y cumplimiento:** Azure Policy (`Deny` / `Modify` + remediación con Identidad Administrada), Etiquetas (Tags), Bloqueos de recursos (Resource Locks)
- **Cómputo y redes:** Virtual Networks (VNets), Subredes, NSGs, ASGs, Azure DNS (Público y Privado), VMs Linux, Nginx
- **Almacenamiento y despliegue:** Storage Accounts (Blob/File), Managed Disks, Plantillas ARM, Azure PowerShell, Azure CLI, Bicep
- **Operaciones y control de costos:** Azure Monitor, Alertas, Log Analytics, limpieza automatizada

## Índice de laboratorios

| Lab | Tema | Documentación | Limpieza | Estado |
| :--- | :--- | :--- | :--- | :---: |
| **Lab 01** | Identidades en Microsoft Entra ID | [EN](./labs/01-entra-id-identities/README.md) · [ES](./labs/01-entra-id-identities/README.es.md) | [Guía](./labs/01-entra-id-identities/cleanup.es.md) | ✅ |
| **Lab 02a** | Administración de suscripciones y RBAC | [EN](./labs/02a-manage-subscriptions-rbac/README.md) · [ES](./labs/02a-manage-subscriptions-rbac/README.es.md) | [Guía](./labs/02a-manage-subscriptions-rbac/cleanup.es.md) | ✅ |
| **Lab 02b** | Gobernanza con Azure Policy y Resource Locks | [EN](./labs/02b-manage-governance-azure-policy/README.md) · [ES](./labs/02b-manage-governance-azure-policy/README.es.md) | [Guía](./labs/02b-manage-governance-azure-policy/cleanup.es.md) | ✅ |
| **Lab 03** | Administración de recursos en Azure (ARM, PowerShell, CLI y Bicep) | [EN](./labs/03-manage-azure-resources/README.md) · [ES](./labs/03-manage-azure-resources/README.es.md) | [Guía](./labs/03-manage-azure-resources/cleanup.es.md) | ✅ |
| **Lab 04** | Implementación de redes virtuales (VNets, NSG/ASG y Azure DNS) | [EN](./labs/04-manage-virtual-networking/README.md) · [ES](./labs/04-manage-virtual-networking/README.es.md) | [Guía](./labs/04-manage-virtual-networking/cleanup.es.md) | ✅ |
| **Extra Lab** | VM Linux + Nginx + Azure Monitor + Alertas | [EN](./labs/Extra-linux-nginx-monitor-alerts/README.md) | — | ✅ |

## Estándares del repositorio
- **Seguridad y privacidad:** Todas las capturas y salidas están sanitizadas (sin secretos, credenciales, IDs de suscripción, IDs de tenant ni datos personales).
- **Control de costos:** Cada entorno de laboratorio se elimina y verifica al finalizar la práctica.
