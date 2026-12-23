<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-13-siem-triage-for-soc-03-alert-triage-with-elastic.svg" alt="Alert Triage With Elastic banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Alert Triage With Elastic

**Path:** SOC Level 1  
**Module Type:** Practical (Alert Triage in Kibana)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/alerttriagewithelastic"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1760377023732" width="110" alt="Alert Triage With Elastic room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/alerttriagewithelastic"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

A guided investigation in **Kibana** for the client SomeCorp: from web exploitation to account abuse and data staging.

It covers:

- Data views and KQL
- ProxyLogon and web shell requests
- Logon and account events
- Command and PowerShell logs
- Activity that raised no alert

> No alert does not mean **no activity**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Lab setup | ✔ |
| 2 | Scenario Briefing | Data view | ✔ |
| 3 | Investigating Web Attacks | IIS logs | ✔ |
| 4 | Uncovering Account Activity | 4624, 4720 | ✔ |
| 5 | Exposing Command Execution | Sysmon and PowerShell | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Building tables from fields
- Correlating Sysmon with Security events
- Timeline reconstruction

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Alert")
    n1("Elastic search")
    n2("Table of fields")
    n3("Correlate Sysmon and Security")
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
  root((Alert Triage With Elastic))
    Introduction
      Lab setup
    Scenario Briefing
      Data view
    Investigating Web Attacks
      IIS logs
    Uncovering Account Activity
      4624, 4720
    Exposing Command Execution
      Sysmon and PowerShell
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Scenario Briefing

**Room Objective:**  
Set the data view and time range.

---

### Key Learning

- Choose the data view and time range first
- Learn the fields from the side panel
- Narrow to one index when needed

---

Data view: **Alert Triage With Elastic**. Time range: entire data range. It holds two indices; `_index:weblogs` limits to IIS logs.

---

Starting wide shows how much data there is and which fields exist before any filtering narrows the view.

---

### Q1: How many logs are available for analysis within the entire time range?

`1467`

> [!NOTE]
> **Explanation:**  
> Total hits with no filter.

---

### Q2: What is the field value for client.ip in the weblogs index?

`203.0.113.55`

> [!NOTE]
> **Explanation:**  
> The address behind the web alerts.

---

### Insight

> [!TIP]
> An empty result is often a time range problem

---

### Common Struggles

> [!WARNING]
> - Filtering before looking at the fields

---

## Task 3: Investigating Web Attacks

**Room Objective:**  
Confirm exploitation and a web shell.

---

### Key Learning

- POSTs show exploitation, `cmd=` shows the shell in use
- Add columns to read requests
- Sort oldest first for the story

---

```text
_index:weblogs and client.ip:203.0.113.55 and http.request.method:POST
_index:weblogs and client.ip:203.0.113.55 and http.request.method:GET and errorEE.aspx
```

Automated POSTs to `proxyLogon.ecp` point to ProxyLogon. Minutes later, requests to `errorEE.aspx` carry `cmd=`, so commands are running through a web shell.

---

Two alerts from one client minutes apart should be read together: the first explains how the second became possible.

---

### Q1: How many POST requests did 203.0.113.55 make to proxyLogon.ecp?

`3`

> [!NOTE]
> **Explanation:**  
> Count after filtering on method and page.

---

### Q2: Which user.agent made the POST requests?

`python-requests/2.25.1`

> [!NOTE]
> **Explanation:**  
> A script, not a browser.

---

### Q3: How many logs contain the cmd= query parameter in url.path?

`20`

> [!NOTE]
> **Explanation:**  
> Each is a command sent to the shell.

---

### Q4: Which command was run through errorEE.aspx at Jul 20, 2025 04:45:50?

`hostname`

> [!NOTE]
> **Explanation:**  
> Read from the URL at that timestamp.

---

### Insight

> [!TIP]
> Link alerts by source and time

---

### Common Struggles

> [!WARNING]
> - Triaging each alert in isolation

---

## Task 4: Uncovering Account Activity

**Room Objective:**  
Check an out of hours Administrator logon and what followed.

