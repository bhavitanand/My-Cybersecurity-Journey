# TryHackMe Room: Redline

**Path:** Stand-alone room (Endpoint Forensics)  
**Module Type:** Hands-on  
**Difficulty:** Medium  
**Status:** Completed  

---

# Summary

Redline, from FireEye, gives a fast, broad view of a possibly compromised Windows, Linux or macOS endpoint. The room covers the three collector types, the analysis interface, indicator-driven collection with IOC Editor, and ends in a ransomware investigation.

Its place next to Volatility:

> **Redline is for quick triage; Volatility is for going deep into memory.**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | What Redline collects | ✔ |
| 2 | Data Collection | Collector types | ✔ |
| 3 | Interface | Analysis views | ✔ |
| 4 | Standard Collector Analysis | Persistence hunt | ✔ |
| 5 | IOC Search Collector | Building IOCs | ✔ |
| 6 | IOC Search Analysis | Lateral movement tool | ✔ |
| 7 | Endpoint Investigation | Ransomware | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Scripted collection and `.mans` sessions
- Processes, handles, memory sections, ports
- Timeline, TimeWrinkles and TimeCrunches
- Indicators of Compromise and false positives
- Masquerading files

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Know what Redline can gather.

### Key Learning

Registry (Windows), running processes, memory images (before Windows 10), browser history, suspicious strings and more.

### Q1: Which company created Redline?

FireEye

---

## Task 2: Data Collection

**Room Objective:**  
Choose and run a collector.

### Key Learning

| Collector | Gathers | Time |
|-----------|---------|------|
| Standard | Minimum useful set | Minutes |
| Comprehensive | Most data | An hour or more |
| IOC Search (Windows) | Data matching IOC files | Depends on indicators |

Choose the target OS, edit the script (Memory, Disk, System, Network, Other tabs), save to an **empty** folder, run `RunRedlineAudit.bat` as administrator, then open the resulting `AnalysisSession1.mans`. Later runs increment the number.

### Q1: Which collection method takes the least time?

Standard Collector

### Q2: Which method runs collection against known indicators from a ransomware report?

IOC Search Collector

### Q3: Which script starts collection?

RunRedlineAudit.bat

### Q4: Under which option do you collect disk and volume data?

Disk Enumeration

### Q5: Default result filename?

AnalysisSession1.mans

### Insight

The script settings decide what questions you can answer later. Data not collected cannot be analysed.

### Common Struggles

- Saving the collector to a non-empty folder
- Running the batch file without elevation

---

## Task 3: The Redline Interface

**Room Objective:**  
Find each kind of evidence.

### Key Learning

| View | Look for |
|------|----------|
| System Information | OS, BIOS, logged-in user |
| Processes: Handles | Files, keys and resources a process holds |
| Processes: Memory Sections | Unsigned DLLs |
| Processes: Strings | Captured strings |
| Processes: Ports | Connections; `explorer.exe` or `notepad.exe` talking outbound is suspicious |
| Registry, Services, Tasks | Persistence |
| Event Logs | PowerShell, logons, account creation |
| Timeline | Create, change, modify and access events |

**TimeWrinkles** narrow the timeline around a known time; **TimeCrunches** hide repeated same-type events within a minute.

### Q1: Where do you see the logged-in user?

System Information

### Insight

Process name plus network behaviour is more telling than either alone.

---

## Task 4: Standard Collector Analysis

**Room Objective:**  
Find what an intruder planted on the workstation.

### Q1: Operating system detected?

Windows Server 2019 Standard 17763

### Q2: Check the rest of System Information

No answer needed.

### Q3: Suspicious scheduled task?

MSOfficeUpdateFa.ke

### Q4: Message left by the intruder in the task?

THM-p3R5IStENCe-m3Chani$m

### Q5: Event ID created with source "THM-Redline-User" and type ERROR?

546

### Q6: Message for that Event ID?

Someone cracked my password. Now I need to rename my puppy-++-

