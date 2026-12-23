<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-12-defensive-security-tooling-02-capa-the-basics.svg" alt="CAPA: The Basics banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: CAPA: The Basics

**Path:** Defensive Security Tooling  
**Module Type:** Malware Analysis (Static Analysis)  
**Difficulty:** Beginner–Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/capabasics"><img src="https://cdn-images.tryhackme.com/room-icons/capabasics-1785241444061.png" width="110" alt="CAPA: The Basics room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/capabasics"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **CAPA**, a static malware analysis tool used to identify **capabilities of executables**.

It covers:
- Static vs Dynamic analysis  
- CAPA usage & workflow  
- Interpreting CAPA outputs  
- MITRE ATT&CK + MAEC mapping  
- Malware Behavior Catalogue (MBC)  
- Capabilities, Namespaces, and Rules  

> CAPA = **Automated reverse engineering knowledge**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Intro | Static analysis + CAPA | ✔ |
| 2 | Tool Usage | Running CAPA | ✔ |
| 3 | Results Part 1 | Hashes + MITRE + MAEC | ✔ |
| 4 | Results Part 2 | MBC (Behavior) | ✔ |
| 5 | Results Part 3 | Namespaces | ✔ |
| 6 | Results Part 4 | Capabilities | ✔ |
| 7 | Deep Dive | Rule-level analysis | ✔ |
| 8 | Conclusion | Wrap-up | ✔ |

---

# Key Concepts Covered

- Static malware analysis  
- Capability-based detection  
- MITRE ATT&CK mapping  
- MAEC classification  
- MBC (Malware Behavior Catalogue)  
- Namespace-based rule grouping  

---

# Tool Overview

CAPA analyzes binaries to detect:

- Network communication  
- File system interaction  
- Persistence mechanisms  
- Process injection  
- Obfuscation techniques  

---

# Supported Inputs

- PE (Windows executables)  
- ELF (Linux binaries)  
- .NET modules  
- Shellcode  
- Sandbox reports  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Suspicious binary")
    n1("Static rules")
    n2("Capabilities")
    n3("ATT&CK and MBC mapping")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((CAPA The Basics))
    Intro
      Static analysis + CAPA
    Tool Usage
      Running CAPA
    Results Part 1
      Hashes + MITRE + MAEC
    Results Part 2
      MBC Behavior
    Results Part 3
      Namespaces
    Results Part 4
      Capabilities
    Deep Dive
      Rule-level analysis
    Conclusion
      Wrap-up
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### Key Learning

- Two analysis types:
  - Static → analyze without execution  
  - Dynamic → run and observe  

- CAPA = static capability detection  

---

### Insight

> [!TIP]
> CAPA tells you **what malware can do**, not just what it is

---

## Task 2: Tool Usage

---

### Commands

```bash
capa.exe .\cryptbot.bin
capa.exe .\cryptbot.bin -v
capa.exe .\cryptbot.bin -vv
``` 

---

### Key Options

| Option | Purpose |
|------|--------|
| -h | Help |
| -v | Verbose |
| -vv | Very verbose |
| -j | JSON output |

---

### PowerShell

```powershell
Get-Content .\cryptbot.txt
```

---

### Key Learning

- Use pre-generated reports for faster analysis  

---

### Insight

> [!TIP]
> Real DFIR rarely runs tools live → mostly analyze outputs

---

## Task 3: General Info + MITRE + MAEC

---

### File Metadata

- MD5 / SHA1 / SHA256  
- OS → Windows  
- Format → PE  
- Arch → i386  

---

### MITRE ATT&CK

Example:



Defense Evasion → Obfuscated Files → T1027



---

### Key Techniques Identified

- Obfuscation → T1027  
- Sandbox Evasion → T1497  
- PowerShell Execution → T1059  
- Persistence → Scheduled Tasks  

---

### MAEC

| Value | Meaning |
|------|--------|
| Launcher | Executes actions |
| Downloader | Fetches payloads |

---

### Key Learning

- MITRE → attacker behavior  
- MAEC → malware classification  

---

### Insight

> [!TIP]
> This is where malware analysis becomes **threat intelligence**

