<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-05-managing-incidents-02-logging-for-accountability.svg" alt="Logging for Accountability banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Logging for Accountability

**Path:** Security Engineer  
**Module Type:** Concept + Practical (Splunk)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/loggingforaccountability"><img src="https://cdn-images.tryhackme.com/room-icons/1e07bbed004efd8d5c601ebf74f989fa.png" width="110" alt="Logging for Accountability room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/loggingforaccountability"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room ties **logging** to the accountability pillar of IAAA, and practises correlating log sources in Splunk.

It covers:

- Non-repudiation and SIEM basics
- Ingestion, storage and retention
- Manual, automated and other log sources
- Correlation

> A log that cannot be proven authentic cannot hold anyone **accountable**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Importance of Logging and Data Aggregation | Non-repudiation, SIEM | ✔ |
| 3 | Log Ingestion and Storage | Hot, warm, cold | ✔ |
| 4 | Types of Logs and Data Sources | Manual and automated | ✔ |
| 5 | Using Logs Effectively | Correlation | ✔ |
| 6 | Improving Incident Response with Accountability | Splunk exercise | ✔ |

---

# Key Concepts Covered

- Non-repudiation
- SIEM search head, indexer, forwarder
- Retention tiers and compliance
- Correlating multiple log sources

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Sources")
    n1("Forwarders")
    n2("Indexer")
    n3("Search head")
    n4("Correlated story")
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
  root((Logging for Accountability))
    Introduction
      Objectives
    Importance of Logging and Data Aggregation
      Non-repudiation, SIEM
    Log Ingestion and Storage
      Hot, warm, cold
    Types of Logs and Data Sources
      Manual and automated
    Using Logs Effectively
      Correlation
    Improving Incident Response with
      Splunk exercise
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Importance of Logging and Data Aggregation

**Room Objective:**  
Connect logging to non-repudiation.

---

### Key Learning

- Logs give accountability and support non-repudiation
- Central logs survive host tampering
- Aggregation allows searching across systems

---

When a log source is proven authentic, a user's actions can be proven against them: **non-repudiation**, the opposite of repudiation. A **SIEM** (Wazuh, Splunk, ELK, QRadar) gives real-time ingestion, alerting, 24/7 visibility, data insights and the ability to investigate past incidents.

---

### Q1: A user being held accountable for their actions, as proven by logs, is known as what?

`non-repudiation`

> [!NOTE]
> **Explanation:**  
> The log evidence stops them denying the action.

---

### Insight

> [!TIP]
> An action that leaves no record cannot be proved

---

### Common Struggles

> [!WARNING]
> - Shared accounts breaking attribution

---

## Task 3: Log Ingestion and Storage

**Room Objective:**  
Know how data arrives and where it lives.

---

### Key Learning

- Forward, index and store centrally
- Parsing into fields makes data searchable
- Search heads query what indexers store

---

A SIEM typically has a **search head**, **indexer** and **forwarder**. Ingestion methods include agent/forwarder, port forwarding, syslog and upload.

| Tier | Access | Example media |
|------|--------|---------------|
| Hot | Frequent | SSD |
| Warm | Occasional | Mixed |
| Cold | Rare, long term | Cheap HDD, tape |

PCI DSS requires audit logs retained for a year, with 90 days immediately available.

---

SIEMs are typically built from a **forwarder** (sends), an **indexer** (stores and indexes) and a **search head** (queries). Ingestion can be by agent or forwarder, port forwarding, syslog or manual upload.

| Storage | For | Media |
|--------|-----|-------|
| Hot | Frequently accessed data | Fast storage |
| Cold | Rarely accessed archives | Low cost disks or tape |

Ingestion is the main point of failure for accountability, and storage fails more through accidents, such as a deleted index or corrupted device, than through attackers. Compliance may require keeping logs for a set period, and they must still be demonstrably unaltered.

---

### Q1: What component of an SIEM is responsible for searching data?

`search head`

> [!NOTE]
> **Explanation:**  
> It is the piece analysts query against.

---

### Q2: How many years must all audit data be stored to be PCI DSS compliant?

`1`

> [!NOTE]
> **Explanation:**  
> The standard's minimum retention period.

---

### Insight

> [!TIP]
> Retention must cover how late incidents are found

---

### Common Struggles

> [!WARNING]
> - Keeping logs only on the host

---

## Task 4: Types of Logs and Data Sources

**Room Objective:**  
Separate manual, automated and other sources.

