# TryHackMe Room: Windows Threat Detection 2

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Discovery, collection and tool transfer.

---

## Tasks 2-3: Discovery

**Q:** Privileged group of Administrator?  
**Answer:** `Administrators`  
**Why:** net user output.

**Q:** Image field of the net command?  
**Answer:** `C:\Windows\System32\net.exe`  
**Why:** Sysmon.

**Q:** First command by invoice.pdf.exe?  
**Answer:** `whoami`  
**Why:** Child process.

**Q:** Defender EDR check?  
**Answer:** `cmd /c "tasklist /v | findstr MsSense.exe || echo No MS Defender EDR"`  
**Why:** Command line.

**Q:** Exfiltration domain?  
**Answer:** `exfil.beecz.cafe`  
**Why:** DNS event.

---

## Tasks 4-5: Collection

**Q:** Password saved in Chrome?  
**Answer:** `nsAghv51BBav90!`  
**Why:** Lab password manager.

**Q:** SSH key on disk?  
**Answer:** `thm-access-database.key`  
**Why:** File search.

**Q:** Network diagram file?  
**Answer:** `thm-network-diagram-2025.pdf`  
**Why:** File search.

**Q:** Staging directory?  
**Answer:** `staging_58f1`  
**Why:** Sysmon.

**Q:** Extensions searched?  
**Answer:** `docx, pdf, xlsx`  
**Why:** Command line.

**Q:** Clipboard cmdlet?  
**Answer:** `Get-ClipBoard`  
**Why:** PowerShell.

**Q:** Exfiltration domain of the stealer?  
**Answer:** `collecteddata-storage-2025.s3.amazonaws.com`  
**Why:** DNS event.

---

## Task 6: Tool transfer

**Q:** Flag via browser?  
**Answer:** `THM{just_use_web_browser}`  
**Why:** Download method.

**Q:** Flag via curl.exe?  
**Answer:** `THM{curl_is_cool}`  
**Why:** Download method.

**Q:** Flag via certutil.exe?  
**Answer:** `THM{abusing_certutil}`  
**Why:** Built-in tool abuse.

**Q:** Flag via PowerShell IWR?  
**Answer:** `THM{power_of_powershell}`  
**Why:** Download method.
