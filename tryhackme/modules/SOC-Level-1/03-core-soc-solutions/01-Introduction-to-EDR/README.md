<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-03-core-soc-solutions-01-introduction-to-edr.svg" alt="Introduction to EDR banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Introduction to EDR

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Endpoint Security)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introductiontoedrs"><img src="https://cdn-images.tryhackme.com/room-icons/f90bca871d79eae64a3ebebc4e68ab62989c77d93523f3871dc893a1d5706792.6645aa8c024f7893371eb7ac-1753204708163" width="110" alt="Introduction to EDR room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/introductiontoedrs"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **Endpoint Detection and Response (EDR)**: what it sees on a host, how it differs from antivirus and how an analyst responds with it.

It covers:

- Pillars of EDR
- EDR vs Antivirus
- Agents and console
- Telemetry
- Detection and response capabilities

> EDR = **Visibility → Detection → Response** on the endpoint

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | What is an EDR? | Core features | ✔ |
| 3 | Beyond the Antivirus | EDR vs AV | ✔ |
| 4 | How an EDR works? | Architecture | ✔ |
| 5 | EDR Telemetry | Data collected | ✔ |
| 6 | Detection and Response | Capabilities | ✔ |
| 7 | Investigate an Alert | Triage practice | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Process trees and endpoint visibility
- Signature, behavioural and anomaly detection
- Agents (sensors) and the central console
- Endpoint telemetry
- Isolation, process termination, quarantine

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Endpoint sensor")
    n1("Telemetry")
    n2("Central console")
    n3("Detection")
    n4("Isolate, kill or quarantine")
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
  root((Introduction to EDR))
    Introduction
      Room goals
    What is an EDR?
      Core features
    Beyond the Antivirus
      EDR vs AV
    How an EDR works?
      Architecture
    EDR Telemetry
      Data collected
    Detection and Response
      Capabilities
    Investigate an Alert
      Triage practice
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand why EDR matters to a SOC analyst.

---

### Key Learning

- Endpoints are where attacks actually execute
- Processes, files and logins happen there
- EDR watches them continuously

---

### Insight

> [!TIP]
> Network controls cannot see everything that happens on a laptop

---

### Common Struggles

> [!WARNING]
> - Thinking antivirus and EDR are the same thing

---

## Task 2: What is an EDR?

**Room Objective:**  
Learn the three pillars of EDR.

---

### Key Learning

- Three pillars: **visibility, detection, response**
- Process trees give context to a detection

---

### Why It Exists

Remote work took devices outside the office network's protection. EDR protects the endpoint **wherever it is**.

Examples: CrowdStrike Falcon, SentinelOne, Symantec EDR, Microsoft Defender for Endpoint.

---

### The Three Pillars

| Pillar | What it gives |
|-------|--------------|
| Visibility | Process, registry, file and user activity, shown as a process tree and timeline |
| Detection | Signature and behaviour based, anomalies, fileless malware, custom IOCs, MITRE mapping |
| Response | Isolate a host, kill a process, quarantine files, remote connection |

Limitation: EDR is **host only** and does not detect network level threats.

---

### Q1: Which feature of EDR provides a complete context for all the detections?

`Visibility`

> [!NOTE]
> **Explanation:**  
> The process tree and timeline show what happened around each detection.

---

### Q2: Which process spawned sc.exe?

`cmd.exe`

> [!NOTE]
> **Explanation:**  
> It is the parent of sc.exe in the process tree.

---

### Insight

> [!TIP]
> Parent and child relationships tell the story

---

### Common Struggles

> [!WARNING]
> - Reading an alert without opening its process tree

---

## Task 3: Beyond the Antivirus

**Room Objective:**  
Understand why antivirus alone is not enough.

---

### Key Learning

- Antivirus matches known files, EDR watches **behaviour**
- Hijacked legitimate processes can look clean to antivirus

---

### Airport Analogy

| Control | Role |
|--------|-----|
| Antivirus | Immigration check: matches people against a list of known criminals |
| EDR | Security staff and cameras: watch behaviour inside the airport |

---

### Same Attack, Two Responses

| Attack step | Antivirus | EDR |
|------------|----------|-----|
| Malicious document downloaded | Nothing without a known signature | Logs and monitors it |
| Document opened | winword.exe is legitimate | Records execution |
| Macro runs PowerShell | Nothing without a signature | Flags the unusual parent and child |
| Obfuscated PowerShell | Usually missed | Flagged |
| Injection into svchost.exe | Not monitored | Detects process injection |
| Remote access | No network visibility | Flags the outbound connection |

---

### Q1: In the given analogy, what represents an AV?

`immigration check`

> [!NOTE]
> **Explanation:**  
> It only stops what is already on its list.

---

### Q2: Which legitimate process was hijacked by the attacker?

`svchost.exe`

> [!NOTE]
> **Explanation:**  
> The payload was injected into it to look normal.

---

### Q3: Which security solution might mark this activity as clean?

`Antivirus`

> [!NOTE]
> **Explanation:**  
> No step needed to match a known signature.

---

### Insight

> [!TIP]
> A clean antivirus result does not clear a process

---

### Common Struggles

> [!WARNING]
> - Treating EDR as "a better antivirus" only
> - Ignoring legitimate processes behaving strangely

---

## Task 4: How an EDR Works

**Room Objective:**  
Understand the architecture.

---

### Key Learning

- **Agents** (sensors) collect, a console correlates and alerts
- Detection can happen on the agent and centrally
- Analysts respond from the console

---

| Component | Role |
|----------|-----|
| Agent / sensor | Installed on the endpoint, monitors and sends activity in real time, does basic detection |
| Console | Correlates data, applies threat intelligence and machine learning, raises alerts |

