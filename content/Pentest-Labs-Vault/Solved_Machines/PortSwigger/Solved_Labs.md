# ðŸ† PortSwigger - Solved Labs

Web Security Academy labs for mastering web application vulnerabilities.

---

## ðŸ›¡ï¸ Labs
```dataview
TABLE 
    difficulty as "Difficulty", 
    link(file.path, file.name + " - KT's writeup") as "Visit"
FROM "Pentest-Labs-Vault/Solved_Machines/PortSwigger"
WHERE status = "solved"
SORT date_solved DESC
```

---

> [!INFO] **Statistics**
> - **Total Labs Solved:** `$= dv.pages('"Pentest-Labs-Vault/Solved_Machines/PortSwigger"').where(p => p.status == "solved").length`

