# 📂 Enumeration

## 1. Redis Enumeration
I used the `redis-cli` tool to interact with the target server.

**Command:**
```bash
redis-cli -h 10.129.80.36
```

**Observation:**
The server allowed connection without a password. I used the `info` command to gather details about the server.
![[redis_info_command.png]]

---

## 2. Database Investigation
I checked the available databases and keys.

**Commands:**
```redis
# Gather info
info

# Select the database (db0 usually)
select 0

# List all keys
keys *
```

---
> [!CHECK] **Next Step**
> [[03_Initial_Access|🔑 Next Step: Initial Access →]]


