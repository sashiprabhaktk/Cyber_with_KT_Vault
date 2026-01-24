---
platform: HTB
difficulty: Tier 0
status: solved
tags: [ftp, anonymous-login, linux, starting-point]
ip_address: 10.129.85.119
date_started: 2026-01-15
date_solved: 2026-01-15
---

# 🦌 Fawn - Overview

## 📝 Machine Information
- **Name:** Fawn
- **Platform:** Hack The Box (Starting Point - Tier 0)
- **Difficulty:** Very Easy
- **IP Address:** 10.129.85.119

## 🎯 Objective
Gain access to the machine and capture the flag.

## 🚀 Walkthrough Summary
1.  **Reconnaissance:** Identified Port 21 (FTP) as open.
2.  **Enumeration:** Discovered that anonymous login is enabled on the FTP service.
3.  **Initial Access:** Logged in via FTP using the `anonymous` username and no password.
4.  **Exfiltration:** Located and downloaded `flag.txt` from the FTP server.

---

## 🔗 Quick Links
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/02 Fawn/01_Recon|🔍 Reconnaissance]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/02 Fawn/02_Enumeration|📂 Enumeration]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/02 Fawn/03_Initial_Access|🔑 Initial Access]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/02 Fawn/06_Flags_or_Completion|🏁 Flags & Completion]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/02 Fawn/07_Lessons_Learned|📝 Lessons Learned]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/02 Fawn/Checklist|✅ Checklist]]

---

## 🖼️ Proof of Compromise
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/02 Fawn/evidence/screenshots/flag_capture.png]]

---

> [!CHECK] **Next Step**
> [[01_Recon|🚀 Start Walkthrough: Reconnaissance →]]
