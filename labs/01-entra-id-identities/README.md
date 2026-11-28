**🇺🇸 English** | [🇲🇽 Español](README.es.md)
# Lab 01 — Manage Microsoft Entra ID Identities (AZ-104)

## Objective
Configure and manage core identity objects in **Microsoft Entra ID**, including internal member users, external B2B guest invitations, and security groups with assigned membership.

## Tasks Completed
1. **Create an internal user (`az104-user1`):** Provisioned a new member account with profile attributes (`Job title: IT Lab Administrator`, `Department: IT`, `Usage location: United States`).
2. **Invite an external user (`External Guest`):** Sent a B2B collaboration invitation to an external email address and configured matching organizational properties.
3. **Create a security group (`IT Lab Administrators`):** Created an assigned security group, assigned a group owner, and added both `az104-user1` and `External Guest` as members.
4. **Cleanup:** Removed the test group and both user accounts to keep the directory clean.

---

## Evidence (Sanitized Screenshots)

### 1. Internal User Created (`az104-user1`)
![Internal user created](screenshots/lab01_01_user_created.jpg)

### 2. External Guest User Invited (`Guest`)
![External guest user invited](screenshots/lab01_02_guest_user.jpg)

### 3. Security Group & Membership Validation
![IT Lab Administrators group members](screenshots/lab01_03_group_members.jpg)

---

## Azure CLI Equivalent Commands

```bash
# 1. Create internal user
az ad user create \
  --display-name "az104-user1" \
  --user-principal-name "az104-user1@<your-domain>.onmicrosoft.com" \
  --password "<StrongPassword123!>" \
  --force-change-password-next-sign-in true

# 2. Update user properties (Job Title, Department, Usage Location)
az ad user update \
  --id "az104-user1@<your-domain>.onmicrosoft.com" \
  --job-title "IT Lab Administrator" \
  --department "IT" \
  --usage-location "US"

# 3. Create security group and add members
az ad group create \
  --display-name "IT Lab Administrators" \
  --mail-nickname "ITLabAdministrators" \
  --description "Administrators that manage the IT lab"

az ad group member add \
  --group "IT Lab Administrators" \
  --member-id "<user-object-id>"
```

---

## Key Takeaways & AZ-104 Exam Notes
* **Member vs. Guest UPN:** External invited users appear with `User type: Guest` and receive a formatted UPN containing `#EXT#` in the host tenant.
* **Assigned vs. Dynamic Groups:** Dynamic user/device membership rules (e.g., `user.jobTitle -eq "IT Lab Administrator"`) automate group assignment based on attributes, but require **Microsoft Entra ID P1 or P2** licensing.
* **Usage Location Requirement:** Setting a `Usage location` is mandatory before assigning any Microsoft 365 or Entra ID license to a user account.

## Cleanup
All lab identities and groups were deleted after validation. See [cleanup.md](cleanup.md) for verification.
