# TryHackMe Room: File and Hash Threat Intel

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Enriching files with hashes and sandboxes.

---

## Tasks 2-3: Names and hashes

**Q:** Suspicious file and property?  
**Answer:** `payroll.pdf, Double extensions`  
**Why:** Filename indicator.

**Q:** SHA256 of bl0gger?  
**Answer:** `2672b6688d7b32a90f9153d2ff607d6801e6cbde61f509ed36d0450745998d58`  
**Why:** Hash tool.

**Q:** Threat label?  
**Answer:** `trojan.graftor/flystudio`  
**Why:** VirusTotal.

**Q:** First submitted?  
**Answer:** `2025-05-15 12:03:49`  
**Why:** VirusTotal.

**Q:** Vendor calling it non-malicious?  
**Answer:** `CyberFortress`  
**Why:** Lab tool.

**Q:** Technique flagged for persistence and escalation?  
**Answer:** `DLL Side-Loading`  
**Why:** Behaviour.

---

## Task 4: Sandbox

**Q:** Hybrid Analysis tags?  
**Answer:** `BlackMoon, Discovery, windows-server-utility`  
**Why:** Report.

**Q:** Stealth command line?  
**Answer:** `regsvr32 %WINDIR%\Media\ActiveX.ocx /s`  
**Why:** Report.

**Q:** Other spawned process?  
**Answer:** `werfault.exe`  
**Why:** Process tree.

**Q:** File payroll.pdf masquerades as?  
**Answer:** `svchost.dll`  
**Why:** Report.

**Q:** Associated URL?  
**Answer:** `hxxp://121.182.174.27:3000/server.exe`  
**Why:** Report.

**Q:** Extracted strings?  
**Answer:** `454`  
**Why:** Report.

---

## Task 5: Challenge

**Q:** SHA256?  
**Answer:** `43b0ac119ff957bb209d86ec206ea1ec3c51dd87bebf7b4a649c7e6c7f3756e7`  
**Why:** Hash tool.

**Q:** Family labels?  
**Answer:** `akira, filecryptor`  
**Why:** Lab tool.

**Q:** Submission time?  
**Answer:** `2023-07-10 08:22:15`  
**Why:** Lab tool.

**Q:** Dropped text file?  
**Answer:** `akira_readme.txt`  
**Why:** Ransom note.

**Q:** PowerShell command?  
**Answer:** `Get-WmiObject Win32_Shadowcopy | Remove-WmiObject`  
**Why:** Deletes shadow copies.

**Q:** ATT&CK ID?  
**Answer:** `T1490`  
**Why:** Inhibit System Recovery.
