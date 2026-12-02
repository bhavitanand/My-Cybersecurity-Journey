# TryHackMe Room: Introduction to EDR

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Endpoint Security)  
**Difficulty:** Beginner  
**Status:** Completed  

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

> Network controls cannot see everything that happens on a laptop

---

### Common Struggles

- Thinking antivirus and EDR are the same thing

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

**Explanation:**  
The process tree and timeline show what happened around each detection.

---

### Q2: Which process spawned sc.exe?

`cmd.exe`

**Explanation:**  
It is the parent of sc.exe in the process tree.

---

### Insight

> Parent and child relationships tell the story

---

### Common Struggles

- Reading an alert without opening its process tree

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

**Explanation:**  
It only stops what is already on its list.

---

### Q2: Which legitimate process was hijacked by the attacker?

`svchost.exe`

**Explanation:**  
The payload was injected into it to look normal.

---

### Q3: Which security solution might mark this activity as clean?

`Antivirus`

**Explanation:**  
No step needed to match a known signature.

---

### Insight

> A clean antivirus result does not clear a process

---

### Common Struggles

- Treating EDR as "a better antivirus" only
- Ignoring legitimate processes behaving strangely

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

**Explanation:**  
It sits on the host and reports what happens.

---

### Q2: An EDR agent is also known as a?

`sensor`

**Explanation:**  
Both names describe the same component.

---

### Insight

> A machine without an agent is a blind spot

---

### Common Struggles

- Assuming every endpoint is covered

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

**Explanation:**  
Command and control needs the host to talk outwards.

---

### Q2: Where are the configuration settings of a Windows system primarily stored?

`registry`

**Explanation:**  
That is why registry changes are monitored closely.

---

### Insight

> Actions that look harmless alone can be clearly malicious together

---

### Common Struggles

- Ignoring command lines and looking only at process names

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

**Explanation:**  
Activity is compared with indicators already known to be bad.

---

### Common Struggles

- Isolating a business critical server without thinking
- Killing a legitimate process by mistake

---

### Insight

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

**Explanation:**  
Seen as a child of CMD in the process chain.

---

### Q2: Absolute path of the downloaded malware on DESKTOP-HR01?

`C:\Users\Public\install.exe`

**Explanation:**  
Taken from the detection details.

---

### Q3: Absolute path of the suspicious syncsvc.exe on WIN-ENG-LAPTOP03?

`C:\Users\haris.khan\AppData\Local\Temp\syncsvc.exe`

**Explanation:**  
A service style name running from Temp is suspicious.

---

### Q4: Which URL was the exfiltration attempt made to?

`https://files-wetransfer.com/upload/session/ab12cd34ef56/dump_2025.dmp`

**Explanation:**  
A look-alike file sharing domain receiving a dump file.

---

### Q5: What did Threat Intel label UpdateAgent.exe on DESKTOP-DEV01?

`Known internal IT utility tool`

**Explanation:**  
Context shows this one is benign.

---

### Insight

> Not every detection is an attack

---

### Common Struggles

- Judging a file as malicious before checking threat intelligence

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

> EDR gives the story of a host, a SIEM gives the story across hosts

---

### Common Struggles

- Investigating one endpoint in isolation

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

- Process trees are a ready made timeline
- Collected memory and registry data feed forensics
