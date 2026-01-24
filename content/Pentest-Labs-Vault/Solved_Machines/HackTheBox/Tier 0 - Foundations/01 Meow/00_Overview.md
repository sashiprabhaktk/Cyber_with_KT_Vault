---
platform: HTB
difficulty: Tier 0
status: solved
tags:
  - telnet
  - root
  - starting-point
  - insecure-service
  - linux
ip_address: 10.129.84.227
date_started: 2026-01-15
date_solved: 2026-01-15
---

# 🐱 Meow - Overview

## 📝 Machine Information
- **Name:** Meow
- **Platform:** Hack The Box (Starting Point - Tier 0)
- **Difficulty:** Very Easy
- **IP Address:** 10.129.84.227

## 🎯 Objective
Identify the open Telnet service and gain root access to retrieve the flag.

## 🚀 Walkthrough Summary
1.  **Reconnaissance:** Identified Port 23 (Telnet) as open using `nmap`.
2.  **Enumeration:** Verified that the Telnet service was running and allowed unauthenticated access for certain accounts.
3.  **Initial Access:** Logged in directly as `root` with no password.
4.  **Exfiltration:** Located and read the `flag.txt` file in the root home directory.

---

## 🔗 Quick Links
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/01 Meow/01_Recon|🔍 Reconnaissance]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/01 Meow/02_Enumeration|📂 Enumeration]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/01 Meow/03_Initial_Access|🔑 Initial Access]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/01 Meow/06_Flags_or_Completion|🏁 Flags & Completion]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/01 Meow/07_Lessons_Learned|📝 Lessons Learned]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/01 Meow/Checklist|✅ Checklist]]

---

## 🖼️ Proof of Compromise
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/01 Meow/evidence/screenshots/flag_capture.png]]

---

> [!CHECK] **Next Step**
> [[01_Recon|🚀 Start Walkthrough: Reconnaissance →]]
