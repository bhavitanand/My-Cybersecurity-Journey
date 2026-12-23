<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-10-defensive-security-04-log-fundamentals.svg" alt="Logs Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Logs Fundamentals

**Path:** Defensive Security  
**Module Type:** Concept + Practical (SOC / Log Analysis)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/logsfundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/logsfundamentals-1785241447869.png" width="110" alt="Logs Fundamentals room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/logsfundamentals"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **Logs**, the primary source of evidence in cybersecurity investigations.

It covers:
- Types of logs across systems  
- Windows Event Log analysis  
- Web server access log analysis  
- Manual log investigation techniques  

> Logs represent:
> **Activity → Evidence → Investigation**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Role of logs | ✔ |
| 2 | Types of Logs | Log categorization | ✔ |
| 3 | Windows Logs | Event Viewer analysis | ✔ |
| 4 | Web Logs | Access log investigation | ✔ |
| 5 | Conclusion | Summary | ✔ |

---

# Key Concepts Covered

- Log sources and types  
- Event correlation  
- Windows Event IDs  
- Web access log structure  
- Manual log analysis (Linux tools)  
- DFIR investigation workflow  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Sources write logs")
    n1("Collect")
    n2("Filter by time and field")
    n3("Correlate events")
    n4("Timeline")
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
  root((Logs Fundamentals))
    Introduction
      Role of logs
    Types of Logs
      Log categorization
    Windows Logs
      Event Viewer analysis
    Web Logs
      Access log investigation
    Conclusion
      Summary
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction to Logs

**Room Objective:**  
Understand what logs are and why they are critical.

---

### Q1: Where can we find most attack traces?

`Logs`

> [!NOTE]
> **Explanation:**  
> Logs store digital footprints of all activities (normal + malicious).

---

### Key Learning

- Logs = primary investigation data source  
- Used in:
  - Monitoring  
  - Forensics  
  - Debugging  
  - Compliance  

---

### Use Cases of Logs

| Use Case | Purpose |
|----------|--------|
| Security Monitoring | Detect anomalies |
| Incident Response | Investigate attacks |
| Troubleshooting | Diagnose issues |
| Performance Monitoring | System insights |
| Auditing | Compliance tracking |

---

### Insight

> [!TIP]
> No logs = no investigation

---

### Common Struggles

> [!WARNING]
> - Ignoring logs during incidents  
> - Not knowing where to look  

---

## Task 2: Types of Logs

**Room Objective:**  
Understand different categories of logs.

---

### Q1: Logs for network traffic?

`Network Logs`

---

### Q2: Logs for authentication/authorization?

`Security Logs`

---

### Log Categories

| Log Type | Purpose |
|----------|--------|
| System Logs | OS events (startup, drivers) |
| Security Logs | Auth, user actions |
| Application Logs | App-specific events |
| Audit Logs | Compliance & tracking |
| Network Logs | Traffic data |
| Access Logs | Resource access (web/API) |

---

### Key Learning

- Logs are **segregated for efficiency**
- Focus only on **relevant log type**

---

### Insight

> [!TIP]
> Good analysts don’t read all logs — they read the right logs

---

### Common Struggles

> [!WARNING]
> - Looking at wrong log source  
> - Getting overwhelmed by volume  

---

## Task 3: Windows Event Logs Analysis

**Room Objective:**  
Analyze Windows logs using Event Viewer.

---

### Windows Log Types

| Log | Purpose |
|-----|--------|
| Application | App events |
| System | OS activity |
| Security | Authentication & user actions |

---

### Important Event IDs

| Event ID | Meaning |
|---------|--------|
| 4624 | Successful login |
| 4625 | Failed login |
| 4634 | Logoff |
| 4720 | User created |
| 4724 | Password reset |
| 4722 | Account enabled |
| 4725 | Account disabled |
| 4726 | Account deleted |

---

### Investigation Scenario

- Data exfiltration incident  
- Goal: Track attacker activity  

---

### Q1: Last created account?

`hacked`

---

### Q2: Who created it?

`Administrator`

---

### Q3: When enabled?

`6/7/2024`

---

### Q4: Password reset?

`Yes`

---

### Explanation

- Event ID 4720 → Account creation  
- Event ID 4722 → Account enabled  
- Event ID 4724 → Password reset  

These events indicate:
- Account created → enabled → modified → suspicious activity chain  

---

### Key Learning

- Event IDs = investigation shortcuts  
- Timeline reconstruction is critical  

---

### Insight

> [!TIP]
> Logs tell a story — your job is to connect events

---

### Common Struggles

> [!WARNING]
> - Not using filters (Event Viewer)  
> - Ignoring timeline correlation  

---

### DFIR Perspective

- Detect:
  - Unauthorized account creation  
  - Privilege escalation  
- Correlate:
  - User → Action → Time  

---

## Task 4: Web Server Access Logs Analysis

**Room Objective:**  
Analyze Apache access logs using CLI tools.

---

### Log Format Fields

| Field | Meaning |
|------|--------|
| IP Address | Request source |
| Timestamp | Time of request |
| Method | GET / POST |
| URL | Resource accessed |
| Status Code | Server response |
| User-Agent | Client details |

---

### Example Log Entry

```

192.168.1.1 - - [06/Jun/2024:13:56:44] "GET /about HTTP/1.1" 200 "-"

```

---

### Key Commands

View logs:
```

cat access.log

```

Search logs:
```

grep "IP" access.log

```

Paginated view:
```

less access.log

```

Combine logs:
```

cat file1.log file2.log > combined.log

```

---

### Q1: Last GET request to /contact?

`10.0.0.1`

---

### Q2: Last POST by 172.16.0.1?

`06/Jun/2024:13:55:44`

---

### Q3: URL accessed?

`/contact`

---

### Explanation

- Used `grep` to filter IP  
- Checked timestamps for latest request  
- Identified HTTP method and endpoint  

---

### Key Learning

- Logs = structured data → easy filtering  
- CLI tools are powerful for investigation  

---

### Insight

> [!TIP]
> grep is your best friend in log analysis

---

### Common Struggles

> [!WARNING]
> - Not filtering logs properly  
> - Missing patterns in large datasets  

---

### SOC Perspective

Look for:
- Repeated failed requests  
- Suspicious endpoints  
- Unusual IP behavior  
- Abnormal request frequency  

---

## Task 5: Conclusion

**Room Objective:**  
Summarize log analysis importance.

---

### Key Learning

- Logs are critical for:
  - Detection  
  - Investigation  
  - Attribution  

- Manual + automated analysis both required  

---

### Insight

> [!TIP]
> Logs = ground truth of any incident

---

# Tools Used

- Windows Event Viewer  
- Linux CLI:
  - cat  
  - grep  
  - less  

---

# Commands Cheat Sheet

View logs:
```

cat file.log

```

Search:
```

grep "keyword" file.log

```

Paginate:
```

less file.log

```

---

# DFIR Workflow Summary

1. Identify relevant logs  
2. Filter data  
3. Correlate events  
4. Build timeline  
5. Identify anomalies  
6. Conclude attack behavior  

---

# Reflection

This room is **foundational for SOC and DFIR roles**.

Key takeaways:

- Logs are the backbone of investigations  
- Event IDs simplify Windows analysis  
- Web logs reveal attacker behavior  
- Filtering is more important than reading everything  
