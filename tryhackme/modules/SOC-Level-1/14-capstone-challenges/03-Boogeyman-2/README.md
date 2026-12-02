# TryHackMe Room: Boogeyman 2

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Malicious resume traced through email and memory forensics.

---

## Task 2: Investigation

**Q:** Phishing sender?  
**Answer:** `westaylor23@outlook.com`  
**Why:** Headers.

**Q:** Victim?  
**Answer:** `maxine.beck@quicklogisticsorg.onmicrosoft.com`  
**Why:** Headers.

**Q:** Attachment?  
**Answer:** `Resume_WesleyTaylor.doc`  
**Why:** Email.

**Q:** Attachment MD5?  
**Answer:** `52c4384a0b9e248b95804352ebec6c5b`  
**Why:** md5sum.

**Q:** Stage 2 URL?  
**Answer:** `https://files.boogeymanisback.lol/aa2a9c53cbb80416d3b47d85538d9971/update.png`  
**Why:** Macro analysis.

**Q:** Process running stage 2?  
**Answer:** `wscript.exe`  
**Why:** Memory.

**Q:** Stage 2 path?  
**Answer:** `C:\ProgramData\update.js`  
**Why:** Memory.

**Q:** PID and parent PID?  
**Answer:** `4260 / 1124`  
**Why:** Process list.

**Q:** Binary download URL?  
**Answer:** `https://files.boogeymanisback.lol/aa2a9c53cbb80416d3b47d85538d9971/update.exe`  
**Why:** Memory.

**Q:** C2 process PID?  
**Answer:** `6216`  
**Why:** Network scan.

**Q:** C2 process path?  
**Answer:** `C:\Windows\Tasks\updater.exe`  
**Why:** Memory.

**Q:** C2 address?  
**Answer:** `128.199.95.189:8080`  
**Why:** Network scan.

**Q:** Attachment path in memory?  
**Answer:** `C:\Users\maxine.beck\AppData\Local\Microsoft\Windows\INetCache\Content.Outlook\WQHGZCFI\Resume_WesleyTaylor (002).doc`  
**Why:** File scan.

- Persistence used a daily scheduled task named Updater that runs hidden, encoded PowerShell.
