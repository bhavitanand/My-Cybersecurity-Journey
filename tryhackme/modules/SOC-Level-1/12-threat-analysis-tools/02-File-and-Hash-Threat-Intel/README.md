<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-12-threat-analysis-tools-02-file-and-hash-threat-intel.svg" alt="File and Hash Threat Intel banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: File and Hash Threat Intel

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (File Enrichment)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/fileandhashthreatintel"><img src="https://cdn-images.tryhackme.com/room-icons/5fc2847e1bbebc03aa89fbf2-1754051466692" width="110" alt="File and Hash Threat Intel room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/fileandhashthreatintel"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room is about **enriching a suspicious file** using its name, path, hash and sandbox behaviour.

It covers:

- Filename and path heuristics
- Hashing on Windows and Linux
- VirusTotal and MalwareBazaar
- Sandbox reports and their limits
- A ransomware sample challenge

> Names change, the **hash** does not unless the bytes do

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Scenario and lab | ✔ |
| 2 | Filenames and Paths | Heuristics | ✔ |
| 3 | File Hash Lookup | Reputation | ✔ |
| 4 | Sandbox Analysis | Behaviour | ✔ |
| 5 | Threat Intelligence Challenge | Practice | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Verify, enrich, decide
- Staging locations
- Detection ratios and family tags
- Mapping behaviour to ATT&CK

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("File found")
        n1("Hash")
        n2("Reputation lookup")
        n0 --> n1
        n1 --> n2
    end
    subgraph r1[" "]
        direction LR
        n3("Sandbox behaviour")
        n4("ATT&CK mapping")
        n5("Verdict")
        n3 --> n4
        n4 --> n5
    end
    r0 --> r1
    style r0 fill:transparent,stroke:transparent
    style r1 fill:transparent,stroke:transparent
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c3
    class n4 c4
    class n5 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((File and Hash Threat Intel))
    Introduction
      Scenario and lab
    Filenames and Paths
      Heuristics
    File Hash Lookup
      Reputation
    Sandbox Analysis
      Behaviour
    Threat Intelligence Challenge
      Practice
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

The lab provides an offline tool, **TryDetectThis**, so answers do not change as live intelligence does.

---

## Task 2: Filenames and Paths

**Room Objective:**  
Spot suspicious names and locations.

---

### Key Learning

- Names and paths are early, weak but quick clues
- Double extensions hide the real type
- Unusual folders raise priority

---

| Heuristic | Example |
|----------|---------|
| Double extension | `invoice.pdf.exe` |
| System impersonation | `scvhost.exe` |
| Random name | `jh8F21.exe` |
| Blending in | `backup-2300.exe` |

Watch `C:\Users\Public`, `C:\Windows\Temp` and `C:\ProgramData`. These raise suspicion but do not prove anything alone.

---

A system file name in the wrong folder is more telling than an odd name. These clues set priority; they do not give a verdict.

---

### Q1: One of the files in the CTI Files folder shows one of these indicators. Identify the file and the property.

`payroll.pdf, Double extensions`

> [!NOTE]
> **Explanation:**  
> Its real extension is hidden behind `.pdf`.

---

### Insight

> [!TIP]
> Location is part of a file's identity

---

### Common Struggles

> [!WARNING]
> - Concluding from the name alone

---

## Task 3: File Hash Lookup

**Room Objective:**  
Hash files and look them up.

---

### Key Learning

- The hash links my file to everyone else's observations
- Family labels summarise vendor views
- First seen time indicates age

---

```powershell
Get-FileHash -Algorithm SHA256 bl0gger.exe
certutil -hashfile bl0gger.exe SHA256
```

```bash
sha256sum bl0gger.exe
```

In VirusTotal, read the detection ratio, threat labels, first submission time, signature, properties, relations and behaviour. MalwareBazaar adds family and campaign tags and YARA rules (`sha256:<hash>`). A family tag can matter even with few detections.

---

First submission time helps judge age. A very new file with few detections is not reassuring, because vendors may not have caught up.

---

### Q1: What is the SHA256 hash of the file bl0gger?

`2672b6688d7b32a90f9153d2ff607d6801e6cbde61f509ed36d0450745998d58`

> [!NOTE]
> **Explanation:**  
> Generated from the file.

---

### Q2: What is the threat classification label used to identify the malicious file?

`trojan.graftor/flystudio`

> [!NOTE]
> **Explanation:**  
> The popular threat label in the lookup.

---

### Q3: When was the file first submitted for analysis?

`2025-05-15 12:03:49`

> [!NOTE]
> **Explanation:**  
> From the submission history.

---

### Q4: Which vendor classified the Morse-Code-Analyzer file as non-malicious?

`CyberFortress`

