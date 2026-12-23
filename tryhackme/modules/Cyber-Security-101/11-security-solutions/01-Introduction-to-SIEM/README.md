<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-11-security-solutions-01-introduction-to-siem.svg" alt="Introduction to SIEM banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Introduction to SIEM

**Path:** Security Solutions  
**Module Type:** Concept + Practical (SOC / SIEM)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introtosiem"><img src="https://cdn-images.tryhackme.com/room-icons/introtosiem-1785241446199.png" width="110" alt="Introduction to SIEM room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/introtosiem"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **SIEM (Security Information and Event Management)** — the core tool used in SOC environments.

It covers:
- Log sources (host + network)  
- Log ingestion & normalization  
- Correlation of events  
- Detection rules & alerting  
- SIEM-based investigation  

> SIEM = **Logs → Correlation → Detection → Alerts**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | SIEM basics | ✔ |
| 2 | Logs Everywhere | Log challenges | ✔ |
| 3 | Why SIEM | SIEM features | ✔ |
| 4 | Log Sources | Ingestion methods | ✔ |
| 5 | Alerting | Detection rules | ✔ |
| 6 | Lab | Alert investigation | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Host vs Network logs  
- Log centralization  
- Parsing & normalization  
- Event correlation  
- Detection rules  
- Alert triage  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Endpoints and network")
    n1("Ingest")
    n2("Parse and normalise")
    n3("Correlation rules")
    n4("Alert")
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
  root((Introduction to SIEM))
    Introduction
      SIEM basics
    Logs Everywhere
      Log challenges
    Why SIEM
      SIEM features
    Log Sources
      Ingestion methods
    Alerting
      Detection rules
    Lab
      Alert investigation
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand what SIEM is and why it is used.

---

### Q1: What does SIEM stand for?

`Security Information and Event Management system`

> [!NOTE]
> **Explanation:**  
> A centralized solution for collecting, analyzing, and detecting threats from logs.

---

### Key Learning

- SIEM is the **core tool in SOC**
- Used for:
  - Monitoring  
  - Detection  
  - Investigation  

---

### Insight

> [!TIP]
> No SIEM = no scalable security monitoring

---

### Common Struggles

> [!WARNING]
> - Thinking SIEM = just logs  
> - Ignoring detection capability  

---

## Task 2: Logs Everywhere, Answers Nowhere

**Room Objective:**  
Understand problems with raw logs.

---

### Q1: Registry activity type?

`host-centric`

> [!NOTE]
> **Explanation:**  
> Occurs within the system.

---

### Q2: VPN activity type?

`network-centric`

> [!NOTE]
> **Explanation:**  
> Occurs across network communication.

---

### Log Types

| Type | Example |
|------|--------|
| Host-Centric | File access, process execution |
| Network-Centric | VPN, HTTP traffic |

---

### Problems Without SIEM

- Too many logs  
- No centralization  
- No correlation  
- Format differences  
- Manual analysis impossible  

---

### Insight

> [!TIP]
> Logs alone ≠ visibility

---

### Common Struggles

> [!WARNING]
> - Looking at logs in isolation  
> - Missing attack patterns  

---

## Task 3: Why SIEM?

**Room Objective:**  
Understand SIEM capabilities.

---

### Key Features

| Feature | Description |
|--------|------------|
| Centralization | Collect logs in one place |
| Normalization | Convert logs into standard format |
| Correlation | Link events across systems |
| Alerting | Detect suspicious behavior |
| Dashboards | Visual analysis |

---

### Key Learning

- Parsing = breaking logs into fields  
- Normalization = standard format  
- Correlation = linking events  

---

### Example Insight

Multiple small events → major attack:

- VPN login  
- File access  
- PowerShell execution  
- Outbound traffic  

→ **Data exfiltration**

---

### Insight

> [!TIP]
> SIEM connects the dots humans miss

---

### Common Struggles

> [!WARNING]
> - Not understanding correlation  
> - Treating events independently  

---

## Task 4: Log Sources & Ingestion

**Room Objective:**  
Understand where logs come from.

---

### Q1: Linux HTTP log location?

`/var/log/httpd`

> [!NOTE]
> **Explanation:**  
> Stores web server logs.

---

### Common Log Sources

| Source | Example |
|-------|--------|
| Windows | Event Viewer |
| Linux | /var/log |
| Web Server | Apache logs |
| Network Devices | Firewall, IDS |

---

### Log Ingestion Methods

| Method | Description |
|--------|------------|
| Agent | Installed on endpoints |
| Syslog | Standard protocol |
| Manual Upload | Offline logs |
| Port Forwarding | Direct transmission |

---

### Insight

> [!TIP]
> If logs aren’t ingested → they don’t exist for SOC

---

### Common Struggles

> [!WARNING]
> - Ignoring ingestion pipeline  
> - Not understanding log sources  

---

## Task 5: Alerting Process & Analysis

**Room Objective:**  
Understand detection logic.

---

### Q1: Event ID for log deletion?

`104`

> [!NOTE]
> **Explanation:**  
> Indicates logs were cleared.

---

### Q2: Which alert needs tuning?

`False Positive`

> [!NOTE]
> **Explanation:**  
> Incorrect detection.

---

### Detection Rules

Examples:

- 5 failed logins → alert  
- Large outbound traffic → alert  
- USB inserted → alert  

---

### Rule Example

```

IF EventID = 4688 AND Process = whoami
→ ALERT

```

---

### Key Learning

- Rules = logic-based triggers  
- Based on:
  - Fields  
  - Values  

---

### Alert Investigation Flow

1. Alert triggered  
2. Check rule  
3. Analyze events  
4. Decide:
   - False Positive → tune  
   - True Positive → escalate  

---

### Insight

> [!TIP]
> Detection rules define SOC maturity

---

### Common Struggles

> [!WARNING]
> - Blindly trusting alerts  
> - Not checking rule logic  

---

## Task 6: Lab — SIEM Investigation

**Room Objective:**  
Investigate a real alert.

---

### Answers

---

### Q1: Malicious process?

`cudominer.exe`

> [!NOTE]
> **Explanation:**  
> Crypto miner detected.

---

### Q2: User?

`chris`

> [!NOTE]
> **Explanation:**  
> Executed the process.

---

### Q3: Hostname?

`HR_02`

> [!NOTE]
> **Explanation:**  
> Compromised system.

---

### Q4: Rule match term?

`miner`

> [!NOTE]
> **Explanation:**  
> Keyword triggered detection.

---

### Q5: Alert type?

`True Positive`

> [!NOTE]
> **Explanation:**  
> Actual malicious activity.

---

### Q6: Flag?

`THM{000_SIEM_INTRO}`

> [!NOTE]
> **Explanation:**  
> Final validation.

---

### Insight

> [!TIP]
> SIEM = investigation platform, not just alert generator

---

### Common Struggles

> [!WARNING]
> - Not correlating fields  
> - Missing key indicators  

---

## Task 7: Conclusion

- SIEM enables:
  - Centralized monitoring  
  - Detection  
  - Investigation  

---

# Tools / Technologies Introduced

- SIEM (Splunk-like systems)  
- Syslog  
- Windows Event Logs  
- Linux logs  

---

# SIEM Workflow Cheat Sheet

1. Logs generated  
2. Logs ingested  
3. Logs normalized  
4. Correlation  
5. Detection rule triggers  
6. Alert generated  
7. Analyst investigates  

---

# Reflection

This is **one of the most important modules for your career path**.

You now understand:

- How logs work  
- How detection works  
- How SOC actually operates  
