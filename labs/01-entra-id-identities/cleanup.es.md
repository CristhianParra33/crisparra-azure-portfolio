[🇺🇸 English](cleanup.md) | **🇲🇽 Español**

# Lab 01 — Verificación de Limpieza de Recursos

Para mantener limpio el tenant de Microsoft Entra ID tras finalizar el laboratorio:

1. Se eliminó el grupo de seguridad **`IT Lab Administrators`**.
2. Se eliminaron **`az104-user1`** y **`External Guest`** desde **Users | All users**.

## Captura de Verificación
![Limpieza del directorio Entra ID](screenshots/lab01_04_cleanup.jpg)

## Comandos de Limpieza en Azure CLI
```bash
az ad group delete --group "IT Lab Administrators"
az ad user delete --id "az104-user1@<tu-dominio>.onmicrosoft.com"
az ad user delete --id "<guest-user-object-id>"
```
