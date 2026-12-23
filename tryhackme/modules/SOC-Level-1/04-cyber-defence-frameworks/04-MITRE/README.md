<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-04-cyber-defence-frameworks-04-mitre.svg" alt="MITRE banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: MITRE

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Threat Frameworks)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/mitre"><img src="https://cdn-images.tryhackme.com/room-icons/2aade89334d1b77f209834edba7853dc.png" width="110" alt="MITRE room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/mitre"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **MITRE's** security resources: ATT&CK, CAR, D3FEND and related projects. MITRE is a not-for-profit research organisation.

It covers:

- Tactics, Techniques, Procedures
- ATT&CK in operations and threat intelligence
- Cyber Analytics Repository (CAR)
- D3FEND
- Emulation tools and newer frameworks

> ATT&CK = **how attacks happen**, D3FEND = **how to stop them**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | MITRE overview | ✔ |
| 2 | ATT&CK Framework | Structure | ✔ |
| 3 | ATT&CK in Operation | Who uses it | ✔ |
| 4 | ATT&CK for Threat Intelligence | Profiling a group | ✔ |
| 5 | Cyber Analytics Repository | Detections | ✔ |
| 6 | D3FEND | Defences | ✔ |
| 7 | Other Projects | Emulation, ATLAS, AADAPT | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- TTPs
- ATT&CK Matrix and Navigator
- Detection analytics
- Defensive technique mapping
- Adversary emulation

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Tactic: why")
    n1("Technique: how")
    n2("Procedure: exact steps")
    n3("Detection and mitigation")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((MITRE))
    Introduction
      MITRE overview
    ATT&CK Framework
      Structure
    ATT&CK in Operation
      Who uses it
    ATT&CK for Threat Intelligence
      Profiling a group
    Cyber Analytics Repository
      Detections
    D3FEND
      Defences
    Other Projects
      Emulation, ATLAS, AADAPT
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand what MITRE offers red and blue teams.

---

### Key Learning

- MITRE publishes **ATT&CK, CAR, D3FEND** and more
- Useful to both red and blue teams

---

These are public knowledge bases, so findings written with their IDs can be understood by another team without extra explanation. My earlier notes on SOC basics are under [Defensive Security](../../../Cyber-Security-101/10-defensive-security).

---

### Insight

> [!TIP]
> A shared ID saves a paragraph of description

---

### Common Struggles

> [!WARNING]
> - Thinking MITRE is only ATT&CK

---

## Task 2: ATT&CK Framework

**Room Objective:**  
Understand the structure.

---

### Key Learning

- **Tactic** = why, **technique** = how, **procedure** = the actual instance
- Separate matrices for Enterprise, Mobile and ICS

---

| Term | Meaning |
|-----|--------|
| Tactic | The goal, the "why" |
| Technique | How the goal is achieved |
| Sub-technique | A more specific method |
| Procedure | How it was actually carried out |

Started in 2013. Matrices exist for Enterprise, Mobile and ICS.

**Example:** Reconnaissance (tactic) → Active Scanning (technique) → Vulnerability Scanning (sub-technique).

---

The matrix reads left to right as tactics, with techniques listed under each. One technique can appear under more than one tactic because the same action can serve different goals.

---

### Q1: Which tactic does Phishing belong to?

`Initial Access`

> [!NOTE]
> **Explanation:**  
> Its column in the matrix.

---

### Q2: Which ID belongs to Create Account?

`T1136`

> [!NOTE]
> **Explanation:**  
> Found on the technique page.

---

### Insight

> [!TIP]
> Read the column for the goal and the cell for the method

---

### Common Struggles

> [!WARNING]
> - Using "tactic" and "technique" as if they were the same

---

## Task 3: ATT&CK in Operation

**Room Objective:**  
See how different teams use it.

---

### Key Learning

- Each team uses the same matrix differently
- Group pages list techniques and software
- Navigator layers show coverage visually

---

| Team | Use |
|-----|----|
| CTI | Build actionable actor profiles |
| SOC analysts | Add context and priority to alerts |
| Detection engineers | Map rules to techniques |
| Incident responders | Map the incident timeline |
| Red and purple teams | Emulation plans |

---

For an analyst, mapping an alert to a technique suggests what to check next. For a detection engineer, colouring covered techniques shows the gaps.

---

### Q1: In which country is Mustang Panda based?

`China`

> [!NOTE]
> **Explanation:**  
> From the group page (G0129).

---

### Q2: Which technique ID covers web bugs used to profile targets?

`T1598`

> [!NOTE]
> **Explanation:**  
> Listed in the group's techniques.

---

### Q3: Which software does Mustang Panda use for Access Token Manipulation?

`Cobalt Strike`

> [!NOTE]
> **Explanation:**  
> Shown in the technique entry for the group.

---

### Insight

> [!TIP]
> Gaps in the matrix are a to do list

---

### Common Struggles

> [!WARNING]
> - Mapping alerts to a tactic only, which is too broad to act on

---

## Task 4: ATT&CK for Threat Intelligence

**Room Objective:**  
Research a group targeting a given sector.

---

### Key Learning

- Start from **your sector** and find the groups that target it
- Follow their techniques to mitigations and detection strategies

---

### Scenario

A security analyst in aviation, with the company moving to the cloud.

---

The aviation scenario shows the workflow: group, technique that fits the environment (cloud accounts, since the company is moving to cloud), tooling, mitigation and detection. It turns a long matrix into a short, relevant list.

---

