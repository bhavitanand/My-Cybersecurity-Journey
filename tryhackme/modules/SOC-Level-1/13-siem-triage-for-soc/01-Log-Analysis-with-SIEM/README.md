# TryHackMe Room: Log Analysis with SIEM

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (SIEM Log Analysis)  
**Difficulty:** Intermediate  
**Status:** Completed  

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

**Explanation:**  
It connects events that mean little alone.

---

### Q2: What is the process of collecting and storing log data from multiple systems into a single location called?

`Centralisation`

**Explanation:**  
One place to search.

---

### Insight

> Time saved gathering is time spent judging

---

### Common Struggles

- Using the SIEM only as an alert list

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

**Explanation:**  
It lets one search work across sources.

---

### Q2: Which log source type can be used to detect the execution of a malicious script?

`Host-Based`

**Explanation:**  
Execution happens on the endpoint.

---

### Insight

> Wrong time zones make wrong stories

---

### Common Struggles

- Reading delayed display time as delayed ingestion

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

**Explanation:**  
Destination of the port 5678 connection.

---

### Q2: Which process initiated this suspicious connection?

`SharePoInt.exe`

**Explanation:**  
The capital I imitates a legitimate product name.

---

### Q3: What is the MD5 hash of the malicious process?

`770D14FFA142F09730B415506249E7D1`

**Explanation:**  
From the Sysmon hash field.

---

### Q4: What is the name of the scheduled task that was created?

`Office365 Install`

**Explanation:**  
Another trusted sounding name, used for persistence.

---

### Insight

> Port to process to persistence

---

### Common Struggles

- Stopping once the destination IP is found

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

**Explanation:**  
From the user creation event.

---

### Q2: Which user escalated to root before that?

`jack-brown`

**Explanation:**  
The session that switched to root.

---

### Q3: From which IP address did this user log in?

`10.14.94.82`

**Explanation:**  
Source of the accepted login.

---

### Q4: How many failed login attempts occurred before the successful login?

`4`

**Explanation:**  
Failures from the same source.

---

### Q5: Which port is the persistence mechanism configured to connect to?

`7654`

**Explanation:**  
Read from the persistence command.

---

### Insight

> Backwards is often the fastest direction

---

### Common Struggles

- Assuming the account's creator logged in directly as root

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

**Explanation:**  
The WordPress login page.

---

### Q2: Which IP address was the source of the activity?

`10.10.243.134`

**Explanation:**  
Top client for that path.

---

### Q3: How can this activity be classified?

`Brute Force`

**Explanation:**  
Repeated login attempts from one source.

---

### Q4: Which tool did the threat actor use?

`WPScan`

**Explanation:**  
Shown by the user agent.

---

### Insight

> `SharePoInt.exe` passes a quick glance, so I read names character by character

---

### Common Struggles

- Forgetting to widen the time range
- Mixing display time with log time
- Searching one source and stopping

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

- State the time zone in every report
- Missing log sources should be reported as gaps
