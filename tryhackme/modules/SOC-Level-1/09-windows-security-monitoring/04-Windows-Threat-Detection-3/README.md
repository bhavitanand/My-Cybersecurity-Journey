# TryHackMe Room: Windows Threat Detection 3

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Command and control, persistence and impact.

---

## Task 2: C2

**Q:** Downloaded archive?  
**Answer:** `URGENT!.zip`  
**Why:** Sysmon.

**Q:** Hidden C2 file?  
**Answer:** `C:\Users\Administrator\AppData\Roaming\update.exe`  
**Why:** File creation.

**Q:** C2 domain?  
**Answer:** `route.m365officesync.workers.dev`  
**Why:** DNS event.

---

## Task 3: Accounts

**Q:** Failed Administrator logins?  
**Answer:** `6`  
**Why:** Failed logon events.

**Q:** Backdoor user?  
**Answer:** `support`  
**Why:** Account creation.

**Q:** Group added to?  
**Answer:** `Administrators`  
**Why:** Group event.

---

## Tasks 4-5: Persistence

**Q:** Service for Nessie?  
**Answer:** `Data Protection Service`  
**Why:** Service creation.

**Q:** Task for Troy?  
**Answer:** `AmazonSync`  
**Why:** Scheduled task.

**Q:** Troy flag?  
**Answer:** `THM{c2_is_on_schedule!}`  
**Why:** Ran the sample.

**Q:** Parent of Odin?  
**Answer:** `C:\Windows\explorer.exe`  
**Why:** Run key start.

**Q:** Odin's last output?  
**Answer:** `Done doing bad stuff!`  
**Why:** Console output.

**Q:** Kitten flag?  
**Answer:** `THM{persisting_in_basket!}`  
**Why:** Ran the sample.

---

## Task 6: Impact

**Q:** Biggest threat to Windows networks?  
**Answer:** `Ransomware`  
**Why:** Impact.

**Q:** Best stage to stop an attack?  
**Answer:** `Initial Access`  
**Why:** Earliest point.
