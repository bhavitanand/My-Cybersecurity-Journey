# TryHackMe Room: ItsyBitsy

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Challenge: investigate a C2 communication alert.

---

## Task 2: Investigation

**Q:** Events in March 2022?  
**Answer:** `1482`  
**Why:** Time filter.

**Q:** Suspect IP?  
**Answer:** `192.166.65.54`  
**Why:** Source field.

**Q:** Windows binary used to download?  
**Answer:** `bitsadmin`  
**Why:** User-Agent.

**Q:** File-sharing site?  
**Answer:** `pastebin.com`  
**Why:** Host field.

**Q:** Full C2 URL?  
**Answer:** `pastebin.com/yTg0Ah6a`  
**Why:** Host and URI.

**Q:** File accessed?  
**Answer:** `secret.txt`  
**Why:** Page content.

**Q:** Secret code?  
**Answer:** `THM{SECRET__CODE}`  
**Why:** File content.
