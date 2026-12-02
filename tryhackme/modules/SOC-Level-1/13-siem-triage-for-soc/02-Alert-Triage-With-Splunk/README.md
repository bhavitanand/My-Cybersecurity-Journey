# TryHackMe Room: Alert Triage With Splunk

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Triaging access, persistence and web shell alerts.

---

## Task 2: Initial access

**Q:** Failed logins for john.smith?  
**Answer:** `500`  
**Why:** Search count.

**Q:** Brute force duration (minutes)?  
**Answer:** `5`  
**Why:** First to last event.

**Q:** Escalated to which user?  
**Answer:** `root`  
**Why:** Auth logs.

**Q:** Persistence account?  
**Answer:** `system-utm`  
**Why:** Account creation.

---

## Task 3: Persistence

**Q:** PID of the process creating the task?  
**Answer:** `5816`  
**Why:** Process events.

**Q:** Its parent?  
**Answer:** `cmd.exe`  
**Why:** Process events.

**Q:** Group enumerated?  
**Answer:** `Administrators`  
**Why:** Discovery.

**Q:** Source workstation?  
**Answer:** `DEV-QA-SERVER`  
**Why:** Logon event.

---

## Task 4: Web shell

**Q:** Hydra start time?  
**Answer:** `2025-09-14 21:20:27`  
**Why:** Web logs.

**Q:** User-Agent with the shell?  
**Answer:** `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/138.0.0.0 Safari/537.36`  
**Why:** Web logs.

**Q:** Requests via the shell?  
**Answer:** `4`  
**Why:** Count.
