# 📝 Final Report & Lessons Learned

## 1. Executive Summary
Fawn is a Tier 0 machine in the HTB Starting Point path. It focuses on the exploitation of an insecurely configured FTP service that allows anonymous access, leading to the theft of sensitive data.

---

## 2. Key Takeaways
- **Technical takeaways:** Service misconfigurations (like enabling anonymous access) are a low-hanging fruit for attackers.
- **Strategic takeaways:** Information gathering (Nmap) directly points to the exploitation vector when services are misconfigured.

---

## 3. Remediation
1. **Disable Anonymous Login:** Modify the FTP configuration (e.g., `vsftpd.conf`) to set `anonymous_enable=NO`.
2. **Access Control:** Implement strong authentication and restrict access to authorized users only.
3. **Use Secure Protocols:** Consider using SFTP or FTPS to encrypt data in transit.

---

## 4. Skills Gained
- [x] FTP Service Identification
- [x] Anonymous Authentication
- [x] Using the FTP Command Line Client
- [x] Data Exfiltration Basics

---
> [!ABSTRACT] **Operations**
> [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Solved_Machines|🏆 Back to HTB Dashboard →]]