---

### Key Learning

- Pivot from web evidence to host events
- Match the logon time to the alert
- Look at processes after the logon

---

```text
@timestamp >= "2025-07-20T05:11:22" and winlog.event_id:4624 and host.name:winserv2019.some.corp and winlog.event_data.TargetUserName:Administrator
@timestamp >= "2025-07-20T05:11:22" and winlog.event_id:1 and user.name:Administrator
@timestamp >= "2025-07-20T05:13:10.000" and winlog.channel:Security and winlog.task:User Account Management
```

The logon came from the same address as the web attack.

---

The same external address in a Windows logon event turns a web incident into host compromise.

---

### Q1: What is the winlog.record_id of the Administrator 4624 logon event?

`17166`

> [!NOTE]
> **Explanation:**  
> Taken from the expanded event.

---

### Q2: What is the process.pid of the Sysmon 1 event at 05:11:27.996?

`964`

> [!NOTE]
> **Explanation:**  
> From the event at that time.

---

### Q3: What is the winlog.event_id for the new user account being created?

`4720`

> [!NOTE]
> **Explanation:**  
> User account creation.

---

### Q4: What is the name of the new user account?

`svc_backup`

> [!NOTE]
> **Explanation:**  
> Named like a service account.

---

### Insight

> [!TIP]
> Out of hours plus a known bad source settles it

---

### Common Struggles

> [!WARNING]
> - Accepting "maybe the admin started early" without checking the source

---

## Task 5: Exposing Command Execution

**Room Objective:**  
Follow the commands, including those with no alert.

---

### Key Learning

- Follow child processes and script blocks
- PowerShell 4104 shows script text
- Archive tools can raise no alert

---

```text
@timestamp >= "2025-07-20T05:13:15" and process.parent.name:cmd.exe and user.name:Administrator
@timestamp >= "2025-07-20T05:13:15" and (winlog.event_id:4732 or process.parent.name:cmd.exe)
@timestamp >= "2025-07-20T05:13:15" and event.module:powershell and event.code:4104
process.name: "Rar.exe"
```

The account was added to three groups, then discovery ran in PowerShell. `Rar.exe` was used by the new account to archive data, with no alert because the software is legitimately used by the client.

---

### Q1: What command adds the new account to the "Remote Desktop Users" group?

`net localgroup "Remote Desktop Users" svc_backup /add`

> [!NOTE]
> **Explanation:**  
> From the command line of the child process.

---

### Q2: What is the winlog.record_id of the 4732 event adding the user to the Administrator group?

`17254`

> [!NOTE]
> **Explanation:**  
> The matching security group event.

---

### Q3: What PowerShell command was run at 05:16:14.628?

`net group "Domain Admins" /domain`

> [!NOTE]
> **Explanation:**  
> Looking for the most privileged domain accounts.

---

### Q4: What is the name of the archive created using Rar.exe?

`finance_it_archive.rar`

> [!NOTE]
> **Explanation:**  
> Data staged for removal.

---

### Insight

> [!TIP]
> The most worrying step, archiving finance data, was the one without an alert

---

### Common Struggles

> [!WARNING]
> - Querying with the wrong time range
> - Confusing `winlog.record_id` with the event ID
> - Sorting newest first and reading the story backwards

---

# Tools / Technologies Introduced

- Elastic, Kibana, KQL
- Sysmon, PowerShell logging

---

# Attack Timeline Cheat Sheet

| Stage | Evidence |
|------|----------|
| Exploit | POSTs to `proxyLogon.ecp` |
| Web shell | `errorEE.aspx?cmd=` |
| Access | Administrator logon |
| Persistence | `svc_backup` and group changes |
| Discovery | PowerShell and `net` |
| Collection | `finance_it_archive.rar` |

---

# Reflection

Each alert alone could be argued with. Together they were one intrusion.

> **Exploit → Shell → Logon → Account → Collect**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Escalate as one incident rather than separate alerts
> - Patch Exchange, remove the shell and the account
> - Check whether the archive left the network
