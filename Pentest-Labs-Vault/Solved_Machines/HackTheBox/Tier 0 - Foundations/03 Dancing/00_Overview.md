---
platform: HTB
difficulty: Tier 0
status: solved
tags: [smb, smbclient, anonymous-login, windows, starting-point]
ip_address: 10.129.87.161
date_started: 2026-01-16
date_solved: 2026-01-16
---

# 💃 Dancing - Overview

## 📝 Machine Information
- **Name:** Dancing
- **Platform:** Hack The Box (Starting Point - Tier 0)
- **Difficulty:** Very Easy
- **IP Address:** 10.129.87.161

## 🎯 Objective
Gain access to the machine's SMB shares and capture the flag.

## 🚀 Walkthrough Summary
1.  **Reconnaissance:** Identified Port 445 (SMB) as open on a Windows host.
2.  **Enumeration:** Listed SMB shares and found a non-default share named `WorkShares`.
3.  **Initial Access:** Connected to the `WorkShares` share without a password.
4.  **Exfiltration:** Navigated through the directories and downloaded `flag.txt` from the `James.P` folder.

---

## 🔗 Quick Links
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/03 Dancing/01_Recon|🔍 Reconnaissance]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/03 Dancing/02_Enumeration|📂 Enumeration]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/03 Dancing/03_Initial_Access|🔑 Initial Access]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/03 Dancing/06_Flags_or_Completion|🏁 Flags & Completion]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/03 Dancing/07_Lessons_Learned|📝 Lessons Learned]]
- [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/03 Dancing/Checklist|✅ Checklist]]

---

## 🖼️ Proof of Compromise
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/03 Dancing/evidence/screenshots/flag_capture.png]]

---

> [!CHECK] **Next Step**
> [[01_Recon|🚀 Start Walkthrough: Reconnaissance →]]
