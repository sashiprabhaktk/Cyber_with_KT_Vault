# **Fawn Machine Checklist**

## 1️⃣ **Lab Setup & Scope**
- [x] HTB OpenVPN Connected
- [x] Target machine spawned/running
- [x] Target IP identified: `10.129.85.119`
- [x] PING check successful
- [x] Legal HTB Lab session verified

## 2️⃣ **Network Discovery**
- [x] Target IP confirmed: `10.129.85.119`
- [x] Local HTB IP identified

## 3️⃣ **Port Scanning**
- [x] All 65535 ports scanned (Nmap initial)
- [x] Service versions and default scripts detected (Port 21)

## 4️⃣ **Service Enumeration**
### **SSH / FTP / SMB / RPC**
- [x] Anonymous login tested (Found: `Anonymous FTP login allowed`)
- [x] SMB shares listed (N/A)
- [x] Usernames harvested (Anonymous)

## 5️⃣ **Vulnerability Identification**
- [x] Known vulnerabilities researched (Misconfigured Anonymous FTP)
- [x] Exploit paths identified (Direct file access via FTP)

## 6️⃣ **Initial Access (Foothold)**
- [x] Exploit successfully executed (Logged in as anonymous)
- [x] Current user context confirmed (FTP guest access)

## 7️⃣ **Post-Exploitation Enumeration**
- [x] Sensitive files searched (Found: `flag.txt`)

## 8️⃣ **Privilege Escalation**
- [x] PrivEsc vector identified (N/A - flag accessible as guest)
- [x] Root/Admin access gained (Accessible flag)

## 9️⃣ **Flags / Proof of Compromise**
- [x] Flag found & submitted: `035db21c...`
- [x] Evidence captured (Screenshots organized)

## 🔟 **Cleanup & Documentation**
- [x] Temporary files removed (N/A)
- [x] Notes completed in Obsidian
- [x] Commands documented for writeup
- [x] Screenshots organized in `evidence/`

---

## 🏁 **Machine Completion Status**
- [x] **Pwned** ✅
- [x] **Flags Submitted to HTB** ✅

➡️ **Machine SOLVED** 🏆