### Q1: Which APT group has targeted aviation since at least 2013?

`APT33`

> [!NOTE]
> **Explanation:**  
> Found in the Groups section.

---

### Q2: Which sub-technique of theirs concerns Office 365 users?

`Cloud Accounts`

> [!NOTE]
> **Explanation:**  
> It abuses cloud identities.

---

### Q3: What tool is linked to the group and that sub-technique?

`Ruler`

> [!NOTE]
> **Explanation:**  
> Listed in ATT&CK.

---

### Q4: Which mitigation advises removing inactive or unused accounts?

`User Account Management`

> [!NOTE]
> **Explanation:**  
> Fewer accounts, smaller attack surface.

---

### Q5: Which Detection Strategy ID detects abused cloud accounts?

`DET0546`

> [!NOTE]
> **Explanation:**  
> From the sub-technique's detection section.

---

### Insight

> [!TIP]
> Start from who targets your sector, then check your coverage

---

### Common Struggles

> [!WARNING]
> - Trying to cover every technique at once

---

## Task 5: Cyber Analytics Repository (CAR)

**Room Objective:**  
Use ready made analytics.

---

### Key Learning

- **CAR** gives ready made analytics tied to ATT&CK
- Includes pseudocode and product queries
- Some have unit tests

---

- Analytics built around ATT&CK, with pseudocode and tool queries (Splunk, EQL, LogPoint)
- Some include unit tests
- Example: CAR-2020-09-001, Scheduled Task file access

---

ATT&CK describes the behaviour and CAR suggests how to detect it. A query still needs adjusting to local field names and normal activity before it is trusted.

---

### Q1: Which tactic is associated with CAR-2019-07-001?

`Defense Evasion`

> [!NOTE]
> **Explanation:**  
> Listed on the analytic page.

---

### Q2: What is the analytic type of Access Permission Modification?

`Situational Awareness`

> [!NOTE]
> **Explanation:**  
> Shown in the analytic's details.

---

### Insight

> [!TIP]
> A borrowed analytic is a starting point, not a finished rule

---

### Common Struggles

> [!WARNING]
> - Deploying a query without tuning it

---

## Task 6: MITRE D3FEND

**Room Objective:**  
Map defensive techniques.

---

### Key Learning

- **D3FEND** is the defensive counterpart
- Techniques link to the digital artefacts they watch
- Connects back to ATT&CK

---

D3FEND (Detection, Denial, and Disruption Framework Empowering Network Defense) has seven tactics, with techniques linked to digital artifacts and ATT&CK. Example: Credential Rotation (D3-CRO).

---

The artefact link is useful in practice: it says which data I need to collect for a defence to work, such as network traffic for logon location analysis.

---

### Q1: Which User Behavior Analysis sub-technique analyses logon geolocation?

`User Geolocation Logon Pattern Analysis`

> [!NOTE]
> **Explanation:**  
> It looks for unusual login locations.

---

### Q2: Which digital artifact does it rely on?

`Network Traffic`

> [!NOTE]
> **Explanation:**  
> Listed in the D3FEND entry.

---

### Insight

> [!TIP]
> No data source, no detection

---

### Common Struggles

> [!WARNING]
> - Choosing a defence without checking the data exists

---

## Task 7: Other MITRE Projects

**Room Objective:**  
Know the related tools.

---

### Key Learning

- **Caldera** automates emulation, the Emulation Library gives plans
- **ATLAS** covers AI systems, **AADAPT** digital assets

---

| Project | Purpose |
|--------|--------|
| Adversary Emulation Library | Step by step emulation plans |
| Caldera | Automated emulation |
| AADAPT | Digital asset and blockchain threats |
| ATLAS | Threats to AI systems |

---

Emulation tests whether detections really fire. The newer matrices apply the same structure to areas ATT&CK does not cover well.

---

### Q1: Which ID is Scrape Blockchain Data in AADAPT?

`ADT3025`

> [!NOTE]
> **Explanation:**  
> From the AADAPT matrix.

---

### Q2: Which tactic does LLM Prompt Obfuscation belong to in ATLAS?

`Defense Evasion`

> [!NOTE]
> **Explanation:**  
> From the ATLAS matrix.

---

### Insight

> [!TIP]
> A detection that has never been tested is a hope

---

### Common Struggles

> [!WARNING]
> - Looking for AI threats only in the Enterprise matrix

---

## Task 8: Conclusion

### Key Learning

- Know which MITRE resource answers which question
- ATT&CK describes, CAR detects
- D3FEND defends, emulation tests

---

- Shared language helps teams compare incidents and improve detections

---

| Question | Resource |
|---------|----------|
| How do attackers do this? | ATT&CK |
| How can I detect it? | CAR |
| How can I defend? | D3FEND |
| Can I test it? | Caldera, emulation plans |

---

### Insight

> [!TIP]
> Describe, detect, defend, test

---

### Common Struggles

> [!WARNING]
> - Using the resources in isolation

---

# Tools / Technologies Introduced

- ATT&CK Navigator
- CAR
- D3FEND
- Caldera

---

# MITRE Cheat Sheet

| Need | Resource |
|-----|---------|
| Describe an attack | ATT&CK |
| Write a detection | CAR |
| Choose a defence | D3FEND |
| Test the defence | Caldera, emulation plans |

---

# Reflection

A common vocabulary makes reports far more useful.

> **Map it, then detect it**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Adding technique IDs to notes helps the next analyst
> - Group profiles suggest what to hunt for next
