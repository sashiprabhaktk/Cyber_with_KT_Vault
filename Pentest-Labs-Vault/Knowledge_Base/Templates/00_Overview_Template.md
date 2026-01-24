---
platform: HTB
difficulty: {{TIER}}
status: ongoing
tags: [starting-point, linux]
ip_address: {{IP_ADDRESS}}
date_started: {{DATE}}
date_solved: 
---

# 🛡️ {{MACHINE_NAME}} - Overview

## 📝 Machine Information
- **Name:** {{MACHINE_NAME}}
- **Platform:** Hack The Box (Starting Point - {{TIER}})
- **Difficulty:** Very Easy
- **IP Address:** {{IP_ADDRESS}}

## 🎯 Objective
Gain access to the target system and retrieve the flag by identifying and exploiting misconfigured services.

## 🚀 Walkthrough Summary
1.  **Reconnaissance:** Identified open ports and services using `nmap` and `rustscan`.
2.  **Enumeration:** Explored the identified services for vulnerabilities or misconfigurations.
3.  **Initial Access:** Exploited the identified weakness to gain a shell or access.
4.  **Exfiltration:** Located and retrieved the flag from the target system.

---

## 🔗 Quick Links
- [[01_Recon|🔍 Reconnaissance]]
- [[02_Enumeration|📂 Enumeration]]
- [[03_Initial_Access|🔑 Initial Access]]
- [[06_Flags_or_Completion|🏁 Flags & Completion]]
- [[07_Lessons_Learned|📝 Lessons Learned]]
- [[Checklist|✅ Checklist]]

---

## 🖼️ Proof of Compromise
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/{{MACHINE_FOLDER}}/evidence/screenshots/flag_capture.png]]

---

> [!CHECK] **Next Step**
> [[01_Recon|🚀 Start Walkthrough: Reconnaissance →]]
