# TryHackMe Room: Windows Threat Detection 1

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Initial access through RDP, phishing and USB.

---

## Tasks 2-3: RDP

**Q:** MITRE ID for a vulnerable mail server?  
**Answer:** `T1190`  
**Why:** Exploit public-facing application.

**Q:** Access via a malicious attachment?  
**Answer:** `Phishing`  
**Why:** Definition.

**Q:** Most brute-forced user?  
**Answer:** `Administrator`  
**Why:** Failed logons.

**Q:** IP that got in?  
**Answer:** `203.205.34.107`  
**Why:** Logon Type 10.

**Q:** Attacker's workstation name?  
**Answer:** `DESKTOP-QNBC4UU`  
**Why:** Logon details.

---

## Tasks 4-5: Phishing

**Q:** Flag from www.skype.com?  
**Answer:** `THM{misleading_extension}`  
**Why:** .com is executable.

**Q:** Next-stage URL in the LNK?  
**Answer:** `http://wp16.hqywlqpa.thm:8000/cgi-bin/f`  
**Why:** Shortcut target.

**Q:** Double-extension file?  
**Answer:** `best-cat.jpg.exe`  
**Why:** Disguised executable.

**Q:** Downloaded file?  
**Answer:** `C:\Users\Administrator\Downloads\top-cats.zip`  
**Why:** Sysmon.

**Q:** Unarchive folder?  
**Answer:** `C:\Users\Administrator\Pictures`  
**Why:** Sysmon.

**Q:** Malware process ID?  
**Answer:** `5484`  
**Why:** Process creation.

**Q:** Malicious domain?  
**Answer:** `rjj.store`  
**Why:** DNS event.

---

## Task 6: USB

**Q:** File launched from USB?  
**Answer:** `E:\Open Sandisk 4GB USB.exe`  
**Why:** Process creation.

**Q:** Dropped file?  
**Answer:** `C:\Users\Public\Documents\winupdate.exe`  
**Why:** File creation.

**Q:** Other USB infected?  
**Answer:** `F:`  
**Why:** Propagation.
