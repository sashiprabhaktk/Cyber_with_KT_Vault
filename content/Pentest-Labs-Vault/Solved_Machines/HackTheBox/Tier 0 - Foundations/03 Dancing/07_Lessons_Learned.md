# 📝 Final Report & Lessons Learned

## 1. Executive Summary
Dancing is a Tier 0 machine in the HTB Starting Point path. It demonstrates the vulnerability of SMB shares when they allow unauthenticated access. This is a common finding in many enterprise environments where legacy shares are left open.

---

## 2. Key Takeaways
- **Technical takeaways:** Null sessions (logging in without a password) are a major security risk for SMB. Use `smbclient -L` to find shares.
- **Strategic takeaways:** Windows environments often have multiple discovery paths. SMB is frequently the easiest.

---

## 3. Remediation
1. **Disable Anonymous SMB Access:** Enforce authentication for all shared resources.
2. **Review Permissions:** Regularly audit share and NTFS permissions to ensure only authorized users have access.
3. **Turn off SMBv1:** Ensure only secure versions of the SMB protocol are in use.

---

## 4. Skills Gained
- [x] SMB Enumeration with `smbclient`
- [x] Null Session Access
- [x] Identifying Non-Standard Shares
- [x] Recursive File Searching in SMB

---

> [!ABSTRACT] **Operations**
> [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Solved_Machines|🏆 Back to HTB Dashboard →]]
