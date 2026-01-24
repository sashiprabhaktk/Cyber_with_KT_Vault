# 🔍 Reconnaissance & Connectivity

## 1. Connectivity
Before starting the machine, ensure the HTB VPN connection is active. 

- **VPN Setup Guide:** [[VPN_Setup|HTB VPN Setup Guide]]

---

## 2. Target Identification
Obtained the target IP from the HTB Dashboard.

- **Target IP:** {{IP_ADDRESS}}
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/{{MACHINE_FOLDER}}/evidence/screenshots/target_ip.png]]

- **Ping Test:** Checked connectivity to the target.
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/{{MACHINE_FOLDER}}/evidence/screenshots/ping_test.png]]

---

## 3. Port Scanning
I used `rustscan` and `nmap` to identify open ports and running services.

- **Rustscan:** Rapidly identified open ports.
```bash
rustscan -a {{IP_ADDRESS}}
```
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/{{MACHINE_FOLDER}}/evidence/screenshots/rustscan_open_ports.png]]

- **Nmap Service Scan:**
```bash
nmap -sC -sV {{IP_ADDRESS}}
```
**Results Summary:**

| Port | Service | Info |
| :--- | :--- | :--- |
|   |   |   |

![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/{{MACHINE_FOLDER}}/evidence/screenshots/nmap_service_scan.png]]

---

## 4. Initial Findings
The Nmap scan reveals ...

---
> [!CHECK] **Next Step**
> [[02_Enumeration|📂 Next Step: Enumeration →]]
