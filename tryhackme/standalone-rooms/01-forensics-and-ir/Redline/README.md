<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-01-forensics-and-ir-redline.svg" alt="Redline banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Redline

**Path:** Stand-alone room (Endpoint Forensics)  
**Module Type:** Hands-on  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/btredlinejoxr3d"><img src="https://cdn-images.tryhackme.com/room-icons/235b72310de986c8c5185959c47f38dc.jpeg" width="110" alt="Redline room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/btredlinejoxr3d"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Collector script")
    n1("Run on suspect host")
    n2("mans session")
    n3("Timeline and IOCs")
    n4("Findings")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c4
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Redline))
    Introduction
      What Redline collects
    Data Collection
      Collector types
    Interface
      Analysis views
    Standard Collector Analysis
      Persistence hunt
    IOC Search Collector
      Building IOCs
    IOC Search Analysis
      Lateral movement tool
    Endpoint Investigation
      Ransomware
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Know what Redline can gather.

### Key Learning

Registry (Windows), running processes, memory images (before Windows 10), browser history, suspicious strings and more.

---

### Where Triage Fits

Deep memory analysis takes time, and during triage the first question is only whether something is wrong and roughly what kind of thing. Redline gives that high-level view through a graphical interface, covering registry data, processes, memory images (before Windows 10), browser history and strings. It installs from an MSI.

---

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

---

### What Each Script Tab Controls

| Tab | Data |
|-----|------|
| Memory | Process listing, drivers, hook detection (older Windows), memory image |
| Disk | Partitions, volumes, file enumeration |
| System | OS details, restore points, registry hives, user accounts, prefetch |
| Network | Network information and browser history |
| Other | Services, tasks and hashes |

Reviewing the script is the important step. Some options only apply to certain platforms or Windows versions, and a standard collection in this room deliberately leaves out hook detection and the memory image to keep it quick. Import of the resulting session can itself take several minutes.

---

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

> [!TIP]
> The script settings decide what questions you can answer later. Data not collected cannot be analysed.

### Common Struggles

> [!WARNING]
> - Saving the collector to a non-empty folder
> - Running the batch file without elevation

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

---

### Reading Process Sub-Views

A **handle** is a process's reference to an object such as a file or registry key, so the handle list shows what it was working with. **Memory sections** highlight unsigned modules, which stand out because most libraries loaded by legitimate software are signed. **Ports** ties processes to connections, where command and control tends to show. Some views are empty if that data was not collected, so an empty view is a collection fact first and an evidence fact second.

---

### Q1: Where do you see the logged-in user?

System Information

### Insight

> [!TIP]
> Process name plus network behaviour is more telling than either alone.

---

## Task 4: Standard Collector Analysis

**Room Objective:**  
Find what an intruder planted on the workstation.

---

### Working a Persistence Question

An intruder who wants to return leaves something that runs later or can be found later: a scheduled task, a service, a file in an unremarkable folder, or even crafted event log entries as in this exercise. Checking tasks, event logs and file download history in turn gives three independent views of the same intrusion.

---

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

> [!NOTE]
> **Explanation:** The scheduled task posed as an Office updater; event logs and file download history supplied the rest.

### Insight

> [!TIP]
> A task name imitating a trusted vendor is a cheap and common disguise. Check its action and creator, not its name.

---

## Task 5: IOC Search Collector

**Room Objective:**  
Search with your own indicators.

### Key Learning

IOCs include hashes, IPs, domains, file names, sizes, paths and registry keys. IOC Editor builds `.ioc` files. The room's keylogger example uses file strings (`psylog.exe`, `RIDEV_INPUTSINK`), an MD5 and a size. Some search terms are unsupported and never hit. `chrome.dll` matched `RIDEV_INPUTSINK`, a false positive from a generic string.

---

### Building a Good IOC

Indicators range from exact (hash) to broad (a string). Exact ones rarely false-positive but break when the file changes by a byte. Strings survive recompilation but can match legitimate files, as the browser library did with a common input API name. Combining a name, strings, a hash and a size, then ranking files by how many hit, balances the two. IOC files are portable, so one analyst's finding can be swept across other hosts. The editor's supported platform is old, so the room points to OpenIOC Editor for newer systems.

---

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

> [!TIP]
> The file with the most distinct hits is the strongest candidate; one generic hit means little.

---

## Task 6: IOC Search Collector Analysis

**Room Objective:**  
At Osinski Inc, hunt for a lateral movement tool from two strings and a file size.

---

### Hunting from Fragments

This scenario starts with only two strings and a file size, for a suspected lateral movement tool linked to pass-the-hash. The search finds the file despite its random name, and its properties (owner, subsystem, device path, hash) then identify it. A console subsystem fits a command line utility.

---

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

> [!NOTE]
> **Explanation:** The random name in Temp hid a renamed PsExec; the hash identified it.

### Insight

> [!TIP]
> Hashes survive renaming. A legitimate admin tool in Temp under a random name is a strong signal.

---

## Task 7: Endpoint Investigation

**Room Objective:**  
Investigate a senior accountant's encrypted machine.

---

### Reconstructing a Ransomware Case

Start from the symptom (files unreadable, wallpaper changed), find the ransom note, then work backwards: what was downloaded, what was dropped, what hash it has, and which family that matches. The timeline connects these into a sequence, which is what turns separate findings into an account of the infection.

---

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

> [!NOTE]
> **Explanation:** Download history gave the entry file, the timeline showed the drop, and the hash and note identified the family.

### Common Struggles

> [!WARNING]
> - Long import times; wait before concluding data is missing

---

## Task 8: Conclusion

---

### Limits

Redline can only analyse what the collector gathered, so its conclusions are only as complete as the script settings. The timeline is a good place to search keywords and see what followed the first suspicious action.

---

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

> [!IMPORTANT]
> - Keep a standard collector ready on removable media
> - Review IOC specificity before sweeping many hosts
