<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-13-siem-triage-for-soc-01-log-analysis-with-siem.svg" alt="Log Analysis with SIEM banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Log Analysis with SIEM

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (SIEM Log Analysis)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/loganalysiswithsiem"><img src="https://cdn-images.tryhackme.com/room-icons/674d9727a22822c1eb46cb31-1755722165142" width="110" alt="Log Analysis with SIEM room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/loganalysiswithsiem"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room shows how a SIEM turns **many log sources into one investigation**, using Splunk across Windows, Linux and web logs.

It covers:

- Centralisation, correlation and historical search
- Host, network and web log sources
- Time zones and normalisation
- Windows, Linux and web detections
- Three practice investigations

> One alert gives an IP, **correlation** gives the story

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Lab setup | ✔ |
| 2 | Benefits of SIEM | Why it matters | ✔ |
| 3 | Log Sources Overview | Types and pitfalls | ✔ |
| 4 | Windows Logs | Sysmon and event logs | ✔ |
| 5 | Linux Logs | auth.log and syslog | ✔ |
| 6 | Web Application Logs | Web attacks | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Enrichment and correlation
- Normalised fields
- Sysmon, Security and System events
- Thresholds with `bin` and `stats`

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Raw events")
    n1("Normalised fields")
    n2("Search and stats")
    n3("Threshold with bin")
    n4("Verdict")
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
  root((Log Analysis with SIEM))
    Introduction
      Lab setup
    Benefits of SIEM
      Why it matters
    Log Sources Overview
      Types and pitfalls
    Windows Logs
      Sysmon and event logs
    Linux Logs
      auth.log and syslog
    Web Application Logs
      Web attacks
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

Searches use Splunk's **All Time** range.

---

## Task 2: Benefits of SIEM for Analysts

**Room Objective:**  
Understand what a SIEM adds.

---

### Key Learning

- Central, correlated and searchable history
- One search covers many sources
- Past events show whether behaviour is new

---

Without one, an analyst logs into each tool separately. With one, logs are collected centrally, linked together and kept for looking back, for example to check whether a user has used a login location before.

---

The room's comparison of two analysts shows the cost of not having it: the same alerts take far longer when each tool has to be searched separately.

---

### Q1: What is the process of linking data from multiple sources to identify relationships between individual events called?

`Correlation`

> [!NOTE]
> **Explanation:**  
> It connects events that mean little alone.

---

### Q2: What is the process of collecting and storing log data from multiple systems into a single location called?

`Centralisation`

> [!NOTE]
> **Explanation:**  
> One place to search.

---

### Insight

> [!TIP]
> Time saved gathering is time spent judging

---

### Common Struggles

> [!WARNING]
> - Using the SIEM only as an alert list

---

## Task 3: Log Sources Overview

**Room Objective:**  
Know the sources and their pitfalls.

---

### Key Learning

- Host, network and web sources; watch time zones
- Normalisation aligns field names
- Check each source's time zone

---

| Source | Examples |
|-------|----------|
| Host based | Workstations and servers |
| Network based | Firewalls, routers, IDS and IPS |
| Web based | Web server and application logs |

Sources may record UTC, local time or no zone, and the SIEM display may differ again. **Normalisation** gives different formats a common set of fields.

---

A mismatch of a few hours between sources can reverse the apparent order of events, so I check each source's zone before building a timeline.

---

### Q1: What is the process of converting logs from different formats into a single format called?

`Normalisation`

> [!NOTE]
> **Explanation:**  
> It lets one search work across sources.

---

### Q2: Which log source type can be used to detect the execution of a malicious script?

`Host-Based`

> [!NOTE]
> **Explanation:**  
> Execution happens on the endpoint.

---

### Insight

> [!TIP]
> Wrong time zones make wrong stories

---

### Common Struggles

> [!WARNING]
> - Reading delayed display time as delayed ingestion

---

## Task 4: Windows Logs

**Room Objective:**  
Investigate a connection on port 5678 from WIN-105.

---

### Key Learning

- Sysmon for processes and connections, event logs for accounts and services
- Event 4720 shows new accounts
- Event 7045 shows new services

---

| Events | Use |
|-------|-----|
| Sysmon 1, 3 | Process creation, network connection |
| 4720, 4722 | Account created and enabled |
| 7045, 7036 | Service installed and state change |

```spl
index=task4
index=task4 EventCode=3 DestinationPort=5678
index=task4 EventCode=1 Image="*SharePoInt.exe"
```

---

