# ðŸ† TryHackMe - Solved Machines

TryHackMe provides structured learning paths and bite-sized labs.

---

## ðŸ›¡ï¸ Machines
```dataview
TABLE 
    difficulty as "Difficulty", 
    choice(contains(tags, "linux"), "ðŸ§ Linux", choice(contains(tags, "windows"), "ðŸªŸ Windows", "â“ Unknown")) as "OS",
    link(file.path, file.name + " - KT's writeup") as "Visit"
FROM "Pentest-Labs-Vault/Solved_Machines/TryHackMe"
WHERE status = "solved"
SORT date_solved DESC
```

---

> [!INFO] **Statistics**
> - **Total Pwned:** `$= dv.pages('"Pentest-Labs-Vault/Solved_Machines/TryHackMe"').where(p => p.status == "solved").length`