---

## Task 4: Malware Behavior Catalogue (MBC)

---

### Structure

```

OBJECTIVE → BEHAVIOR → METHOD → IDENTIFIER

```

---

### Example

```

DATA → Encode Data → Base64 → C0026.001

```

---

### Objectives

- Execution  
- Persistence  
- Discovery  
- Defense Evasion  
- Communication  

---

### Micro-Behaviors

| Behavior | ID |
|--------|----|
| Create Process | C0017 |
| HTTP Communication | C0002 |
| Encode Data | C0026 |

---

### Key Learning

- MBC = standardized malware behavior mapping  

---

### Insight

> [!TIP]
> MBC = bridge between raw analysis and structured reporting

---

## Task 5: Namespaces

---

### Format

```

Capability → TLN → Namespace

```

---

### Example

```

reference anti-VM strings → anti-analysis → anti-vm/vm-detection

```

---

### Important TLNs

| TLN | Purpose |
|----|--------|
| anti-analysis | Evasion techniques |
| communication | Network activity |
| persistence | Long-term access |
| host-interaction | File/process actions |
| data-manipulation | Encoding/encryption |
| impact | Damage / crypto |

---

### Key Learning

- Namespaces group similar behaviors  

---

### Insight

> [!TIP]
> Namespace = context → helps fast triage

---

## Task 6: Capability Analysis

---

### Example Capabilities

- Anti-VM detection  
- HTTP communication  
- Base64 encoding  
- XOR encoding  
- File read/write  
- Process creation  
- PowerShell execution  
- Scheduled tasks  

---

### Example Mapping

```

Capability: schedule task via schtasks
→ TLN: persistence
→ Namespace: scheduled-tasks
→ Rule: schedule-task-via-schtasks.yml

````

---

### Key Learning

- Capability = rule match  
- Rule name = capability name  

---

### Insight

> [!TIP]
> CAPA is literally telling you **malware playbook**

---

## Task 7: Deep Analysis (-vv + JSON)

---

### Command

```bash
capa -j -vv .\cryptbot.bin > cryptbot_vv.json
```


### Tool

- CAPA Web Explorer  

---

### Features

- Rule inspection  
- Regex matching  
- Global search filtering  

---

### Example Detection Logic


string: /schtasks/i
string: //create /i


---

### Key Learning

- Rules = pattern matching + logic  

---

### Insight

> [!TIP]
> This is where you transition into **reverse engineering mindset**

---


## Task 8: Conclusion

---

### Key Takeaways

- CAPA automates malware capability detection  
- Bridges:
  - Reverse engineering  
  - Threat intelligence  
  - DFIR workflows  

---

# CAPA Cheat Sheet

---

## What CAPA Detects

| Category | Examples |
|---------|--------|
| Persistence | Scheduled tasks |
| Execution | PowerShell |
| Evasion | Anti-VM |
| Communication | HTTP |
| Data | Base64/XOR |
| Impact | Crypto mining |

---

## Workflow

```

Binary → CAPA → Capabilities → MITRE → Investigation