Start from the connection in the alert, find the process behind it, then look for what that process or user created.

---

### Q1: Which IP address was the connection established with?

`10.10.114.80`

> [!NOTE]
> **Explanation:**  
> Destination of the port 5678 connection.

---

### Q2: Which process initiated this suspicious connection?

`SharePoInt.exe`

> [!NOTE]
> **Explanation:**  
> The capital I imitates a legitimate product name.

---

### Q3: What is the MD5 hash of the malicious process?

`770D14FFA142F09730B415506249E7D1`

> [!NOTE]
> **Explanation:**  
> From the Sysmon hash field.

---

### Q4: What is the name of the scheduled task that was created?

`Office365 Install`

> [!NOTE]
> **Explanation:**  
> Another trusted sounding name, used for persistence.

---

### Insight

> [!TIP]
> Port to process to persistence

---

### Common Struggles

> [!WARNING]
> - Stopping once the destination IP is found

---

## Task 5: Linux Logs

**Room Objective:**  
Investigate the creation of a `remote-ssh` account.

---

### Key Learning

- `auth.log` for access, `syslog` for cron and services
- Failed then accepted logins show brute force
- Cron entries show persistence

---

`auth.log` covers logins and privilege use, `syslog` covers services and cron.

```spl
index=task5 "remote-ssh"
index=task5 "su:" OR "sudo"
index=task5 process=sshd ("Accepted password" OR "Failed password")
index=task5 ("CRON" OR "cron")
```

Working backwards from the account creation to who was root, then how that user logged in, gives the whole chain.

---

Work backwards from the suspicious account: who had root just before, how they got in and from where.

---

### Q1: What was the timestamp of the remote-ssh account creation?

`2025-08-12 09:52:57`

> [!NOTE]
> **Explanation:**  
> From the user creation event.

---

### Q2: Which user escalated to root before that?

`jack-brown`

> [!NOTE]
> **Explanation:**  
> The session that switched to root.

---

### Q3: From which IP address did this user log in?

`10.14.94.82`

> [!NOTE]
> **Explanation:**  
> Source of the accepted login.

---

### Q4: How many failed login attempts occurred before the successful login?

`4`

> [!NOTE]
> **Explanation:**  
> Failures from the same source.

---

### Q5: Which port is the persistence mechanism configured to connect to?

`7654`

> [!NOTE]
> **Explanation:**  
> Read from the persistence command.

---

### Insight

> [!TIP]
> Backwards is often the fastest direction

---

### Common Struggles

> [!WARNING]
> - Assuming the account's creator logged in directly as root

---

## Task 6: Web Application Logs

**Room Objective:**  
Investigate a spike in web traffic.

---

### Key Learning

- Group by path, client and user agent
- Thresholds separate bursts from normal use
- User agents often name the tool

---

| Attack | Pattern |
|-------|---------|
| Brute force | Many POSTs to a login page |
| Web shell | Successful requests to an odd script file |
| DDoS | Huge volume and `503` responses |

```spl
index=task6 | top uri_path
index=task6 uri_path="/wp-login.php" | stats count by clientip, useragent, method
```

When hunting web shells, match `method=GET OR method=POST`. A single request cannot be both, so joining them with `AND` returns nothing.

---

### Q1: Which URI path had the highest number of requests?

`/wp-login.php`

> [!NOTE]
> **Explanation:**  
> The WordPress login page.

---

### Q2: Which IP address was the source of the activity?

`10.10.243.134`

> [!NOTE]
> **Explanation:**  
> Top client for that path.

---

### Q3: How can this activity be classified?

`Brute Force`

> [!NOTE]
> **Explanation:**  
> Repeated login attempts from one source.

---

### Q4: Which tool did the threat actor use?

`WPScan`

> [!NOTE]
> **Explanation:**  
> Shown by the user agent.

---

### Insight

> [!TIP]
> `SharePoInt.exe` passes a quick glance, so I read names character by character

---

### Common Struggles

> [!WARNING]
> - Forgetting to widen the time range
> - Mixing display time with log time
> - Searching one source and stopping

---

# Tools / Technologies Introduced

- Splunk
- Sysmon

---

# SIEM Investigation Cheat Sheet

1. Start with the alert's host, user, time and IP
2. Search the relevant index around that time
3. Pivot on process, account or source
4. Work backwards to the entry point
5. Record a timeline

---

# Reflection

The three practices felt different on the surface but followed the same method.

> **Alert → Search → Pivot → Timeline**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - State the time zone in every report
> - Missing log sources should be reported as gaps
