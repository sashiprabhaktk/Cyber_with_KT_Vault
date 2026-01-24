---
platform: HTB
difficulty: Tier 0
status: solved
tags:
  - redis
  - rustscan
  - insecure-service
  - redis-cli
  - starting-point
  - linux
ip_address: 10.129.80.36
date_started: 2026-01-16
date_solved: 2026-01-16
---

# 🛡️ Redeemer - Overview

## 📝 Machine Information
- **Name:** Redeemer
- **Platform:** Hack The Box (Starting Point - Tier 0)
- **Difficulty:** Very Easy
- **IP Address:** 10.129.80.36

## 🎯 Objective
Gain access to the Redis server and retrieve the flag stored in the database.

## 🚀 Walkthrough Summary
1.  **Reconnaissance:** Identified Port 6379 (Redis) as open using `rustscan`.
2.  **Enumeration:** Connected to Redis using `redis-cli` and checked server information.
3.  **Initial Access:** Interacted with the Redis database without authentication.
4.  **Exfiltration:** Listed all keys, selected the appropriate database, and retrieved the value of the `flag` key.

---

## 🔗 Quick Links
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/04 Redeemer/01_Recon|🔍 Reconnaissance]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/04 Redeemer/02_Enumeration|📂 Enumeration]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/04 Redeemer/03_Initial_Access|🔑 Initial Access]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/04 Redeemer/06_Flags_or_Completion|🏁 Flags & Completion]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/04 Redeemer/07_Lessons_Learned|📝 Lessons Learned]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/04 Redeemer/Checklist|✅ Checklist]]

---

## 🖼️ Proof of Compromise
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/04 Redeemer/evidence/screenshots/flag_capture.png]]

---

> [!CHECK] **Next Step**
> [[01_Recon|🚀 Start Walkthrough: Reconnaissance →]]
