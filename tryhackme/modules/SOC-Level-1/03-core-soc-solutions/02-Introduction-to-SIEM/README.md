<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-03-core-soc-solutions-02-introduction-to-siem.svg" alt="Introduction to SIEM banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Introduction to SIEM

**Path:** SOC Level 1  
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

This room introduces **Security Information and Event Management (SIEM)**, the central tool of a SOC.

It covers:

- Host and network log sources
- Problems with isolated logs
- SIEM features
- Log ingestion
- Detection rules and alert analysis

> SIEM = **Collect → Normalise → Correlate → Alert**

My earlier notes on this topic are under [Cyber Security 101](../../../Cyber-Security-101/11-security-solutions/01-Introduction-to-SIEM).

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | SIEM basics | ✔ |
| 2 | Logs Everywhere | Log challenges | ✔ |
| 3 | Why SIEM? | Features | ✔ |
| 4 | Log Sources and Ingestion | Getting logs in | ✔ |
| 5 | Alerting and Analysis | Detection rules | ✔ |
| 6 | Lab Work | Alert investigation | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Host-centric vs network-centric logs
- Parsing and normalisation
- Correlation
- Ingestion methods
- Detection rules and tuning

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Log sources")
    n1("Ingestion")
    n2("Normalisation")
    n3("Correlation rule")
    n4("Alert")
    n5("Tuning")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
    n5 --> n3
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
  root((Introduction to SIEM))
    Introduction
      SIEM basics
    Logs Everywhere
      Log challenges
    Why SIEM?
      Features
    Log Sources and Ingestion
      Getting logs in
    Alerting and Analysis
      Detection rules
    Lab Work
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
Understand why a central log solution is needed.

---

### Key Learning

- **SIEM** = Security Information and Event Management
- One place to collect, search, correlate and alert

---

Each device and application logs in its own place and format. Without a central system an analyst has to log into many machines and line the events up by hand. My earlier notes are under [Introduction to SIEM](../../../Cyber-Security-101/11-security-solutions/01-Introduction-to-SIEM).

---

### Q1: What does SIEM stand for?

`Security Information and Event Management system`

> [!NOTE]
> **Explanation:**  
> It collects, standardises and analyses security events in one place.

---

### Insight

> [!TIP]
> No SIEM means no practical way to monitor at scale

---

### Common Struggles

> [!WARNING]
> - Thinking a SIEM is only log storage

---

## Task 2: Logs Everywhere, Answers Nowhere

**Room Objective:**  
Understand the two log source types and why raw logs are hard to use.

---

### Key Learning

- **Host-centric** logs describe activity inside a machine
- **Network-centric** logs describe communication between machines

---

| Type | Generated by | Examples |
|-----|-------------|---------|
| Host-centric | Windows, Linux, servers | File access, authentication, process execution, registry changes, PowerShell |
| Network-centric | Firewalls, IDS/IPS, routers | SSH, FTP transfers, web traffic, VPN, file sharing |

---

### Challenges Without a SIEM

| Challenge | Effect |
|----------|-------|
| Numerous sources | Hundreds of events a second |
| No centralisation | Logging into each machine separately |
| Limited context | One log rarely tells the story |
| Limited analysis | Humans miss things |
| Format differences | Every source looks different |

---

### Q1: Is registry-related activity host-centric or network-centric?

`host-centric`

> [!NOTE]
> **Explanation:**  
> It happens inside one system.

---

### Q2: Is VPN-related activity host-centric or network-centric?

`network-centric`

> [!NOTE]
> **Explanation:**  
> It is communication between systems.

---

### Insight

> [!TIP]
> Logs alone are not visibility

---

### Common Struggles

> [!WARNING]
> - Looking at one source and missing the pattern

---

## Task 3: Why SIEM?

**Room Objective:**  
Learn what a SIEM adds.

---

### Key Learning

- Centralisation, normalisation, correlation, alerting, dashboards
- Correlation links events from different sources
- Dashboards summarise for quick review

---

| Feature | Description |
|--------|------------|
| Centralised collection | Agents or APIs bring logs together |
| Normalisation | Parsing into fields, then one consistent format |
| Correlation | Links events across sources |
| Real-time alerting | Detection rules trigger alerts |
| Dashboards and reporting | Summaries such as failed logins and rules triggered |

---

### Correlation Example (5 minute window)

- VPN login from an IP never used before
- Documents accessed on a shared drive
- PowerShell script executed
- Outbound network connection

Each is ordinary. Together they suggest **data exfiltration with stolen VPN credentials**.

---

### Insight

> [!TIP]
> Correlation is what turns logs into detection

---

### Common Struggles

> [!WARNING]
> - Confusing normalisation with correlation

---

## Task 4: Log Sources and Ingestion

**Room Objective:**  
Know where logs live and how they reach the SIEM.

