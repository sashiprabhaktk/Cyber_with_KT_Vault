# 🔍 Reconnaissance & Connectivity

## 1. Connectivity
Before starting the machine, ensure the HTB VPN connection is active. 

- **VPN Setup Guide:** [[VPN_Setup|HTB VPN Setup Guide]]

---

## 2. Target Identification
Obtained the target IP from the HTB Dashboard.

- **Target IP:** 10.129.80.36
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/04 Redeemer/evidence/screenshots/target_ip.png]]

- **Ping Test:** Checked connectivity to the target.
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/04 Redeemer/evidence/screenshots/ping_test.png]]

---

## 3. Port Scanning
I used `nmap` and `rustscan` to identify open ports.

- **Initial Nmap Scan:** Identifying open ports (None found in top 1000).
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/04 Redeemer/evidence/screenshots/nmap_initial.png]]

- **Rustscan:** Fast scan for all 65535 ports.
```bash
rustscan -a 10.129.80.36
```
**Findings:** Port 6379 is open.
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/04 Redeemer/evidence/screenshots/rustscan_open_ports.png]]

- **Service & Script Scan:**
```bash
nmap -sC -sV -p 6379 10.129.80.36
```
**Results Summary:**

| Port | Service | Version |
| :--- | :--- | :--- |
| 6379/tcp | Redis | Redis key-value store 5.0.7 |

![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/04 Redeemer/evidence/screenshots/nmap_service_scan.png]]
![[nmap_service_version.png]]

---
> [!CHECK] **Next Step**
> [[02_Enumeration|📂 Next Step: Enumeration →]]
