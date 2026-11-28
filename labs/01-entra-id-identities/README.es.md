[🇺🇸 English](README.md) | **🇲🇽 Español**

# Lab 01 — Administración de Identidades en Microsoft Entra ID (AZ-104)

## Objetivo
Configurar y administrar objetos principales de identidad en **Microsoft Entra ID**, incluyendo usuarios miembros internos, invitaciones de usuarios invitados externos (B2B) y grupos de seguridad con membresía asignada.

## Tareas Completadas
1. **Crear un usuario interno (`az104-user1`):** Se aprovisionó una cuenta miembro con atributos de perfil (`Job title: IT Lab Administrator`, `Department: IT`, `Usage location: United States`).
2. **Invitar a un usuario externo (`External Guest`):** Se envió una invitación de colaboración B2B a un correo externo y se configuraron sus propiedades organizacionales.
3. **Crear un grupo de seguridad (`IT Lab Administrators`):** Se creó un grupo de seguridad con membresía asignada, se designó un propietario y se agregaron tanto `az104-user1` como `External Guest` como miembros.
4. **Limpieza:** Se eliminaron el grupo de prueba y ambas cuentas de usuario para mantener limpio el directorio.

---

## Evidencia (Capturas Sanitizadas)

### 1. Usuario Interno Creado (`az104-user1`)
![Usuario interno creado](screenshots/lab01_01_user_created.jpg)

### 2. Usuario Invitado Externo (`Guest`)
![Usuario invitado externo](screenshots/lab01_02_guest_user.jpg)

### 3. Grupo de Seguridad y Validación de Membresía
![Miembros del grupo IT Lab Administrators](screenshots/lab01_03_group_members.jpg)

---

## Comandos Equivalentes en Azure CLI

```bash
# 1. Crear usuario interno
az ad user create \
  --display-name "az104-user1" \
  --user-principal-name "az104-user1@<tu-dominio>.onmicrosoft.com" \
  --password "<StrongPassword123!>" \
  --force-change-password-next-sign-in true

# 2. Actualizar propiedades del usuario (Puesto, Departamento, Ubicación de uso)
az ad user update \
  --id "az104-user1@<tu-dominio>.onmicrosoft.com" \
  --job-title "IT Lab Administrator" \
  --department "IT" \
  --usage-location "US"

# 3. Crear grupo de seguridad y agregar miembros
az ad group create \
  --display-name "IT Lab Administrators" \
  --mail-nickname "ITLabAdministrators" \
  --description "Administrators that manage the IT lab"

az ad group member add \
  --group "IT Lab Administrators" \
  --member-id "<user-object-id>"
```

---

## Puntos Clave y Notas para el Examen AZ-104
* **UPN de Member vs. Guest:** Los usuarios externos invitados aparecen con `User type: Guest` y reciben un UPN formateado con `#EXT#` dentro del tenant anfitrión.
* **Grupos Asignados vs. Dinámicos:** Las reglas de membresía dinámica (por ejemplo, `user.jobTitle -eq "IT Lab Administrator"`) automatizan la asignación según atributos, pero requieren licenciamiento **Microsoft Entra ID P1 o P2**.
* **Requisito de Usage Location:** Configurar una ubicación de uso (`Usage location`) es obligatorio antes de poder asignar cualquier licencia de Microsoft 365 o Entra ID a un usuario.

## Limpieza de Recursos
Todas las identidades y grupos del laboratorio fueron eliminados tras la validación. Consulta [cleanup.es.md](cleanup.es.md) para ver la verificación.
