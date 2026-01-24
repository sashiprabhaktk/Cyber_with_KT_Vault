# 🔑 Initial Access

## 1. Unauthenticated Redis Access
Access to the database was obtained directly through the Redis service, which was configured to allow connections without authentication.

**Steps taken:**
1.  Connected to the Redis instance using `redis-cli`.
2.  Verified access by running the `info` command.
3.  Explored the keyspace to identify sensitive information.

![[redis_info_command.png]]

---

## 2. Retrieving the Flag
The flag was found stored as a key inside the default database (db0).

**Command:**
```redis
10.129.80.36:6379> get flag
```

![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 0 - Foundations/04 Redeemer/evidence/screenshots/flag_capture.png]]

---
> [!CHECK] **Next Step**
> [[06_Flags_or_Completion|🏁 Next Step: Flags & Completion →]]