```

---

# Additional Room Questions

> [!NOTE]
> I completed the room a long time ago and no longer have access to it or to my answers for these questions, so these particular answers are taken from the walkthroughs referenced here, with credit to their authors. All other answers in this writeup are my own.

References: [Farros on DEV](https://dev.to/farros/capa-the-basics-tryhackme-write-up-3gea), [Saimese](https://saimese.github.io/saimese-cybersecurity-network/walkthroughs/capa-the-basics)

## Task 2

### Q1: Shortest option that lists the tool's parameters?

`-h`

> [!NOTE]
> **Explanation:**  
> Help lists every option.

### Q2: Option for detailed capability information?

`-v`

> [!NOTE]
> **Explanation:**  
> Verbose output.

### Q3: Option for very verbose information?

`-vv`

> [!NOTE]
> **Explanation:**  
> Shows how each rule matched.

### Q4: Cmdlet that reads the content of a file?

`Get-Content`

> [!NOTE]
> **Explanation:**  
> Used to read the saved report.

## Task 3

### Q1: SHA-256 of `cryptbot.bin`?

`ae7bc6b6f6ecb206a7b957e4bb86e0d11845c5b2d9f7a00a482bef63b567ce4c`

> [!NOTE]
> **Explanation:**  
> Listed in the general information block.

### Q2: Technique ID for Obfuscated Files or Information?

`T1027`

> [!NOTE]
> **Explanation:**  
> A MITRE ATT&CK technique.

### Q3: Sub-technique ID for Indicator Removal from Tools?

`T1027.005`

> [!NOTE]
> **Explanation:**  
> A sub-technique adds a suffix to the parent ID.

### Q4: MAEC value for a file that writes a file and then runs it?

`Launcher`

> [!NOTE]
> **Explanation:**  
> It launches other code.

### Q5: MAEC value for fetching more payloads from the internet?

`Downloader`

> [!NOTE]
> **Explanation:**  
> It retrieves further stages.

## Task 4

### Q1: Catalogue of malware objectives and behaviours?

`Malware Behavior Catalogue`

> [!NOTE]
> **Explanation:**  
> MBC complements ATT&CK.

### Q2: Field based on ATT&CK tactics?

`Objective`

> [!NOTE]
> **Explanation:**  
> The goal the behaviour serves.

### Q3: Identifier of the Create Process micro-behaviour?

`C0017`

> [!NOTE]
> **Explanation:**  
> Micro-behaviour IDs start with C.

### Q4: Behaviour with the identifier B0009?

`Virtual Machine Detection`

> [!NOTE]
> **Explanation:**  
> Behaviour IDs start with B.

### Q5: Micro-behaviour for obfuscating data with Base64 and XOR?

`Encode Data`

> [!NOTE]
> **Explanation:**  
> Encoding covers both.

### Q6: Micro-behaviour for starting HTTP communications?

`HTTP Communication`

> [!NOTE]
> **Explanation:**  
> A communication micro-behaviour.

## Task 5

### Q1: Top-level namespace for obfuscation, packing and anti-debugging?

`anti-analysis`

> [!NOTE]
> **Explanation:**  
> Rules for evading analysis.

### Q2: Namespace for virtual machine detection?

`anti-vm/vm-detection`

> [!NOTE]
> **Explanation:**  
> It sits under `anti-analysis`.

### Q3: Top-level namespace for maintaining access?

`persistence`

> [!NOTE]
> **Explanation:**  
> Covers surviving a restart.

### Q4: Namespace for known obfuscators?

`obfuscation`

> [!NOTE]
> **Explanation:**  
> It sits under `anti-analysis`.

### Q5: Top-level namespace for rules that are not yet polished?

`nursery`

> [!NOTE]
> **Explanation:**  
> A staging area for new rules.

## Task 6

### Q1: Rule file behind "check HTTP status code"?

`check-http-status-code.yml`

> [!NOTE]
> **Explanation:**  
> Rule files are named after the capability.

### Q2: Capability for `reference-anti-vm-strings.yml`?

`reference anti-VM strings`

> [!NOTE]
> **Explanation:**  
> The name matches the file name.

### Q3: Top-level namespace holding "run expression"?

`load-code`

> [!NOTE]
> **Explanation:**  
> Covers running code at run time.

### Q4: API ending in `Ex` in the Windows Sandbox registry rule?

`RegOpenKeyEx`

> [!NOTE]
> **Explanation:**  
> The rule looks for a registry key being opened.

## Task 7

### Q1: Parameter that writes the result as JSON?

`-j`

> [!NOTE]
> **Explanation:**  
> Needed for the web explorer.

### Q2: Tool for exploring results in a browser?

`CAPA Web Explorer`

> [!NOTE]
> **Explanation:**  
> It loads the JSON output.

### Q3: Feature that filters results in that tool?

`Global Search Box`

> [!NOTE]
> **Explanation:**  
> One box filters across the results.

---

# Reflection

CAPA is **critical for DFIR + Threat Intel**

You now know how to:
- Analyze malware statically  
- Map behavior to MITRE  
- Understand capabilities without reversing  

---

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Used in:
>   - Malware triage  
>   - Incident response  
>   - Threat hunting  
