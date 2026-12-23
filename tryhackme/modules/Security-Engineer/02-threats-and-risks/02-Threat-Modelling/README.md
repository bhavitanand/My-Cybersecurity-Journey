<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-02-threats-and-risks-02-threat-modelling.svg" alt="Threat Modelling banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Threat Modelling

**Path:** Security Engineer  
**Module Type:** Concept + Practical (ATT&CK, DREAD, STRIDE, PASTA)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/threatmodelling"><img src="https://cdn-images.tryhackme.com/room-icons/46ad1a67e52a27e679bc0b65f9d6ed8c.png" width="110" alt="Threat Modelling room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/threatmodelling"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Identify assets")
    n1("Identify threats")
    n2("Map techniques")
    n3("Score")
    n4("Mitigate")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n0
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
  root((Threat Modelling))
    Introduction
      Objectives
    Threat Modelling Overview
      Process, teams, attack trees
    Modelling with MITRE ATT&CK
      Tactics and techniques
    Mapping with ATT&CK Navigator
      Layers and filters
    DREAD Framework
      Scoring
    STRIDE Framework
      Threat categories
    PASTA Framework
      Risk-centric process
    Conclusion
      Framework comparison
```

---
<!-- /viz:diagram -->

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

Threat modelling is a systematic way to identify, prioritise and address threats by simulating attack scenarios against real systems, so effort goes where it reduces risk most.

| Term | House analogy |
|-----|--------------|
| Threat | Someone breaking in and taking your belongings |
| Vulnerability | Broken locks or open windows |
| Risk | Likelihood of burglary given a high crime area and no alarm |

### High level process

1. Define the scope
2. Identify assets, with diagrams and their importance
3. Identify threats, including insiders and social engineering
4. Analyse vulnerabilities and prioritise by likelihood and impact
5. Design and implement countermeasures
6. Monitor and evaluate

---

### Q1: What is a weakness or flaw in a system, application, or process that can be exploited by a threat?

`vulnerability`

> [!NOTE]
> **Explanation:**  
> The threat is what uses it; the weakness itself is the vulnerability.

---

### Q2: Based on the provided high-level methodology, what is the process of developing diagrams to visualise the organisation's architecture and dependencies?

`Asset Identification`

> [!NOTE]
> **Explanation:**  
> It is the step that records what exists and how it connects.

---

### Q3: What diagram describes and analyses potential threats against a system or application?

`attack tree`

> [!NOTE]
> **Explanation:**  
> It breaks an attacker's goal into smaller actions.

---

### Insight

> [!TIP]
> An attack tree shows several routes to one goal

---

### Common Struggles

> [!WARNING]
> - Mixing up threat, vulnerability and risk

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

An ATT&CK technique page, such as *Exploit Public-Facing Application*, gives the description, **procedure examples** from real actors, **mitigations**, **detections** and references.

In the process above, a **Map to ATT&CK** step follows "Identify threats", so each threat arrives with known mitigations and detections. The framework can also trace likely attack paths from your own technology (an Office 365 user cares about techniques for that platform) and build threat scenarios.

---

### Q1: What is the technique ID of "Exploit Public-Facing Application"?

`T1190`

> [!NOTE]
> **Explanation:**  
> The ID shown on the technique page.

---

### Q2: Under what tactic does this technique belong?

`Initial Access`

> [!NOTE]
> **Explanation:**  
> It is a way of getting into the environment.

---

### Insight

> [!TIP]
> Use observed behaviour, not imagined attacks only

---

### Common Struggles

> [!WARNING]
> - Listing techniques that do not apply to the system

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

The **ATT&CK Navigator** is a web tool for making coloured layers of the matrix.

| Feature | Use |
|--------|-----|
| New layer | Choose Enterprise, Mobile or ICS |
| Search and multiselect | By technique, group, software, mitigation, campaign or data source |
| Select a group | Searching APT41 highlights its techniques |
| Annotate | Fill colour, score and comment |
| Export | JSON (to reload), Excel or SVG |
| Filters | For example by platform |

---

### Q1: How many MITRE ATT&CK techniques are attributed to APT33?

`31`

> [!NOTE]
> **Explanation:**  
> Count of techniques selected for the group in the lab's Navigator version.

---

### Q2: Upon applying the IaaS platform filter, how many techniques are under the Discovery tactic?

`13`

> [!NOTE]
> **Explanation:**  
> Read from the filtered matrix.

---

### Insight

> [!TIP]
> A coloured matrix communicates gaps quickly

---

### Common Struggles

> [!WARNING]
> - Colouring without recording why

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

**DREAD** is Microsoft's model for rating threats.

| Letter | Question |
|-------|----------|
| Damage | How bad would it be? |
| Reproducibility | How easy to repeat? |
| Exploitability | How much work to launch? |
| Affected users | How many are hit? |
| Discoverability | How easy to find? |

Each is rated from 1 to 10 and the **average** is the rating. It is opinion based, so agree written definitions for each score (for damage the room's scale runs from minor infrastructure disclosure up to a complete data leak), discuss scores across teams and review them.

---

### Q1: What DREAD component assesses the potential harm from successfully exploiting a vulnerability?

`Damage`

> [!NOTE]
> **Explanation:**  
> Damage covers data loss, downtime and reputation.

---

### Q2: What DREAD component evaluates how others can easily find and identify the vulnerability?

`Discoverability`

> [!NOTE]
> **Explanation:**  
> Public knowledge and exposure raise this score.

---

### Q3: Which DREAD component considers the number of impacted users when a vulnerability is exploited?

`Affected Users`

> [!NOTE]
> **Explanation:**  
> It measures reach.

---

### Insight

> [!TIP]
> Scores rank threats, though they remain judgements

---

### Common Struggles

> [!WARNING]
> - Treating a score as a measurement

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

**STRIDE**, also from Microsoft, sorts threats by the property they break.

| Category | Breaks | Example |
|---------|--------|---------|
| Spoofing | Authentication | Sending email as another user, a phishing site |
| Tampering | Integrity | Changing another user's password, installing a backdoor |
| Repudiation | Non repudiation | Denying a transfer where nothing was audited |
| Information disclosure | Confidentiality | Open database or public cloud storage |
| Denial of service | Availability | Flooding a server, ransomware |
| Elevation of privilege | Authorisation | A normal user reaching the admin console |

One scenario can hit several categories: SQL injection involves tampering and information disclosure, so results are usually shown as a checklist table.

---

### Q1: What foundational information security concept does the STRIDE framework build upon?

`CIA Triad`

> [!NOTE]
> **Explanation:**  
> STRIDE extends confidentiality, integrity and availability with identity and accountability properties.

---

### Q2: What policy does Information Disclosure violate?

`Confidentiality`

> [!NOTE]
> **Explanation:**  
> Data reaches someone who should not see it.

---

### Q3: Which STRIDE component involves unauthorised modification or manipulation of data?

`Tampering`

> [!NOTE]
> **Explanation:**  
> Tampering breaks integrity.

---

### Q4: Which STRIDE component refers to the disruption of the system's availability?

`Denial of Service`

> [!NOTE]
> **Explanation:**  
> Legitimate users can no longer use the system.

---

### Q5: Provide the flag for the simulated threat modelling exercise.

`THM{m0d3ll1ng_w1th_STR1D3}`

> [!NOTE]
> **Explanation:**  
> Shown after completing the payment system scenario.

---

### Insight

> [!TIP]
> Each STRIDE letter breaks one security property

---

### Common Struggles

> [!WARNING]
> - Putting one threat in the wrong category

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

**PASTA** (Process for Attack Simulation and Threat Analysis) is risk centred with seven stages.

| Stage | Focus |
|------|-------|
| 1. Define objectives | Business and security goals |
| 2. Define technical scope | Systems, dependencies |
| 3. Decompose the application | Components and data flows |
| 4. Analyse threats | Who and what could attack |
| 5. Vulnerability analysis | Weaknesses present |
| 6. Analyse attacks | Simulate how they would be used |
| 7. Risk and impact analysis | Prioritise countermeasures |

---

### Q1: In which step of the framework do you break down the system into its components?

`Decompose the Application`

> [!NOTE]
> **Explanation:**  
> Step 3.

---

### Q2: During which step of the PASTA framework do you simulate potential attack scenarios?

`Analyse the Attacks`

> [!NOTE]
> **Explanation:**  
> Step 6, often using attack trees.

---

### Q3: In which step of the PASTA framework do you create an inventory of assets?

`Define the Technical Scope`

> [!NOTE]
> **Explanation:**  
> Step 2.

---

### Q4: Provide the flag for the simulated threat modelling exercise.

`THM{c00k1ng_thr34ts_w_P4ST4}`

> [!NOTE]
> **Explanation:**  
> Shown after completing the online banking scenario.

---

### Insight

> [!TIP]
> A threat model is only useful while it still matches the system, so it has to be revisited

---

### Common Struggles

> [!WARNING]
> - Choosing between frameworks as if only one could be used
> - Scoring DREAD without written criteria
> - Mixing up the early PASTA steps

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

> [!IMPORTANT]
> - Mapping detections onto ATT&CK Navigator shows the gaps at a glance
> - Techniques used by groups targeting the sector are a good source of hunting ideas
> - Repudiation threats are really logging requirements