---

### Key Learning

- Different sources and data types answer different questions
- System, application and network logs differ
- Manual and automated sources both exist

---

| Type | Examples |
|------|----------|
| Manual | Change logs, written notes |
| Automated | System logs, application logs |
| Other | Email, messaging logs, often needed for compliance |

A single log type rarely tells the whole story; combining types lets one validate another.

---

| Kind | Examples |
|------|----------|
| Manual | Change logs |
| Automated | System and application logs |
| Other, often for compliance | Email and messaging logs |

A good source gives the detail an investigation needs. Two kinds can validate each other, for example a firewall log against a system log. Overlapping sources that raise the same alerts add noise and cost.

---

### Q1: A change log is an example of what log source?

`Manual`

> [!NOTE]
> **Explanation:**  
> A person writes it.

---

### Q2: An application log is an example of what log source?

`Automated`

> [!NOTE]
> **Explanation:**  
> The application generates it by default.

---

### Insight

> [!TIP]
> Know which source would show a given action

---

### Common Struggles

> [!WARNING]
> - Collecting everything with no purpose

---

## Task 5: Using Logs Effectively

**Room Objective:**  
Correlate sources into one story.

---

### Key Learning

- Correlation links events across sources
- Join on user, host, address and time
- Dashboards and alerts make patterns visible

---

**Correlation** links separate logs and data to build a complete picture, for example matching a suspicious file creation against browser history or a preceding phishing email in the mail logs.

---

**Correlation** builds relationships between data so they tell one story. If a user creates a suspicious DLL, browser history may show they were searching for an installer, while an email log showing a likely phish just before would point the other way. Enrichment adds context to the same effort.

---

### Q1: What is the process of using multiple log types and sources as part of incident response formally known as?

`correlation`

> [!NOTE]
> **Explanation:**  
> It builds relationships between separate pieces of evidence.

---

### Insight

> [!TIP]
> Time sync makes correlation possible

---

### Common Struggles

> [!WARNING]
> - Ignoring clock differences

---

## Task 6: Improving Incident Response with Accountability

**Room Objective:**  
Correlate a real dataset in Splunk.

---

### Key Learning

- Use the data to reconstruct who did what
- Individual accounts make actions attributable
- Records support later review and lessons

---

Working in the provided Splunk instance, the questions build from the total indexed events down to one user's specific activity, tracing a suspicious utility and the process event that followed it.

---

The exercise uses a preloaded Splunk dataset. The purpose is to correlate several log sources so that an action can be tied to a user with evidence that holds up.

---

### Q1: How many total events are indexed by Splunk?

`12,256`

> [!NOTE]
> **Explanation:**  
> Shown by a search across the full index.

---

### Q2: How many events were indexed from April 15th to 16th 2022?

`12,250`

> [!NOTE]
> **Explanation:**  
> Narrowed with a time filter.

---

### Q3: How many unique users appear in the data set?

`4`

> [!NOTE]
> **Explanation:**  
> Counted from the user field's distinct values.

---

### Q4: How many events are associated with the user "James"?

`5`

> [!NOTE]
> **Explanation:**  
> Filtered to that username.

---

### Q5: What utility was used in the oldest event associated with "James"?

`wmic`

> [!NOTE]
> **Explanation:**  
> Shown in that earliest event.

---

### Q6: What event ID followed process creation events associated with "James"?

`3`

> [!NOTE]
> **Explanation:**  
> A Sysmon network connection event following process creation.

---

### Insight

> [!TIP]
> A log you cannot prove is unaltered is evidence of nothing

---

### Common Struggles

> [!WARNING]
> - Trusting a single log source instead of correlating several
> - Underestimating retention costs until an audit demands older data
> - Missing that non-repudiation depends on log integrity, not just existence

---

# Tools / Technologies Introduced

- Splunk
- Wazuh, ELK, QRadar (other SIEMs)

---

# Logging Cheat Sheet

| Need | Term |
|------|------|
| Prove who did it | Non-repudiation |
| Query logs | Search head |
| Receive/index logs | Indexer / forwarder |
| Combine sources | Correlation |

---

# Reflection

Tracing one user's five events showed how a short chain of logs can tell a full story once correlated.

> **Ingest → Store → Correlate → Prove**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - `wmic` usage is a common discovery or execution technique worth alerting on
> - Retention policy should be checked before it is needed, not during an incident
> - Cross-referencing logs defeats an attacker who tampers with only one source
