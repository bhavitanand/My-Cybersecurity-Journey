# TryHackMe Room: Intro to Cyber Threat Intel

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Threat Intelligence)  
**Difficulty:** Beginner  
**Status:** Completed  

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

**Explanation:**  
The discipline the room introduces.

---

### Q2: IP addresses, hashes and other threat artefacts would be found under which classification?

`Technical Intel`

**Explanation:**  
It deals with atomic indicators.

---

### Insight

> An indicator without context cannot drive a decision

---

### Common Struggles

- Calling raw data intelligence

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

**Explanation:**  
Raw feeds are standardised and linked here.

---

### Q2: During which phase do analysts define the questions to investigate?

`Direction`

**Explanation:**  
It sets the requirement for everything after.

---

### Insight

> A clear question at the start decides what is worth collecting

---

### Common Struggles

- Collecting first and looking for a question later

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

**Explanation:**  
Collections are requested from a producer, channels push from a central server.

---

### Q2: When an adversary has access and is extracting data, what kill chain phase are they on?

`Actions on Objectives`

**Explanation:**  
Data theft is their goal being carried out.

---

### Insight

> STIX is the format, TAXII is the transport

---

### Common Struggles

- Mixing up the two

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

**Explanation:**  
Sender of the malicious message in the lab.

---

### Q2: What was the name of the file downloaded?

`flbpfuh.exe`

**Explanation:**  
A random looking executable name.

---

### Q3: After building the threat profile, what message do you receive?

`THM{NOW_I_CAN_CTI}`

**Explanation:**  
Awarded when the profile is complete.

---

### Insight

> The same IP can be data, information or intelligence depending on what has been done with it

---

### Common Struggles

- Mixing up tactical and technical intelligence
- Ingesting every feed and drowning in false positives
- Dropping the TLP label when copying an indicator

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

- Note the source of every indicator
- A local sighting raises priority more than any feed
