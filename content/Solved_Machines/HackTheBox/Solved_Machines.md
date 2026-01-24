# 🏆 Hack The Box - Solved Machines

Hack The Box is a massive platform with hundreds of training labs. This dashboard tracks your pwned machines.

---

## 📚 Knowledge Base
- [[Pentest-Labs-Vault/Knowledge_Base/Tools/Tools_Cheat_Sheet|🛠️ Tools Cheat Sheet]]
- [[Pentest-Labs-Vault/Knowledge_Base/Vulnerabilities/SQL_Injection|💉 Vulnerability Database]]

---

## 🛡️ Starting Point Machines
```dataview
TABLE WITHOUT ID
    regexreplace(file.folder, ".*\/(\d+\s+)?", "") as "Machine",
    difficulty as "Difficulty", 
    choice(contains(tags, "linux"), "🐧 Linux", choice(contains(tags, "windows"), "🪟 Windows", "❓ Unknown")) as "OS",
    date_solved as "Solved Date",
    link(file.path, regexreplace(file.folder, ".*\/(\d+\s+)?", "") + " - KT's writeup") as "Visit"
FROM "Pentest-Labs-Vault/Solved_Machines/HackTheBox"
WHERE status = "solved" AND file.name = "00_Overview"
SORT file.folder DESC
```



> [!INFO] **Statistics**
> - **Total Pwned:** `$= dv.pages('"Pentest-Labs-Vault/Solved_Machines/HackTheBox"').where(p => p.status == "solved" && p.file.name == "00_Overview").length`