Alerts carry a severity (Critical to Informational). The analyst takes the highest first, decides True or False Positive and acts. EDR and other tools usually feed a SIEM.

---

### Q1: Which component collects telemetry from the endpoints?

`Agent`

> [!NOTE]
> **Explanation:**  
> It sits on the host and reports what happens.

---

### Q2: An EDR agent is also known as a?

`sensor`

> [!NOTE]
> **Explanation:**  
> Both names describe the same component.

---

### Insight

> [!TIP]
> A machine without an agent is a blind spot

---

### Common Struggles

> [!WARNING]
> - Assuming every endpoint is covered

---

## Task 5: EDR Telemetry

**Room Objective:**  
Know what data EDR collects.

---

### Key Learning

- Processes, network connections, command lines, files, registry
- Command lines and parent processes give context
- Registry changes can reveal persistence

---

| Telemetry | Helps find |
|----------|-----------|
| Process execution and termination | Suspicious parent and child chains |
| Network connections | C2, unusual ports, exfiltration, lateral movement |
| Command line activity | Malicious or obfuscated commands |
| File and folder changes | Staging, ransomware, dropped files |
| Registry changes | Configuration tampering and persistence |

Telemetry is used to detect, find root cause and rebuild a timeline.

---

### Q1: Which telemetry data helps in detecting C2 communications?

`Network Connections`

> [!NOTE]
> **Explanation:**  
> Command and control needs the host to talk outwards.

---

### Q2: Where are the configuration settings of a Windows system primarily stored?

`registry`

> [!NOTE]
> **Explanation:**  
> That is why registry changes are monitored closely.

---

### Insight

> [!TIP]
> Actions that look harmless alone can be clearly malicious together

---

### Common Struggles

> [!WARNING]
> - Ignoring command lines and looking only at process names

---

## Task 6: Detection and Response Capabilities

**Room Objective:**  
Learn how EDR detects and what it can do about it.

---

### Key Learning

- Behavioural detection, IOC matching, ML and ATT&CK mapping
- Responses include isolating a host, killing a process and quarantine

---

### Detection Techniques

| Technique | Example |
|----------|--------|
| Behavioural | winword.exe spawning PowerShell |
| Anomaly | Unusual change to an auto-start registry key |
| IOC matching | File hash found in a threat intelligence feed |
| MITRE ATT&CK mapping | Scheduled task mapped to Persistence |
| Machine learning | Fileless and multi-stage attack chains |

---

### Response Actions

| Action | When to use |
|-------|------------|
| Isolate host | Stop spread and lateral movement |
| Terminate process | Host is too important to isolate |
| Quarantine | Hold a file so it cannot run |
| Remote access | Deeper checks or custom actions |
| Artefact collection | Memory dump, event logs, registry hives |

---

### Q1: Which feature helps identify threats based on known malicious behaviours?

`IOC Matching`

> [!NOTE]
> **Explanation:**  
> Activity is compared with indicators already known to be bad.

---

### Common Struggles

> [!WARNING]
> - Isolating a business critical server without thinking
> - Killing a legitimate process by mistake

---

### Insight

> [!TIP]
> Isolation stops spread while the evidence stays on the machine

---

## Task 7: Investigate an Alert on EDR

**Room Objective:**  
Triage detections on a simulated EDR dashboard.

---

### Key Learning

- Read the process tree before judging a file
- Threat intelligence can also show an alert is benign

---

### Q1: Which tool did CMD.exe launch to download the payload on DESKTOP-HR01?

`CURL.exe`

> [!NOTE]
> **Explanation:**  
> Seen as a child of CMD in the process chain.

---

### Q2: Absolute path of the downloaded malware on DESKTOP-HR01?

`C:\Users\Public\install.exe`

> [!NOTE]
> **Explanation:**  
> Taken from the detection details.

---

### Q3: Absolute path of the suspicious syncsvc.exe on WIN-ENG-LAPTOP03?

`C:\Users\haris.khan\AppData\Local\Temp\syncsvc.exe`

> [!NOTE]
> **Explanation:**  
> A service style name running from Temp is suspicious.

---

### Q4: Which URL was the exfiltration attempt made to?

`https://files-wetransfer.com/upload/session/ab12cd34ef56/dump_2025.dmp`

> [!NOTE]
> **Explanation:**  
> A look-alike file sharing domain receiving a dump file.

---

### Q5: What did Threat Intel label UpdateAgent.exe on DESKTOP-DEV01?

`Known internal IT utility tool`

> [!NOTE]
> **Explanation:**  
> Context shows this one is benign.

---

### Insight

> [!TIP]
> Not every detection is an attack

---

### Common Struggles

> [!WARNING]
> - Judging a file as malicious before checking threat intelligence

---

## Task 8: Conclusion

### Key Learning

- Collect, detect, respond
- Telemetry feeds detection
- Response actions contain the threat

---

- EDR gives deep visibility, detection and response on endpoints
- It is one part of a wider security stack

---

### Insight

> [!TIP]
> EDR gives the story of a host, a SIEM gives the story across hosts

---

### Common Struggles

> [!WARNING]
> - Investigating one endpoint in isolation

---

# Tools / Technologies Introduced

- CrowdStrike Falcon
- SentinelOne
- Microsoft Defender for Endpoint
- SIEM integration

---

# EDR Investigation Cheat Sheet

1. Check severity
2. Read the process tree
3. Review network, file and registry activity
4. Check threat intelligence
5. Verdict, then isolate, kill or quarantine
6. Collect artefacts

---

# Reflection

EDR is where endpoint investigations begin.

> **Telemetry → Context → Response**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Process trees are a ready made timeline
> - Collected memory and registry data feed forensics