### Q7: Full URL the intruder downloaded from?

A file-transfer link on wormhole.app (the single-use download URL is not reproduced here).

### Q8: Full path of the downloaded file?

C:\Program Files (x86)\Windows Mail\SomeMailFolder\flag.txt

### Q9: Message in the file?

THM{600D-C@7cH-My-FR1EnD}

**Explanation:** The scheduled task posed as an Office updater; event logs and file download history supplied the rest.

### Insight

A task name imitating a trusted vendor is a cheap and common disguise. Check its action and creator, not its name.

---

## Task 5: IOC Search Collector

**Room Objective:**  
Search with your own indicators.

### Key Learning

IOCs include hashes, IPs, domains, file names, sizes, paths and registry keys. IOC Editor builds `.ioc` files. The room's keylogger example uses file strings (`psylog.exe`, `RIDEV_INPUTSINK`), an MD5 and a size. Some search terms are unsupported and never hit. `chrome.dll` matched `RIDEV_INPUTSINK`, a false positive from a generic string.

### Q1: Actual filename of the keylogger?

psylog.exe

### Q2: What name is it masquerading as?

THM1768.exe

### Q3: Owner of the file?

WIN-2DET5DP0NPT\charles

### Q4: File size in bytes?

35400

### Q5: Full path of the .ioc file after analysis?

C:\Users\charles\Desktop\Keylogger-IOCSearch\IOCs\keylogger.ioc

### Insight

The file with the most distinct hits is the strongest candidate; one generic hit means little.

---

## Task 6: IOC Search Collector Analysis

**Room Objective:**  
At Osinski Inc, hunt for a lateral movement tool from two strings and a file size.

### Q1: Full path of the matching file?

C:\Users\Administrator\AppData\Local\Temp\8eJv8w2id6IqN85dfC.exe

### Q2: Folder only?

C:\Users\Administrator\AppData\Local\Temp\

### Q3: Owner?

BUILTIN\Administrators

### Q4: Subsystem?

Windows_CUI

### Q5: Device path?

\Device\HarddiskVolume2

### Q6: SHA-256?

57492d33b7c0755bb411b22d2dfdfdf088cbbfcd010e30dd8d425d5fe66adff4

### Q7: Real filename behind the hash?

PsExec.exe

**Explanation:** The random name in Temp hid a renamed PsExec; the hash identified it.

### Insight

Hashes survive renaming. A legitimate admin tool in Temp under a random name is a strong signal.

---

## Task 7: Endpoint Investigation

**Room Objective:**  
Investigate a senior accountant's encrypted machine.

### Q1: Product name?

Windows 7 Home Basic

### Q2: Note left on the Desktop?

_R_E_A_D___T_H_I_S___AJYG1O_.txt

### Q3: Windows Defender service DLL?

MpSvc.dll

### Q4: Zip file the user downloaded?

eb5489216d4361f9e3650e6a6332f7ee21b0bc9f3f3a4018c69733949be1d481.zip

### Q5: Malicious executable dropped on the Desktop?

Endermanch@Cerber5.exe

### Q6: Its MD5?

fe1bc60a95b2c2d77cd5d232296a7fa4

### Q7: Ransomware name?

Cerber

**Explanation:** Download history gave the entry file, the timeline showed the drop, and the hash and note identified the family.

### Common Struggles

- Long import times; wait before concluding data is missing

---

## Task 8: Conclusion

### Q1: Read the above

No answer needed.

---

# Tools / Technologies Introduced

- Redline, IOC Editor, OpenIOC

---

# Cheat Sheet

| Question | Redline view |
|----------|--------------|
| Persistence? | Tasks, Services, Registry |
| C2? | Processes, Ports |
| How did it arrive? | File Download History |
| When? | Timeline with TimeWrinkles |

---

# Reflection

Two ideas carried through: collect with the question in mind, and trust hashes over names.

### From a SOC / DFIR POV

- Keep a standard collector ready on removable media
- Review IOC specificity before sweeping many hosts
