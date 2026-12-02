# TryHackMe Room: Tempest

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Full intrusion from a malicious document to domain persistence.

---

## Task 3: Evidence integrity

**Q:** SHA256 of capture.pcapng?  
**Answer:** `CB3A1E6ACFB246F256FBFEFDB6F494941AA30A5A7C3F5258C3E63CFA27A23DC6`  
**Why:** Hash tool.

**Q:** SHA256 of sysmon.evtx?  
**Answer:** `665DC3519C2C235188201B5A8594FEA205C3BCBC75193363B87D2837ACA3C91F`  
**Why:** Hash tool.

**Q:** SHA256 of windows.evtx?  
**Answer:** `D0279D5292BC5B25595115032820C978838678F4333B725998CFE9253E186D60`  
**Why:** Hash tool.

---

## Tasks 4-5: Initial access

**Q:** Malicious document?  
**Answer:** `free_magicules.doc`  
**Why:** Sysmon.

**Q:** User and machine?  
**Answer:** `benimaru-TEMPEST`  
**Why:** Sysmon.

**Q:** Word PID?  
**Answer:** `496`  
**Why:** Sysmon.

**Q:** Resolved IP of the malicious domain?  
**Answer:** `167.71.199.191`  
**Why:** DNS.

**Q:** CVE number?  
**Answer:** `2022-30190`  
**Why:** Follina.

**Q:** Payload write location?  
**Answer:** `C:\Users\benimaru\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`  
**Why:** Decoded command.

**Q:** Stage 2 binary SHA256?  
**Answer:** `CE278CA242AA2023A4FE04067B0A32FBD3CA1599746C160949868FFC7FC3D7D8`  
**Why:** Sysmon.

**Q:** C2 domain and port?  
**Answer:** `resolvecyber.xyz:80`  
**Why:** Network events.

---

## Task 6: Traffic

**Q:** Payload URL in the document?  
**Answer:** `http://phishteam.xyz/02dcf07/index.html`  
**Why:** PCAP.

**Q:** C2 encoding?  
**Answer:** `base64`  
**Why:** PCAP.

**Q:** Parameter carrying results?  
**Answer:** `q`  
**Why:** PCAP.

**Q:** URL polled for commands?  
**Answer:** `/9ab62b5`  
**Why:** PCAP.

**Q:** HTTP method?  
**Answer:** `GET`  
**Why:** PCAP.

**Q:** Compiler language?  
**Answer:** `nim`  
**Why:** User-Agent.

---

## Task 7: Discovery

**Q:** Password found on the machine?  
**Answer:** `infernotempest`  
**Why:** Decoded command output.

**Q:** Port that gives a remote shell?  
**Answer:** `5985`  
**Why:** WinRM.

**Q:** Binary used for the proxy (SHA256)?  
**Answer:** `8A99353662CCAE117D2BB22EFD8C43D7169060450BE413AF763E8AD7522D2451`  
**Why:** Sysmon.

**Q:** Tool?  
**Answer:** `chisel`  
**Why:** Hash lookup.

**Q:** Service used to authenticate?  
**Answer:** `winrm`  
**Why:** Logs.

---

## Task 8: Privilege escalation

**Q:** Binary and SHA256?  
**Answer:** `spf.exe,8524FBC0D73E711E69D60C64F1F1B7BEF35C986705880643DD4D5E17779E586D`  
**Why:** Sysmon.

**Q:** Tool?  
**Answer:** `printspoofer`  
**Why:** Hash lookup.

**Q:** Privilege abused?  
**Answer:** `SeImpersonatePrivilege`  
**Why:** How PrintSpoofer works.

**Q:** Second C2 binary?  
**Answer:** `final.exe`  
**Why:** Sysmon.

**Q:** Port used?  
**Answer:** `8080`  
**Why:** Network events.

---

## Task 9: Actions on objectives

**Q:** Accounts created?  
**Answer:** `shion,shuna`  
**Why:** Command lines.

**Q:** Missing option in the failed attempt?  
**Answer:** `/add`  
**Why:** Command line.

**Q:** Account creation event ID?  
**Answer:** `4720`  
**Why:** Windows event.

**Q:** Command adding a local admin?  
**Answer:** `net localgroup administrators /add shion`  
**Why:** Command line.

**Q:** Group addition event ID?  
**Answer:** `4732`  
**Why:** Windows event.

**Q:** Persistence command?  
**Answer:** `C:\Windows\system32\sc.exe \\TEMPEST create TempestUpdate2 binpath= C:\ProgramData\final.exe start= auto`  
**Why:** Service creation.
