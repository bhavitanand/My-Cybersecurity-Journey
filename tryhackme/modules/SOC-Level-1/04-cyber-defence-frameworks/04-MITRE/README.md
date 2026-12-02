# TryHackMe Room: MITRE

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Threat Frameworks)  
**Difficulty:** Beginner  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand what MITRE offers red and blue teams.

---

## Task 2: ATT&CK Framework

**Room Objective:**  
Understand the structure.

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

### Q1: Which tactic does Phishing belong to?

`Initial Access`

**Explanation:**  
Its column in the matrix.

---

### Q2: Which ID belongs to Create Account?

`T1136`

**Explanation:**  
Found on the technique page.

---

## Task 3: ATT&CK in Operation

**Room Objective:**  
See how different teams use it.

---

| Team | Use |
|-----|----|
| CTI | Build actionable actor profiles |
| SOC analysts | Add context and priority to alerts |
| Detection engineers | Map rules to techniques |
| Incident responders | Map the incident timeline |
| Red and purple teams | Emulation plans |

---

### Q1: In which country is Mustang Panda based?

`China`

**Explanation:**  
From the group page (G0129).

---

### Q2: Which technique ID covers web bugs used to profile targets?

`T1598`

**Explanation:**  
Listed in the group's techniques.

---

### Q3: Which software does Mustang Panda use for Access Token Manipulation?

`Cobalt Strike`

**Explanation:**  
Shown in the technique entry for the group.

---

## Task 4: ATT&CK for Threat Intelligence

**Room Objective:**  
Research a group targeting a given sector.

---

### Scenario

A security analyst in aviation, with the company moving to the cloud.

---

### Q1: Which APT group has targeted aviation since at least 2013?

`APT33`

**Explanation:**  
Found in the Groups section.

---

### Q2: Which sub-technique of theirs concerns Office 365 users?

`Cloud Accounts`

**Explanation:**  
It abuses cloud identities.

---

### Q3: What tool is linked to the group and that sub-technique?

`Ruler`

**Explanation:**  
Listed in ATT&CK.

---

### Q4: Which mitigation advises removing inactive or unused accounts?

`User Account Management`

**Explanation:**  
Fewer accounts, smaller attack surface.

---

### Q5: Which Detection Strategy ID detects abused cloud accounts?

`DET0546`

**Explanation:**  
From the sub-technique's detection section.

---

### Insight

> Start from who targets your sector, then check your coverage

---

## Task 5: Cyber Analytics Repository (CAR)

**Room Objective:**  
Use ready made analytics.

---

- Analytics built around ATT&CK, with pseudocode and tool queries (Splunk, EQL, LogPoint)
- Some include unit tests
- Example: CAR-2020-09-001, Scheduled Task file access

---

### Q1: Which tactic is associated with CAR-2019-07-001?

`Defense Evasion`

**Explanation:**  
Listed on the analytic page.

---

### Q2: What is the analytic type of Access Permission Modification?

`Situational Awareness`

**Explanation:**  
Shown in the analytic's details.

---

## Task 6: MITRE D3FEND

**Room Objective:**  
Map defensive techniques.

---

D3FEND (Detection, Denial, and Disruption Framework Empowering Network Defense) has seven tactics, with techniques linked to digital artifacts and ATT&CK. Example: Credential Rotation (D3-CRO).

---

### Q1: Which User Behavior Analysis sub-technique analyses logon geolocation?

`User Geolocation Logon Pattern Analysis`

**Explanation:**  
It looks for unusual login locations.

---

### Q2: Which digital artifact does it rely on?

`Network Traffic`

**Explanation:**  
Listed in the D3FEND entry.

---

## Task 7: Other MITRE Projects

**Room Objective:**  
Know the related tools.

---

| Project | Purpose |
|--------|--------|
| Adversary Emulation Library | Step by step emulation plans |
| Caldera | Automated emulation |
| AADAPT | Digital asset and blockchain threats |
| ATLAS | Threats to AI systems |

---

### Q1: Which ID is Scrape Blockchain Data in AADAPT?

`ADT3025`

**Explanation:**  
From the AADAPT matrix.

---

### Q2: Which tactic does LLM Prompt Obfuscation belong to in ATLAS?

`Defense Evasion`

**Explanation:**  
From the ATLAS matrix.

---

## Task 8: Conclusion

- Shared language helps teams compare incidents and improve detections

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

- Adding technique IDs to notes helps the next analyst
- Group profiles suggest what to hunt for next
