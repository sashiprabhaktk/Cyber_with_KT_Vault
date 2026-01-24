# ðŸ† VulnHub - Solved Machines

VulnHub offers offline VMs for practice in a local environment.

---

## ðŸ›¡ï¸ Machines
```dataview
TABLE 
    difficulty as "Difficulty", 
    choice(contains(tags, "linux"), "ðŸ§ Linux", choice(contains(tags, "windows"), "ðŸªŸ Windows", "â“ Unknown")) as "OS",
    link(file.path, file.name + " - KT's writeup") as "Visit"
FROM "Pentest-Labs-Vault/Solved_Machines/VulnHub"
WHERE status = "solved"
SORT date_solved DESC
```

---

> [!INFO] **Statistics**
> - **Total Pwned:** `$= dv.pages('"Pentest-Labs-Vault/Solved_Machines/VulnHub"').where(p => p.status == "solved").length`

