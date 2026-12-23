<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-12-threat-analysis-tools-01-intro-to-cyber-threat-intel.svg" alt="Intro to Cyber Threat Intel banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Intro to Cyber Threat Intel

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Threat Intelligence)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/cyberthreatintel"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735575216267" width="110" alt="Intro to Cyber Threat Intel room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/cyberthreatintel"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room explains **Cyber Threat Intelligence (CTI)** and how an L1 analyst uses it to decide which alerts matter.

It covers:

- Data, information and intelligence
- Indicator types and intelligence classes
- The six phase CTI lifecycle
- TLP, ATT&CK, D3FEND, kill chain, STIX and TAXII
- Building a threat profile

> Intelligence is information that answers **"so what?"**

My earlier module on a related topic is [Cyber Defence Frameworks](../../04-cyber-defence-frameworks).

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Cyber Threat Intelligence | Basics and classes | ✔ |
| 3 | CTI Lifecycle | Six phases | ✔ |
| 4 | Standards and Frameworks | Common language | ✔ |
| 5 | Practical Analysis | Threat profile | ✔ |

---

# Key Concepts Covered

- IOC, IOA and TTP
- Feeds and platforms
- Strategic, tactical, operational and technical intel
- Sharing rules

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Raw data")
    n1("Information")
    n2("Analysed intelligence")
    n3("Shared under rules")
    n4("Better detection")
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
  root((Intro to Cyber Threat Intel))
    Introduction
      Room goals
    Cyber Threat Intelligence
      Basics and classes
    CTI Lifecycle
      Six phases
    Standards and Frameworks
      Common language
    Practical Analysis
      Threat profile
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Cyber Threat Intelligence

**Room Objective:**  
Understand what makes something intelligence.

---

### Key Learning

- Data becomes intelligence once it answers "so what"
- Enrichment answers who and what
- Record the source of each fact

---

CTI asks who or what is behind an indicator, how it behaved before and what to do now.

| Layer | Example |
|------|---------|
| Data | An IP and port |
| Information | Who owns it and when first seen |
| Intelligence | It is an active C2, block it |

| Term | Meaning |
|-----|---------|
| IOC | Evidence of a breach |
| IOA | A malicious action under way |
| TTP | The adversary's methods, often as ATT&CK IDs |

| Class | Content |
|------|---------|
| Strategic | Trends for business decisions |
| Tactical | Adversary behaviour and TTPs |
| Operational | Campaign motives and intent |
| Technical | IPs, hashes and other artefacts |

A **feed** is a stream of indicators. A **platform** such as MISP or OpenCTI stores and relates them. Sources include internal telemetry, commercial services, OSINT and sharing communities.

---

### Q1: What does CTI stand for?

`Cyber Threat Intelligence`

> [!NOTE]
> **Explanation:**  
> The discipline the room introduces.

---

### Q2: IP addresses, hashes and other threat artefacts would be found under which classification?

`Technical Intel`

> [!NOTE]
> **Explanation:**  
> It deals with atomic indicators.

---

### Insight

> [!TIP]
> An indicator without context cannot drive a decision

---

### Common Struggles

> [!WARNING]
> - Calling raw data intelligence

---

## Task 3: CTI Lifecycle

**Room Objective:**  
Follow intelligence from question to feedback.

---

### Key Learning

- Six phases, ending in feedback that restarts the cycle
- TLP travels with the indicator

---

| Phase | What happens |
|------|--------------|
| Direction | Define assets, risks and questions |
| Collection | Gather from sources |
| Processing | Normalise, deduplicate and correlate |
| Analysis | Judge relevance and confidence |
| Dissemination | Deliver to each audience |
| Feedback | Measure and refine |

The **Traffic Light Protocol** controls sharing: CLEAR (no limit), GREEN (community), AMBER (organisation and need-to-know), RED (named recipients). When sources disagree, keep the stricter label.

---

### Q1: At which phase is data converted into usable formats through sorting, organising, correlation and presentation?

`Processing`

> [!NOTE]
> **Explanation:**  
> Raw feeds are standardised and linked here.

---

### Q2: During which phase do analysts define the questions to investigate?

`Direction`

> [!NOTE]
> **Explanation:**  
> It sets the requirement for everything after.

---

### Insight

> [!TIP]
> A clear question at the start decides what is worth collecting

---

### Common Struggles

> [!WARNING]
> - Collecting first and looking for a question later

---

## Task 4: CTI Standards & Frameworks

**Room Objective:**  
Learn the shared vocabulary.

---

### Key Learning

- ATT&CK and D3FEND name behaviour, STIX and TAXII move it
- Kill chain places the activity
- STIX and TAXII support sharing

---

| Standard | Use |
|---------|-----|
| MITRE ATT&CK | Label attacker techniques |
| MITRE D3FEND | Find defensive techniques |
| Cyber Kill Chain | Place activity in an attack stage |
| CVE, CVSS, NVD | Identify and score vulnerabilities |
| STIX | JSON format describing intelligence |
| TAXII | API for exchanging it |

Not everything should be shared: privacy law, agreements or the risk of tipping off the adversary can prevent it.

---

### Q1: What sharing models are supported by TAXII?

`Collection and Channel`

> [!NOTE]
> **Explanation:**  
> Collections are requested from a producer, channels push from a central server.

---

### Q2: When an adversary has access and is extracting data, what kill chain phase are they on?

`Actions on Objectives`

> [!NOTE]
> **Explanation:**  
> Data theft is their goal being carried out.

---

### Insight

> [!TIP]
> STIX is the format, TAXII is the transport

---

### Common Struggles

> [!WARNING]
> - Mixing up the two

---

## Task 5: Practical Analysis

**Room Objective:**  
Fill in a threat profile from a security monitoring tool.

---

### Key Learning

- Fill a threat profile from observed activity
- Record sender and downloaded file
- Link them in one profile

---

I followed the activity in the lab site and recorded the sender, the downloaded file and the related details in the profile.

---

### Q1: What was the source email address?

`vipivillain@badbank.com`

> [!NOTE]
> **Explanation:**  
> Sender of the malicious message in the lab.

---

### Q2: What was the name of the file downloaded?

`flbpfuh.exe`

> [!NOTE]
> **Explanation:**  
> A random looking executable name.

---

### Q3: After building the threat profile, what message do you receive?

`THM{NOW_I_CAN_CTI}`

> [!NOTE]
> **Explanation:**  
> Awarded when the profile is complete.

---

### Insight

> [!TIP]
> The same IP can be data, information or intelligence depending on what has been done with it

---

### Common Struggles

> [!WARNING]
> - Mixing up tactical and technical intelligence
> - Ingesting every feed and drowning in false positives
> - Dropping the TLP label when copying an indicator

---

# Tools / Technologies Introduced

- MISP, OpenCTI
- STIX, TAXII
- MITRE ATT&CK and D3FEND

---

# CTI Cheat Sheet

1. What is the indicator type?
2. What do trusted sources say?
3. Has it been seen internally?
4. How confident am I?
5. Who needs to know, and under what TLP?

---

# Reflection

CTI turned out to be part of ordinary triage rather than a separate job.

> **Direct → Collect → Process → Analyse → Share → Improve**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Note the source of every indicator
> - A local sighting raises priority more than any feed
