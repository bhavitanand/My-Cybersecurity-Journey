# TryHackMe Room: Linux Threat Detection 1

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Initial access through SSH and exposed services.

---

## Tasks 2-3: SSH

**Q:** First ubuntu SSH login?  
**Answer:** `2024-10-22`  
**Why:** auth.log.

**Q:** Key used instead of password?  
**Answer:** `Yea`  
**Why:** Accepted publickey.

**Q:** Brute force start date?  
**Answer:** `2025-08-21`  
**Why:** auth.log.

**Q:** Users targeted?  
**Answer:** `root, roy, sol, user`  
**Why:** Failed attempts.

**Q:** IP that breached root?  
**Answer:** `91.224.92.79`  
**Why:** Accepted password.

---

## Tasks 4-6: Services

**Q:** Python file the attacker opened?  
**Answer:** `/opt/trypingme/main.py`  
**Why:** Web logs.

**Q:** Flag in that file?  
**Answer:** `THM{i_am_vulnerable!}`  
**Why:** File content.

**Q:** PPID of the suspicious whoami?  
**Answer:** `1018`  
**Why:** Auditd.

**Q:** PID of TryPingMe?  
**Answer:** `577`  
**Why:** Process tree.

**Q:** Reverse shell program?  
**Answer:** `Python`  
**Why:** Process tree.

**Q:** Technique when a trusted app misbehaves?  
**Answer:** `Supply Chain Compromise`  
**Why:** Definition.

**Q:** Method covering many access techniques?  
**Answer:** `Process Tree Analysis`  
**Why:** Shows parents.
