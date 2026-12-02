# TryHackMe Room: Splunk: The Basics

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (SIEM Tooling)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room introduces **Splunk**: its components, interface, data upload and first searches on VPN logs.

It covers:

- Forwarder, Indexer, Search Head
- Navigating the interface
- Adding data
- Basic SPL searches

> Splunk = **Forward → Index → Search**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Connect with the Lab | Setup | ✔ |
| 3 | Splunk Components | Architecture | ✔ |
| 4 | Navigating Splunk | Interface | ✔ |
| 5 | Adding Data | Upload and search | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Splunk architecture
- Search Processing Language (SPL)
- Indexes and source types
- Filtering and counting events

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand what Splunk is used for.

---

## Task 3: Splunk Components

**Room Objective:**  
Learn how data moves through Splunk.

---

| Component | Role |
|----------|-----|
| Forwarder | Lightweight agent that collects data and sends it on |
| Indexer | Parses and normalises data into field-value pairs and stores events |
| Search Head | Where users search with SPL and build tables and charts |

Typical sources: web servers, Windows Event Logs, PowerShell, Sysmon, Linux hosts, databases.

---

### Q1: Which component collects and sends data to the Splunk instance?

`Forwarder`

**Explanation:**  
It runs on the monitored host and uses few resources.

---

## Task 4: Navigating Splunk

**Room Objective:**  
Find your way around the home screen.

---

| Area | Use |
|-----|----|
| Splunk Bar | Messages, Settings, Activity, Help, Find |
| Apps Panel | Installed apps, default is Search & Reporting |
| Explore Splunk | Add data, add apps, documentation |
| Home Dashboard | Saved dashboards |

---

### Q1: In the Add Data tab, which option collects data from files and ports?

`Monitor`

**Explanation:**  
It keeps watching a live source, unlike a one-off upload.

---

## Task 5: Adding Data

**Room Objective:**  
Upload a VPN log into a new index and query it.

---

### Upload Steps

1. Select source
2. Select source type (JSON here)
3. Input settings: create the `vpn_logs` index
4. Review
5. Done

Set the time picker to **All time**. Uploading twice into one index counts every event twice.

---

### Searches Used

```text
index=vpn_logs | stats count
index=vpn_logs | spath | search UserName="Maleena" | stats count
index=vpn_logs | spath | search Source_ip="107.14.182.38" | stats values(UserName) as UserName count
index=vpn_logs | spath | search Source_Country!="France" | stats count
index=vpn_logs | spath | search Source_ip="107.3.206.58" | stats count
```

`spath` parses the JSON fields when they do not appear automatically.

---

### Q1: How many events are present in the log file?

`2862`

**Explanation:**  
Total count for the index.

---

### Q2: How many log events are captured for the user Maleena?

`60`

**Explanation:**  
Filtered on UserName.

---

### Q3: What username is associated with IP 107.14.182.38?

`Smith`

**Explanation:**  
Filtered on the source IP and listed the username.

---

### Q4: How many events came from all countries except France?

`2814`

**Explanation:**  
Used the `!=` operator.

---

### Q5: How many VPN events were associated with IP 107.3.206.58?

`14`

**Explanation:**  
Filtered on the source IP and counted.

---

### Insight

> A good search is a precise question

---

### Common Struggles

- Leaving the time range too narrow and seeing no results
- Uploading the same file into the same index twice
- Mistyping field names, which are case sensitive

---

## Task 6: Conclusion

- Components, interface and ingestion form the base for investigations in Splunk

---

# Tools / Technologies Introduced

- Splunk Enterprise
- Splunk Forwarder
- SPL

---

# SPL Cheat Sheet

| Command | Purpose |
|--------|--------|
| `index=name` | Choose the data |
| `spath` | Extract JSON fields |
| `search field="value"` | Filter |
| `field!="value"` | Exclude |
| `stats count` | Count events |
| `stats values(field)` | List unique values |

---

# Reflection

Querying is the skill that makes a SIEM useful.

> **Ingest → Search → Answer**

### From a SOC / DFIR POV

- VPN logs show who connected, from where and when
- Counting by user or IP is a quick way to spot outliers
