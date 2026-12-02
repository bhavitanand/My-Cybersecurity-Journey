# TryHackMe Room: Threat Modelling

**Path:** Security Engineer  
**Module Type:** Concept + Practical (ATT&CK, DREAD, STRIDE, PASTA)  
**Difficulty:** Intermediate  
**Status:** Completed  

---

# Summary

This room covers finding and ranking threats **before** they are exploited, using four frameworks.

It covers:

- Threat, vulnerability and risk
- Attack trees and attack paths
- MITRE ATT&CK and ATT&CK Navigator
- DREAD scoring, STRIDE categories and the seven PASTA steps

> No single framework does everything: map with ATT&CK, categorise with STRIDE, **score** with DREAD

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Threat Modelling Overview | Process, teams, attack trees | ✔ |
| 3 | Modelling with MITRE ATT&CK | Tactics and techniques | ✔ |
| 4 | Mapping with ATT&CK Navigator | Layers and filters | ✔ |
| 5 | DREAD Framework | Scoring | ✔ |
| 6 | STRIDE Framework | Threat categories | ✔ |
| 7 | PASTA Framework | Risk-centric process | ✔ |
| 8 | Conclusion | Framework comparison | ✔ |

---

# Key Concepts Covered

- Reducing risk exposure by modelling attacks early
- Mapping threats to adversary behaviour
- Qualitative scoring
- Collaboration between security, development, IT, GRC and the business

---

# Room Notes & Task Breakdown

---

## Task 2: Threat Modelling Overview

**Room Objective:**  
Learn the general process before any framework.

---

### Key Learning

- Find assets, weaknesses and likely attacks before they happen
- Asset identification comes first
- Attack trees break a goal into the steps that reach it

---

| Term | Meaning | House analogy |
|------|---------|---------------|
| Threat | Event or actor that could cause harm | A burglar |
| Vulnerability | A weakness that can be used | A broken lock |
| Risk | Chance and damage of it happening | A high-crime area with no alarm |

The high-level process:

1. Define the scope
2. Identify assets, with architecture and dependency diagrams
3. Identify threats
4. Analyse vulnerabilities and prioritise risks
5. Develop and implement countermeasures
6. Monitor and evaluate

An **attack tree** puts the attacker's goal at the root and breaks it into strategies and steps. An **attack path** reads the other way, from the entry point through a chain of weaknesses to the objective.

---

### Q1: What is a weakness or flaw in a system, application, or process that can be exploited by a threat?

`vulnerability`

**Explanation:**  
The threat is what uses it; the weakness itself is the vulnerability.

---

### Q2: Based on the provided high-level methodology, what is the process of developing diagrams to visualise the organisation's architecture and dependencies?

`Asset Identification`

**Explanation:**  
It is the step that records what exists and how it connects.

---

### Q3: What diagram describes and analyses potential threats against a system or application?

`attack tree`

**Explanation:**  
It breaks an attacker's goal into smaller actions.

---

### Insight

> An attack tree shows several routes to one goal

---

### Common Struggles

- Mixing up threat, vulnerability and risk

---

## Task 3: Modelling with MITRE ATT&CK

**Room Objective:**  
Map threats to real adversary behaviour.

---

### Key Learning

- ATT&CK supplies realistic techniques for the model
- Tactics give the goal, techniques the method
- Technique IDs make a threat model comparable

---

**ATT&CK** is a knowledge base of tactics (the goal) and techniques (the method). A technique page gives the description, procedure examples, mitigations, detections and references.

In the process, add a "map to ATT&CK" step after identifying threats. It also helps to find attack paths on your own platforms, build scenarios from groups that target your sector and decide what to fix first.

---

### Q1: What is the technique ID of "Exploit Public-Facing Application"?

`T1190`

**Explanation:**  
The ID shown on the technique page.

---

### Q2: Under what tactic does this technique belong?

`Initial Access`

**Explanation:**  
It is a way of getting into the environment.

---

### Insight

> Use observed behaviour, not imagined attacks only

---

### Common Struggles

- Listing techniques that do not apply to the system

---

## Task 4: Mapping with ATT&CK Navigator

**Room Objective:**  
Visualise the relevant techniques.

---

### Key Learning

- Navigator layers show relevant techniques and coverage
- Layers highlight techniques used by chosen groups
- Comparing layers shows overlap and gaps

---

**ATT&CK Navigator** builds layers over the Enterprise, Mobile or ICS matrix. You can search groups, software and mitigations, multi-select techniques, filter by platform, sort, expand sub-techniques, colour, score, comment and export to JSON, Excel or SVG.

The scenario is a financial company using Google Cloud, an in-house banking platform and a CRM, with groups such as APT28, APT29, Carbanak, FIN7 and Lazarus in scope. Priority techniques included T1190 (public-facing app), T1068 (privilege escalation exploit), T1530 (data from cloud storage) and T1498 (network denial of service).

---

### Q1: How many MITRE ATT&CK techniques are attributed to APT33?

`31`

**Explanation:**  
Count of techniques selected for the group in the lab's Navigator version.

---

### Q2: Upon applying the IaaS platform filter, how many techniques are under the Discovery tactic?

`13`

**Explanation:**  
Read from the filtered matrix.

---

### Insight

> A coloured matrix communicates gaps quickly

---

### Common Struggles

- Colouring without recording why

---

## Task 5: DREAD Framework

**Room Objective:**  
Score risks consistently.

---

### Key Learning

