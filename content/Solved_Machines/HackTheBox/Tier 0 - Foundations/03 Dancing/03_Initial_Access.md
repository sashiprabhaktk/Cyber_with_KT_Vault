# 🔑 Initial Access

## 1. Anonymous SMB Access
Access to the target's data was achieved through an anonymous SMB connection. This configuration is often overlooked in internal environments.

**Steps:**
1.  Connected to the `WorkShares` share.
2.  Enumerated subdirectories (`Amy.J` and `James.P`).

![[smb_connection_workshares.png]]

---

## 2. Navigating and Exfiltrating
I traversed the share to locate the flag and any other sensitive documents.

- **Amy.J Folder:** Contained `worknotes.txt`.
![[smb_amy_j_enumeration.png]]

- **James.P Folder:** Contained `flag.txt`.
![[smb_james_p_flag_exfiltration.png]]

---

## 3. Findings
I downloaded both files using the `get` command within the SMB client.

---
> [!CHECK] **Next Step**
> [[06_Flags_or_Completion|🏁 Next Step: Flags & Completion →]]


