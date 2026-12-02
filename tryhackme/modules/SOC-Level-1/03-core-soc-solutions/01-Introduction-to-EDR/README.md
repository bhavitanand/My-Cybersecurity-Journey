# TryHackMe Room: Introduction to EDR

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

How EDR collects endpoint telemetry, detects threats and supports investigation.

---

## Task 2: What is an EDR?

**Q:** Which EDR feature provides complete context for detections?  
**Answer:** `Visibility`  
**Why:** EDR shows the process tree and surrounding activity.

**Q:** Which process spawned sc.exe?  
**Answer:** `cmd.exe`  
**Why:** It is the parent in the process tree.

---

## Task 3: Beyond the Antivirus

**Q:** In the analogy, what represents an AV?  
**Answer:** `immigration check`  
**Why:** It checks against known bad entries at the door only.

**Q:** Which legitimate process was hijacked?  
**Answer:** `svchost.exe`  
**Why:** Attackers hide inside trusted Windows processes.

**Q:** Which solution might mark this activity as clean?  
**Answer:** `Antivirus`  
**Why:** It does not follow behaviour over time.

---

## Task 4: How an EDR Works

**Q:** Which component collects telemetry from endpoints?  
**Answer:** `Agent`  
**Why:** It runs on each host.

**Q:** An EDR agent is also known as?  
**Answer:** `sensor`  
**Why:** Another name for the same component.

---

## Task 5: EDR Telemetry

**Q:** Which telemetry helps detect C2 communications?  
**Answer:** `Network Connections`  
**Why:** C2 needs outbound traffic.

**Q:** Where are Windows configuration settings primarily stored?  
**Answer:** `registry`  
**Why:** The registry holds system and application settings.

---

## Task 6: Detection and Response

**Q:** Which feature identifies threats from known malicious behaviours?  
**Answer:** `IOC Matching`  
**Why:** Compares activity with known indicators.

---

## Task 7: Investigate an Alert

**Q:** Which tool did CMD.exe launch to download the payload on DESKTOP-HR01?  
**Answer:** `CURL.exe`  
**Why:** Seen in the process chain.

**Q:** Path of the downloaded malware on DESKTOP-HR01?  
**Answer:** `C:\Users\Public\install.exe`  
**Why:** Taken from the alert details.

**Q:** Path of the suspicious syncsvc.exe on WIN-ENG-LAPTOP03?  
**Answer:** `C:\Users\haris.khan\AppData\Local\Temp\syncsvc.exe`  
**Why:** Running from Temp is a warning sign.

**Q:** URL used for the exfiltration attempt?  
**Answer:** `https://files-wetransfer.com/upload/session/ab12cd34ef56/dump_2025.dmp`  
**Why:** A look-alike file-sharing domain.

**Q:** How did Threat Intel label UpdateAgent.exe on DESKTOP-DEV01?  
**Answer:** `Known internal IT utility tool`  
**Why:** So that one is benign.