---

### Key Learning

- Agents, syslog, manual upload and listening on a port
- Agents suit endpoints, syslog suits network devices
- Parsing happens as data arrives

---

### Common Locations

| Source | Location |
|-------|---------|
| Windows | Event Viewer, each event has an ID |
| Linux web | `/var/log/httpd` or `/var/log/apache` |
| Linux cron | `/var/log/cron` |
| Linux authentication | `/var/log/auth.log`, `/var/log/secure` |
| Linux kernel | `/var/log/kern` |

---

### Ingestion Methods

| Method | Description |
|-------|------------|
| Agent / forwarder | Installed on the endpoint |
| Syslog | Standard protocol for real-time sending |
| Manual upload | Offline analysis |
| Port forwarding | SIEM listens on a port |

---

### Q1: Where are HTTP logs stored in a Linux environment?

`/var/log/httpd`

> [!NOTE]
> **Explanation:**  
> Holds request, response and error logs.

---

### Common Struggles

> [!WARNING]
> - Assuming every source is already ingested
> - Not knowing which file holds which event

---

### Insight

> [!TIP]
> If a log is not ingested, the SOC cannot see it

---

## Task 5: Alerting Process and Analysis

**Room Objective:**  
Understand how detection rules work and what to do with an alert.

---

### Key Learning

- Rules are conditions over fields
- True positives are escalated, false positives are tuned out

---

### Example Rules

- Five failed logins in 10 seconds
- Successful login after many failures
- USB device plugged in where it is restricted
- Outbound traffic above 25 MB

---

### Writing a Rule

```text
Log source = WinEventLog AND EventID = 104
  -> "Event Log Cleared"

Log source = WinEventLog AND EventCode = 4688 AND NewProcessName contains "whoami"
  -> "WHOAMI command execution detected"
```

Rules depend on field values, which is why normalisation matters.

---

### After the Alert

| Verdict | Next step |
|--------|----------|
| False Positive | Tune the rule |
| True Positive | Investigate, contact the owner, isolate the host, block the IP |

---

### Q1: Which Event ID is generated when event logs are removed?

`104`

> [!NOTE]
> **Explanation:**  
> Clearing logs is a common way to hide tracks.

---

### Q2: What type of alert may require tuning?

`False Positive`

> [!NOTE]
> **Explanation:**  
> Tuning stops the same harmless activity from alerting again.

---

### Insight

> [!TIP]
> A rule is only as good as the fields it can rely on

---

### Common Struggles

> [!WARNING]
> - Writing rules on fields the logs do not contain

---

## Task 6: Lab Work

**Room Objective:**  
Investigate a triggered alert on a sample dashboard.

---

### Key Learning

- Open the alert, check the rule, find the events, decide
- The matched term explains why it fired
- Check the user and host before the verdict

---

### Q1: Which process caused the alert?

`cudominer.exe`

> [!NOTE]
> **Explanation:**  
> A cryptocurrency miner.

---

### Q2: Which user was responsible for the process execution?

`chris`

> [!NOTE]
> **Explanation:**  
> From the UserName field of the matching event.

---

### Q3: What is the hostname of the suspect user?

`HR_02`

> [!NOTE]
> **Explanation:**  
> From the HostName field.

---

### Q4: Which term matched the rule that caused the alert?

`miner`

> [!NOTE]
> **Explanation:**  
> The rule looks for this string in process names.

---

### Q5: False Positive or True Positive?

`True Positive`

> [!NOTE]
> **Explanation:**  
> Mining on a work machine is not legitimate.

---

### Q6: What is the flag?

`THM{000_SIEM_INTRO}`

> [!NOTE]
> **Explanation:**  
> Shown after choosing the right action.

---

### Insight

> [!TIP]
> The matched term explains why the alert exists

---

### Common Struggles

> [!WARNING]
> - Giving a verdict before reading the rule

---

## Task 7: Conclusion

### Key Learning

- Collect, normalise, correlate, alert, investigate
- Rules turn conditions into alerts
- Tuning keeps noise manageable

---

- SIEM brings collection, correlation and alerting together

---

### Insight

> [!TIP]
> The SIEM is where I investigate, not only where alerts appear

---

### Common Struggles

> [!WARNING]
> - Ignoring time zones when comparing sources

---

# Tools / Technologies Introduced

- Splunk
- Elastic Stack
- Syslog
- Windows Event Viewer

---

# SIEM Workflow Cheat Sheet

1. Logs generated
2. Ingested
3. Parsed and normalised
4. Correlated by rules
5. Alert raised
6. Analyst decides and acts

---

# Reflection

Most of what I will do as an analyst passes through a SIEM.

> **Logs → Context → Decision**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Missing log sources are blind spots
> - Cleared logs are an event worth investigating
