# 📂 Enumeration

## 1. FTP Enumeration
Since anonymous login is enabled, the next step is to log in and list the files available on the server.

**Command:**
```bash
ftp 10.129.85.119
```
- **Username:** anonymous
- **Password:** (Leave blank)

**Observation:**
The login was successful, confirming the misconfiguration.
![[ftp_login.png]]

---

## 2. Investigating Commands
I checked the available commands on the server using `help`.

![[ftp_help.png]]

---

The server contains a file named `flag.txt` in the root directory.

---
> [!CHECK] **Next Step**
> [[03_Initial_Access|🔑 Next Step: Initial Access →]]

