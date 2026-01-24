# 🔑 Initial Access

## 1. Authentication Bypass (Empty Password)
During the enumeration of the Telnet service, I attempted to login using the most privileged account name, `root`.

**Steps:**
1. Connection established via Telnet client.
2. Username `root` entered at the login prompt.
3. Password prompt bypassed by pressing **Enter** (no password provided).

---

## 2. Exploitation Results
The server accepted the empty password for the `root` account, granting an immediate, unencrypted shell with the highest possible privileges.

![[root_login.png]]

---

Verified system access and user identity:
- **User:** `root`
- **Hostname:** `Meow`

---
> [!CHECK] **Next Step**
> [[06_Flags_or_Completion|🏁 Next Step: Flags & Completion →]]

