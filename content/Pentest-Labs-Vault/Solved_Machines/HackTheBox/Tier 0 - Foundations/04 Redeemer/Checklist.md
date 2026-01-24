# **Redeemer Machine Checklist**

## 1️⃣ **Lab Setup & Scope**
- [x] HTB OpenVPN Connected
- [x] Target machine spawned/running
- [x] Target IP identified: `10.129.80.36`
- [x] PING check successful
- [x] Legal HTB Lab session verified

## 2️⃣ **Network Discovery**
- [x] Target IP confirmed: `10.129.80.36`
- [x] Local HTB IP identified

## 3️⃣ **Port Scanning**
- [x] All 65535 ports scanned (Found Port 6379 via Rustscan)
- [x] Service versions and default scripts detected

## 4️⃣ **Service Enumeration**
### **Database (Redis)**
- [x] Unauthenticated connection tested (Login successful)
- [x] Server info gathered (`info`)
- [x] Keyspaces listed (`keys *`)

## 5️⃣ **Vulnerability Identification**
- [x] Path identified (Exposed Redis instance without password)

## 6️⃣ **Initial Access (Foothold)**
- [x] Database accessed via `redis-cli`
- [x] Verified control over the instance

## 7️⃣ **Post-Exploitation Enumeration**
- [x] Sensitive data searched (Found: `flag` key)

## 8️⃣ **Privilege Escalation**
- [x] Not Required (Data accessible directly)

## 9️⃣ **Flags / Proof of Compromise**
- [x] Flag found & submitted: `03e1d2b3...`
- [x] Evidence captured (Screenshots organized)

## 🔟 **Cleanup & Documentation**
- [x] Notes completed in Obsidian
- [x] Screenshots organized in `evidence/`

---

## 🏁 **Machine Completion Status**
- [x] **Pwned** ✅
- [x] **Flags Submitted to HTB** ✅

➡️ **Machine SOLVED** 🏆
