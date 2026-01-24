# 🔍 Reconnaissance & Connectivity

## 1. Connectivity
Before starting the machine, ensure the HTB VPN connection is active. 

- **VPN Setup Guide:** [[VPN_Setup|HTB VPN Setup Guide]]

---

## 2. Target Identification
Obtained the target IP from the HTB Dashboard.

- **Target IP:** 10.129.85.119
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/02 Fawn/evidence/screenshots/target_ip.png]]

- **Ping Test:** Checked connectivity to the target.
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/02 Fawn/evidence/screenshots/ping_test.png]]

---

## 3. Nmap Scanning
Performed an Nmap scan to identify open ports.

- **Initial Scan:** Identified Port 21 (FTP) is open.
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/02 Fawn/evidence/screenshots/nmap_initial.png]]

- **Service & Script Scan:** 
```bash
nmap -sC -sV -p 21 10.129.85.119
```
**Results Summary:**

| Port | Service | Version | Script Finding |
| :--- | :--- | :--- | :--- |
| 21/tcp | FTP | vsftpd 3.0.3 | `ftp-anon: Anonymous FTP login allowed` |

![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/02 Fawn/evidence/screenshots/nmap_service_scan.png]]

---

The Nmap scan reveals an FTP service (vsftpd 3.0.3) that allows anonymous login. This is the primary attack vector.

---
> [!CHECK] **Next Step**
> [[02_Enumeration|📂 Next Step: Enumeration →]]
