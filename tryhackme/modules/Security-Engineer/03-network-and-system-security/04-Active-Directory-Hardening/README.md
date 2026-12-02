# TryHackMe Room: Active Directory Hardening

**Path:** Security Engineer  
**Status:** Completed  

---

# Summary

Authentication, least privilege, baselines and known attacks.

---

## Tasks 2-4: Basics and privilege

**Q:** Root domain?  
**Answer:** `tryhackme.loc`  
**Why:** AD console.

**Q:** Default minimum password length?  
**Answer:** `7`  
**Why:** Group Policy.

**Q:** Do computers and printers belong in Tier 0?  
**Answer:** `nay`  
**Why:** Tier 0 is for domain control.

**Q:** Create a high privilege account for a new admin?  
**Answer:** `nay`  
**Why:** Least privilege.

---

## Tasks 5-6: Toolkit and attacks

**Q:** BaselineLocalInstall flag?  
**Answer:** `THM{00001}`  
**Why:** Script content.

**Q:** Policy Analyser script flag?  
**Answer:** `{THM00191}`  
**Why:** Script content.

**Q:** Does Kerberoasting allow offline cracking?  
**Answer:** `yea`  
**Why:** Tickets can be cracked offline.

**Q:** Users sharing aaron.booth's password?  
**Answer:** `186`  
**Why:** Audit report.
