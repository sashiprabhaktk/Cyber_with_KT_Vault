# **Dancing Machine Checklist**

## 1️⃣ **Lab Setup & Scope**
- [x] HTB OpenVPN Connected
- [x] Target machine spawned/running
- [x] Target IP identified: `10.129.87.161`
- [x] PING check successful
- [x] Legal HTB Lab session verified

## 2️⃣ **Network Discovery**
- [x] Target IP confirmed: `10.129.87.161`
- [x] Local HTB IP identified

## 3️⃣ **Port Scanning**
- [x] All 65535 ports scanned
- [x] Service versions and default scripts detected (Ports 135, 139, 445, 5985)

## 4️⃣ **Service Enumeration**
### **SSH / FTP / SMB / RPC**
- [x] SMB shares listed & permissions checked (Null session allowed)
- [x] WorkShares share identified

## 5️⃣ **Vulnerability Identification**
- [x] Path identified (Unauthenticated access to sensitive share)

## 6️⃣ **Initial Access (Foothold)**
- [x] SMB share accessed without credential
- [x] Directory structure navigated

## 7️⃣ **Post-Exploitation Enumeration**
- [x] Sensitive files searched (Found: `flag.txt` & `worknotes.txt`)

## 8️⃣ **Privilege Escalation**
- [x] Not Required (Flag accessible as guest)

## 9️⃣ **Flags / Proof of Compromise**
- [x] Flag found & submitted: `5f61c10d...`
- [x] Evidence captured (Screenshots organized)

## 🔟 **Cleanup & Documentation**
- [x] Notes completed in Obsidian
- [x] Screenshots organized in `evidence/`

---

## 🏁 **Machine Completion Status**
- [x] **Pwned** ✅
- [x] **Flags Submitted to HTB** ✅

➡️ **Machine SOLVED** 🏆
