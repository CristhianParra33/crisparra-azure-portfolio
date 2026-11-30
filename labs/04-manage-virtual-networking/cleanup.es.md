# Lab 04 – Guía de Limpieza de Recursos

🌐 **Idioma:** [English](./cleanup.md) | Español  
⬅️ **Volver al laboratorio:** [README.es.md](./README.es.md)

## Objetivo

Eliminar todos los recursos de red y DNS desplegados durante el Lab 04 para evitar cargos recurrentes en la suscripción (principalmente por las zonas alojadas de Azure DNS Público y Privado).

## Comandos de Limpieza (Azure CLI)

1. Eliminar el grupo de recursos de forma asíncrona:

```bash
az group delete --name az104-rg4 --yes --no-wait
```

2. Esperar de 1 a 2 minutos y confirmar que el grupo de recursos dejó de existir:

```bash
az group exists --name az104-rg4
az group list --query "[].{Name:name, Location:location, Status:properties.provisioningState}" -o table
```

Salida esperada: `false` para `az104-rg4`.

> **Nota:** `NetworkWatcherRG` es creado automáticamente por Azure al aprovisionar redes virtuales en una región y no genera costos base en reposo; puede conservarse en la suscripción sin problema.

## Evidencia de Verificación

![Verificación de limpieza Lab 04](./screenshots/lab04_06_cleanup.jpg)
