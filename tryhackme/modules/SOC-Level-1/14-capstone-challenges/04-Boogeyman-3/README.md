# TryHackMe Room: Boogeyman 3

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Domain-wide compromise ending in ransomware.

---

## Task 2: Investigation

**Q:** PID of the stage 1 process?  
**Answer:** `6392`  
**Why:** Process events.

**Q:** File implant command?  
**Answer:** `"C:\Windows\System32\xcopy.exe" /s /i /e /h D:\review.dat C:\Users\EVAN~1.HUT\AppData\Local\Temp\review.dat`  
**Why:** Command line.

**Q:** Execution command?  
**Answer:** `"C:\Windows\System32\rundll32.exe" D:\review.dat,DllRegisterServer`  
**Why:** Command line.

**Q:** Scheduled task?  
**Answer:** `Review`  
**Why:** Persistence.

**Q:** C2 address?  
**Answer:** `165.232.170.151:80`  
**Why:** Network events.

**Q:** UAC bypass process?  
**Answer:** `fodhelper.exe`  
**Why:** Process events.

**Q:** Credential tool link?  
**Answer:** `https://github.com/gentilkiwi/mimikatz/releases/download/2.2.0-20220919/mimikatz_trunk.zip`  
**Why:** Command line.

**Q:** First dumped credential?  
**Answer:** `itadmin:F84769D250EB95EB2D7D8B4A1C5613F2`  
**Why:** Lab logs.

**Q:** File read from the share?  
**Answer:** `IT_Automation.ps1`  
**Why:** Logs.

**Q:** New credentials found?  
**Answer:** `QUICKLOGISTICS\allan.smith:Tr!ckyP@ssw0rd987`  
**Why:** Lab script.

**Q:** Lateral movement target?  
**Answer:** `WKSTN-1327`  
**Why:** Command line.

**Q:** Parent process on the second host?  
**Answer:** `wsmprovhost.exe`  
**Why:** PowerShell remoting.

**Q:** Next dumped credential?  
**Answer:** `administrator:00f80f2538dcb54e7adc715c0e7091ec`  
**Why:** Lab logs.

**Q:** Other DCSync account?  
**Answer:** `backupda`  
**Why:** Logs.

**Q:** Ransomware download link?  
**Answer:** `http://ff.sillytechninja.io/ransomboogey.exe`  
**Why:** Command line.