- Damage, Reproducibility, Exploitability, Affected users, Discoverability
- Each factor is scored and combined
- Useful for ordering which threat to fix first

---

| Letter | Question |
|--------|----------|
| Damage | How bad would it be? |
| Reproducibility | How easily can it be repeated? |
| Exploitability | How much work is it to launch? |
| Affected users | How many are impacted? |
| Discoverability | How easy is it to find? |

DREAD, from Microsoft, rates each from 1 to 10 and averages them. In the room's example an unauthenticated RCE scores 8, an IDOR 6.5 and an information disclosure misconfiguration 5. It is opinion based, so write down what each score means, agree scores as a group and use it with other methods.

---

### Q1: What DREAD component assesses the potential harm from successfully exploiting a vulnerability?

`Damage`

**Explanation:**  
Damage covers data loss, downtime and reputation.

---

### Q2: What DREAD component evaluates how others can easily find and identify the vulnerability?

`Discoverability`

**Explanation:**  
Public knowledge and exposure raise this score.

---

### Q3: Which DREAD component considers the number of impacted users when a vulnerability is exploited?

`Affected Users`

**Explanation:**  
It measures reach.

---

### Insight

> Scores rank threats, though they remain judgements

---

### Common Struggles

- Treating a score as a measurement

---

## Task 6: STRIDE Framework

**Room Objective:**  
Categorise threats by the property they break.

---

### Key Learning

- Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation
- Each category maps to a broken property such as integrity or availability
- Applied per component or data flow of a diagram

---

| Threat | Violates | Example |
|--------|----------|---------|
| Spoofing | Authentication | Email sent as someone else |
| Tampering | Integrity | Changing another user's password |
| Repudiation | Non-repudiation | Denying a transfer with no audit trail |
| Information disclosure | Confidentiality | Open database or storage bucket |
| Denial of service | Availability | Request flood |
| Elevation of privilege | Authorisation | Normal user reaching the admin console |

Steps: decompose the system and its trust boundaries, apply each category to every component, assess impact and likelihood, design countermeasures (DMARC, DKIM and SPF against spoofing), validate and keep the model current.

---

### Q1: What foundational information security concept does the STRIDE framework build upon?

`CIA Triad`

**Explanation:**  
STRIDE extends confidentiality, integrity and availability with identity and accountability properties.

---

### Q2: What policy does Information Disclosure violate?

`Confidentiality`

**Explanation:**  
Data reaches someone who should not see it.

---

### Q3: Which STRIDE component involves unauthorised modification or manipulation of data?

`Tampering`

**Explanation:**  
Tampering breaks integrity.

---

### Q4: Which STRIDE component refers to the disruption of the system's availability?

`Denial of Service`

**Explanation:**  
Legitimate users can no longer use the system.

---

### Q5: Provide the flag for the simulated threat modelling exercise.

`THM{m0d3ll1ng_w1th_STR1D3}`

**Explanation:**  
Shown after completing the payment system scenario.

---

### Insight

> Each STRIDE letter breaks one security property

---

### Common Struggles

- Putting one threat in the wrong category

---

## Task 7: PASTA Framework

**Room Objective:**  
Follow a risk-centric, seven-step method.

---

### Key Learning

- PASTA is a seven stage, risk centred process
- It starts from business objectives and technical scope
- It ends with risk analysis and countermeasures

---

**PASTA** (Process for Attack Simulation and Threat Analysis), by Tony UcedaVélez and Marco Morana, ties threats to business objectives.

1. Define the objectives
2. Define the technical scope (asset inventory, architecture, data flows)
3. Decompose the application (entry points, trust boundaries, roles)
4. Analyse the threats
5. Analyse vulnerabilities and weaknesses
6. Analyse the attacks (simulate scenarios, likelihood and impact)
7. Risk and impact analysis, then countermeasures

---

### Q1: In which step of the framework do you break down the system into its components?

`Decompose the Application`

**Explanation:**  
Step 3.

---

### Q2: During which step of the PASTA framework do you simulate potential attack scenarios?

`Analyse the Attacks`

**Explanation:**  
Step 6, often using attack trees.

---

### Q3: In which step of the PASTA framework do you create an inventory of assets?

`Define the Technical Scope`

**Explanation:**  
Step 2.

---

### Q4: Provide the flag for the simulated threat modelling exercise.

`THM{c00k1ng_thr34ts_w_P4ST4}`

**Explanation:**  
Shown after completing the online banking scenario.

---

### Insight

> A threat model is only useful while it still matches the system, so it has to be revisited

---

### Common Struggles

- Choosing between frameworks as if only one could be used
- Scoring DREAD without written criteria
- Mixing up the early PASTA steps

---

# Tools / Technologies Introduced

- MITRE ATT&CK and ATT&CK Navigator
- DREAD, STRIDE, PASTA
- Attack trees

---

# Threat Modelling Cheat Sheet

| Need | Use |
|------|-----|
| Real adversary techniques | ATT&CK |
| Categorise software threats | STRIDE |
| Rank by score | DREAD |
| Business-aligned process | PASTA |
| Show routes to a goal | Attack tree |

---

# Reflection

The frameworks answer different questions, and the scenarios showed that choosing who to ask is part of the method.

> **Scope → Assets → Threats → Prioritise → Mitigate**

### From a SOC / DFIR POV

- Mapping detections onto ATT&CK Navigator shows the gaps at a glance
- Techniques used by groups targeting the sector are a good source of hunting ideas
- Repudiation threats are really logging requirements
