# **Meow Machine Checklist**

## 1️⃣ **Lab Setup & Scope**
- [x] HTB OpenVPN Connected
- [x] Target machine spawned/running
- [x] Target IP identified: `10.129.84.227`
- [x] PING check successful
- [x] Legal HTB Lab session verified

## 2️⃣ **Network Discovery**
- [x] Target IP confirmed: `10.129.84.227`
- [x] Local HTB IP identified

## 3️⃣ **Port Scanning**
- [x] All 65535 ports scanned (Found Port 23 via Nmap)
- [x] Service versions and default scripts detected

## 4️⃣ **Service Enumeration**
### **Telnet (Port 23)**
- [x] Service version identified
- [x] Tested for unauthenticated/default login

## 5️⃣ **Vulnerability Identification**
- [x] Path identified (Unauthenticated root access via Telnet)

## 6️⃣ **Initial Access (Foothold)**
- [x] Logged in as `root` with no password
- [x] Verified full system control

## 7️⃣ **Post-Exploitation Enumeration**
- [x] Flag file located in home directory

## 8️⃣ **Privilege Escalation**
- [x] Not Required (Direct access to root)

## 9️⃣ **Flags / Proof of Compromise**
- [x] Flag found & submitted: `b40abdfe...`
- [x] Evidence captured (Screenshots organized)

## 🔟 **Cleanup & Documentation**
- [x] Notes completed in Obsidian
- [x] Screenshots organized in `evidence/`

---

## 🏁 **Machine Completion Status**
- [x] **Pwned** ✅
- [x] **Flags Submitted to HTB** ✅

➡️ **Machine SOLVED** 🏆