> [!NOTE]
> **Explanation:**  
> Found in the vendor verdict list.

---

### Q5: What MITRE technique has been flagged for persistence and privilege escalation for the Morse-Code-Analyzer file?

`DLL Side-Loading`

> [!NOTE]
> **Explanation:**  
> A legitimate program is made to load a malicious DLL.

---

### Insight

> [!TIP]
> Few detections can mean new, not safe

---

### Common Struggles

> [!WARNING]
> - Reading only the detection ratio

---

## Task 4: Sandbox Analysis

**Room Objective:**  
Confirm behaviour and collect runtime IOCs.

---

### Key Learning

- Sandboxes give runtime indicators and ATT&CK mapping
- Process trees show child programs
- Extracted URLs become indicators

---

Hybrid Analysis gives a quick behaviour tree and ATT&CK view, Joe Sandbox goes deeper. Limits: sandbox evasion, short run times, encrypted traffic and fileless techniques.

---

Command lines such as a silent `regsvr32` registration are behaviour that static lookups do not show.

---

### Q1: What tags are used to identify bl0gger.exe on Hybrid Analysis?

`BlackMoon, Discovery, windows-server-utility`

> [!NOTE]
> **Explanation:**  
> Listed in the report header.

---

### Q2: What was the stealth command line executed from the file?

`regsvr32 %WINDIR%\Media\ActiveX.ocx /s`

> [!NOTE]
> **Explanation:**  
`/s` registers the component silently.

---

### Q3: Which other process was spawned according to the process tree?

`werfault.exe`

> [!NOTE]
> **Explanation:**  
> The Windows error reporting process.

---

### Q4: Which known Windows file is payroll.pdf masquerading as?

`svchost.dll`

> [!NOTE]
> **Explanation:**  
> Seen in its sandbox details.

---

### Q5: What associated URL is linked to the file?

`hxxp://121[.]182[.]174[.]27:3000/server[.]exe`

> [!NOTE]
> **Explanation:**  
> A direct download from a raw IP (defanged here).

---

### Q6: How many extracted strings were identified from the sandbox analysis?

`454`

> [!NOTE]
> **Explanation:**  
> Count shown in the report.

---

### Insight

> [!TIP]
> Runtime behaviour is where intent shows

---

### Common Struggles

> [!WARNING]
> - Ignoring child processes

---

## Task 5: Threat Intelligence Challenge

**Room Objective:**  
Investigate `Challenge.bin.sample`.

---

### Key Learning

- Hash, label, history, dropped files, commands
- Ransom notes and shadow copy deletion identify impact
- Map behaviour to ATT&CK

---

Hash it first, then work through labels, history, dropped files and observed commands.

---

### Q1: What is the SHA256 hash of the file?

`43b0ac119ff957bb209d86ec206ea1ec3c51dd87bebf7b4a649c7e6c7f3756e7`

> [!NOTE]
> **Explanation:**  
> Used for every later lookup.

---

### Q2: What family labels are assigned to the file?

`akira, filecryptor`

> [!NOTE]
> **Explanation:**  
> Akira ransomware, which encrypts files.

---

### Q3: When was the file submitted to TryDetectThis?

`2023-07-10 08:22:15`

> [!NOTE]
> **Explanation:**  
> From the file history.

---

### Q4: Name the text file dropped during execution.

`akira_readme.txt`

> [!NOTE]
> **Explanation:**  
> The ransom note.

---

### Q5: What PowerShell command is observed to be executed?

`Get-WmiObject Win32_Shadowcopy | Remove-WmiObject`

> [!NOTE]
> **Explanation:**  
> Deletes shadow copies so files cannot be restored from them.

---

### Q6: What MITRE ATT&CK ID is associated with the command?

`T1490`

> [!NOTE]
> **Explanation:**  
> Inhibit System Recovery.

---

### Insight

> [!TIP]
> Shadow copy deletion is a late and loud sign that encryption is happening or about to

---

### Common Struggles

> [!WARNING]
> - Treating a low detection count as clean
> - Using live results that differ from the lab data
> - Trusting a quiet sandbox run

---

# Tools / Technologies Introduced

- TryDetectThis
- VirusTotal, MalwareBazaar
- Hybrid Analysis, Joe Sandbox

---

# File Enrichment Cheat Sheet

| Step | Check |
|-----|-------|
| Name and path | Anything odd? |
| Hash | Known? Which family? |
| History | How new is it? |
| Sandbox | What does it do? |
| Output | IOCs and ATT&CK IDs |

---

# Reflection

The challenge showed how quickly a hash leads to a family, a note and a recovery blocking command.

> **Name → Hash → Reputation → Behaviour**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Escalate immediately on ransomware family tags
> - Search all hosts for the hash and the dropped note
> - Check backups are intact and offline
