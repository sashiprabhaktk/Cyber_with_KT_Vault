# 🔍 Reconnaissance & Connectivity

## 1. Connectivity
Before starting the machine, ensure the HTB VPN connection is active. 

- **VPN Setup Guide:** [[VPN_Setup|HTB VPN Setup Guide]]

---

## 2. Target Identification
Obtained the target IP from the HTB Dashboard.

- **Target IP:** 10.129.87.161
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/03 Dancing/evidence/screenshots/target_ip.png]]

- **Ping Test:** Checked connectivity to the target.
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/03 Dancing/evidence/screenshots/ping_test.png]]

---

## 3. Nmap Scanning
Performed an Nmap scan to identify open ports and services.

- **Initial Scan:** Identified Ports 135, 139, 445, and 5985 are open.
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/03 Dancing/evidence/screenshots/nmap_initial.png]]

- **Service & Script Scan:** 
```bash
nmap -sC -sV 10.129.87.161
```

**Results Summary:**

| Port | Service | OS |
| :--- | :--- | :--- |
| 445/tcp | microsoft-ds (SMB) | Windows |

![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/03 Dancing/evidence/screenshots/nmap_service_scan.png]]

---

## 4. Initial Findings
The Nmap scan reveals standard Windows services, with SMB (445) being the most promising target for enumeration in this Tier 0 machine.

---
> [!CHECK] **Next Step**
> [[02_Enumeration|📂 Next Step: Enumeration →]]
