# TryHackMe Room: Invite Only

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Challenge: pivoting from a hash and IP to a campaign.

---

## Task 1: Investigation

**Q:** File name for the hash?  
**Answer:** `syshelpers.exe`  
**Why:** Lookup.

**Q:** File type?  
**Answer:** `Win32 EXE`  
**Why:** Lookup.

**Q:** Execution parents in order?  
**Answer:** `361GJX7J,installer.exe`  
**Why:** Relations.

**Q:** Dropped file?  
**Answer:** `Aclient.exe`  
**Why:** Relations.

**Q:** Other dropped files in order?  
**Answer:** `searchhost.exe,syshelpers.exe,nat.vbs,runsys.vbs`  
**Why:** Relations.

**Q:** Linking malware family?  
**Answer:** `asyncrat`  
**Why:** Related files.

**Q:** Original report?  
**Answer:** `From Trust to Threat: Hijacked Discord Invites Used for Multi-Stage Malware Delivery`  
**Why:** Web search.

**Q:** Cookie-stealing tool?  
**Answer:** `ChromeKatz`  
**Why:** Report.

**Q:** Phishing technique?  
**Answer:** `ClickFix`  
**Why:** Report.

**Q:** Redirecting platform?  
**Answer:** `Discord`  
**Why:** Report.
