# TryHackMe Room: Windows Logging for SOC

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Security, Sysmon and PowerShell logs.

---

## Tasks 2-3: Authentication

**Q:** Log and ID of a successful login?  
**Answer:** `Security / 4624`  
**Why:** Logon event.

**Q:** Brute-forcing IP?  
**Answer:** `10.10.53.248`  
**Why:** Failed logons.

**Q:** Breached user?  
**Answer:** `Administrator`  
**Why:** Success after failures.

**Q:** Logon ID of the malicious RDP login?  
**Answer:** `0x183C36D`  
**Why:** Logon Type 10.

---

## Task 4: User management

**Q:** User created by the attacker?  
**Answer:** `svc_sysrestore`  
**Why:** Account creation event.

**Q:** Groups it was added to?  
**Answer:** `Backup Operators, Remote Desktop Users`  
**Why:** Group events.

**Q:** Same Logon ID as before?  
**Answer:** `Yea`  
**Why:** Same session.

---

## Tasks 5-6: Sysmon

**Q:** Sarah's browser?  
**Answer:** `Google Chrome`  
**Why:** Process events.

**Q:** Downloaded file?  
**Answer:** `C:\Users\sarah.miller\Downloads\ckjg.exe`  
**Why:** File creation.

**Q:** Download URL?  
**Answer:** `http://gettsveriff.com/bgj3/ckjg.exe`  
**Why:** Stream hash event.

**Q:** Persistence file?  
**Answer:** `C:\Users\sarah.miller\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\DeleteApp.url`  
**Why:** Startup folder.

**Q:** C2 server?  
**Answer:** `193.46.217.4:7777`  
**Why:** Network event.

**Q:** C2 domain?  
**Answer:** `hkfasfsafg.click`  
**Why:** DNS event.

---

## Task 7: PowerShell

**Q:** First command in the history?  
**Answer:** `Get-ComputerInfo`  
**Why:** History file.

**Q:** History file creation date?  
**Answer:** `May 18, 2025`  
**Why:** File properties.

**Q:** Flag in another user's history?  
**Answer:** `THM{it_was_me!}`  
**Why:** Checked all profiles.
