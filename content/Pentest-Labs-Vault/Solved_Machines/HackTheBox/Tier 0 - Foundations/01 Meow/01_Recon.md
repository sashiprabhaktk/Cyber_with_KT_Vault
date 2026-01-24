# 🔍 Reconnaissance & Connectivity

## 1. Connectivity
Before starting the machine, ensure the HTB VPN connection is active. 

- **VPN Setup Guide:** [[VPN_Setup|HTB VPN Setup Guide]]

---

## 2. Target Identification
Obtained the target IP from the HTB Dashboard.

- **Target IP:** 10.129.84.227
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/01 Meow/evidence/screenshots/target_ip.png]]

- **Ping Test:** Checked connectivity to the target.
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/01 Meow/evidence/screenshots/ping_test.png]]

---

## 3. Port Scanning
I used `nmap` to identify open ports and service versions.

- **Nmap Scans:**
```bash
nmap -sC -sV 10.129.84.227
```
**Findings:**

| Port | Service | Banner |
| :--- | :--- | :--- |
| 23/tcp | Telnet | Linux telnetd |

![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/01 Meow/evidence/screenshots/nmap_initial.png]]
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/01 Meow/evidence/screenshots/nmap_service_scan.png]]

---

| **Status:** | Linux host exposing a Telnet service.                       |
| :---------- | :---------------------------------------------------------- |
| **Logic:**  | Telnet is insecure and often allows unauthenticated access. |

---
> [!CHECK] **Next Step**
> [[02_Enumeration|📂 Continue to: Enumeration →]]
