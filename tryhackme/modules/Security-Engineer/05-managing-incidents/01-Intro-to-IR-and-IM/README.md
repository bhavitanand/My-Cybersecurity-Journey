<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-05-managing-incidents-01-intro-to-ir-and-im.svg" alt="Intro to IR and IM banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Intro to IR and IM

**Path:** Security Engineer  
**Module Type:** Concept (Incident Response and Management)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introtoirandim"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735575356329" width="110" alt="Intro to IR and IM room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/introtoirandim"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room separates **Incident Response** (what happened) from **Incident Management** (how we respond), and introduces the levels, roles and common pitfalls.

It covers:

- From event to alert to incident
- IR versus IM
- Four incident levels
- Roles and the four-phase NIST lifecycle
- Common pitfalls

> Not every alert is an incident, and not every incident needs the same team

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | What is Incident Response and Management | Definitions and levels | ✔ |
| 3 | The Different Roles During an Incident | Who does what | ✔ |
| 4 | The Process of Incident Management | NIST lifecycle | ✔ |
| 5 | Common Pitfalls During an Incident | What goes wrong | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Event, alert, incident
- IR answers what happened, IM answers how we respond
- Four incident levels
- Containment before eradication before recovery

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Event")
        n1("Alert")
        n2("Incident")
        n0 --> n1
        n1 --> n2
    end
    subgraph r1[" "]
        direction LR
        n3("Contain")
        n4("Eradicate")
        n5("Recover")
        n3 --> n4
        n4 --> n5
    end
    r0 --> r1
    style r0 fill:transparent,stroke:transparent
    style r1 fill:transparent,stroke:transparent
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c3
    class n4 c4
    class n5 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Intro to IR and IM))
    Introduction
      Objectives
    What is Incident Response and Management
      Definitions and levels
    The Different Roles During an Incident
      Who does what
    The Process of Incident Management
      NIST lifecycle
    Common Pitfalls During an Incident
      What goes wrong
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: What is Incident Response and Management

**Room Objective:**  
Follow an event from the SOC to an incident, and compare IR with IM.

---

### Key Learning

- **IR** is the technical response, **IM** runs the whole process
- IR asks what happened and how to stop it
- IM coordinates people, communication and priorities

---

The SOC monitors events; an anomaly becomes an **alert**, and a serious alert becomes an **incident** once impact is still uncertain and questions remain unanswered.

| | Question | Covers |
|---|---------|--------|
| Incident Response | What happened? | EDR/AV, network and SIEM alerts, digital forensics |
| Incident Management | How do we respond? | Triage, playbooks, containment/eradication/recovery decisions, communication, documentation, closure |

| Level | Name | Example (phishing email) |
|-------|------|---------------------------|
| 1 | SOC Incident | One isolated email, block the sender |
| 2 | CERT Incident | Several users received it, investigating |
| 3 | CSIRT Incident | Malware confirmed, users interacted, SOC on high alert |
| 4 | CMT Incident | Full crisis, "nuclear" actions such as taking the organisation offline |

---

### Q1: At what level (number only) of an incident would the SOC be placed at high alert to deal with an incident?

`3`

> [!NOTE]
> **Explanation:**  
> The whole SOC focuses on a CSIRT incident.

---

### Q2: At what level (number only) of an incident would it be classified as a cyber crisis?

`4`

> [!NOTE]
> **Explanation:**  
> Level 4 invokes the Crisis Management Team.

---

### Q3: Which component (IR or IM) answers "How do we respond to what happened?"

`IM`

> [!NOTE]
> **Explanation:**  
> Incident Management handles the response decisions.

---

### Q4: Which component (IR or IM) answers "What happened?"

`IR`

> [!NOTE]
> **Explanation:**  
> Incident Response investigates the technical facts.

---

### Insight

> [!TIP]
> Both run at the same time and need each other

---

### Common Struggles

> [!WARNING]
> - Treating them as one role

---

## Task 3: The Different Roles During an Incident

**Room Objective:**  
Match roles to their responsibilities.

---

### Key Learning

- Defined roles stop people duplicating or missing work
- Roles include a manager, technical lead and communications
- Clear ownership avoids duplicate work

---

| Role | Focus |
|------|-------|
| SOC Analyst | Handles events and alerts |
| SOC Lead | Divides tasks, escalates to incident |
| Forensic / Malware Analyst | Investigates artefacts, uncovers IoCs |
| Threat Hunter | Builds new detections from patterns |
| First Responder | The non-SOC person who discovers it first |
| Security Engineer / ISO | Subject matter expert for their system or division |
| Incident Manager | Runs the management process and documentation |
| Subject Matter Expert | Brought in for specific systems, such as Active Directory |
| Crisis Manager / Executive | Leads or sits on the Crisis Management Team |

---

| Role | Part in an incident |
|------|---------------------|
| SOC analyst | Handles events and alerts, usually among the first involved |
| SOC lead | Divides tasks and decides whether an alert becomes an incident |
| Forensic analyst | Works out what happened from artefacts such as memory and disk |
| Malware analyst | Studies how the malware works and extracts indicators of compromise |
| Threat hunter | Looks for undetected threats and turns findings into alert rules |
| First responder | Whoever discovers it, often outside the SOC |

---

### Q1: What is the value of the flag you receive after matching the roles and responsibilities?

`THM{Roles.and.Responsibilities.of.IR.and.IM}`

> [!NOTE]
> **Explanation:**  
> Shown after completing the static site exercise.

---

### Insight

> [!TIP]
> Decide roles before the incident

---

### Common Struggles

> [!WARNING]
> - Everyone investigating and nobody communicating

---

## Task 4: The Process of Incident Management

**Room Objective:**  
Follow the NIST SP 800-61 four-phase lifecycle.

---

### Key Learning

- Prepare, detect, respond, recover, learn
- Containment and eradication come before recovery
- Lessons learned improve preparation

---

1. **Preparation:** stakeholders, call trees, playbooks, tabletop exercises, threat hunting
2. **Detection and Analysis:** triage, review alerts, forensic investigation, malware analysis
3. **Containment, Eradication and Recovery:** in that strict order, or the threat actor persists; cyclic as understanding improves
4. **Post-Incident Activity:** lessons learned, process improvement

NIST withdrew Revision 2 (used here) in April 2025 in favour of Revision 3, aligned with the CSF 2.0.

---

The room uses the four phases of **NIST SP 800-61 Revision 2**: Preparation; Detection and Analysis; Containment, Eradication and Recovery; Post Incident Activity. It notes that NIST withdrew Revision 2 in April 2025 and that Revision 3, aligned with CSF 2.0, is current.

Preparation covers documenting stakeholders and call trees, keeping playbooks current, running tabletop exercises and war games and hunting continuously to build detections. Under stress people forget steps, so the work is done beforehand. Triage, deciding severity, sits inside detection and analysis.

---

### Q1: What is the value of the flag you receive after correctly matching the steps of the incident management process?

`THM{Preparation.is.Key.for.Incident.Management}`

> [!NOTE]
> **Explanation:**  
> Shown after completing the exercise.

---

### Insight

> [!TIP]
> Preparation decides how the rest goes

---

### Common Struggles

> [!WARNING]
> - Skipping lessons learned

---

## Task 5: Common Pitfalls During an Incident

**Room Objective:**  
Recognise what commonly goes wrong.

---

### Key Learning

- Common failures are about people and process
- Poor communication and unclear ownership recur
- Closing early invites reinfection

---

- **Insufficient hardening:** skipped post-deployment cleanup increases incidents
- **Insufficient logging:** cost cutting on log ingestion leaves the team blind
- **Insufficient or over-alerting:** too little misses things, too much causes "cry wolf" fatigue
- **Insufficient scope determination:** under- or over-estimating leads to ineffective action or needless disruption
- **Insufficient accountability:** actions discussed but nobody assigned to actually do them
- **Insufficient backups:** no isolated, offline backup means ransomware can reach the recovery copy too

---

- **Insufficient hardening:** settings loosened to get something running are never put back. Shifting hardening into development helps
- **Insufficient logging:** without data the blue team is flying blind. SIEM pricing by volume tempts organisations to ingest less, so choose sources deliberately

---

### Q1: What is the value of the flag you receive when you overcome the common pitfalls of a cyber incident?

`THM{Avoiding.the.Common.IM.Mistakes}`

> [!NOTE]
> **Explanation:**  
> Shown after completing the exercise.

---

### Insight

> [!TIP]
> Discussing an action is not the same as someone being responsible for doing it

---

### Common Struggles

> [!WARNING]
> - Treating IR and IM as one job rather than two complementary skill sets
> - Escalating to the wrong level too early or too late
> - Over-alerting until real alerts are ignored

---

# Tools / Technologies Introduced

- SIEM, EDR/AV, network taps
- Playbooks, call trees

---

# IR/IM Cheat Sheet

| Question | Owner |
|----------|-------|
| What happened? | Incident Response |
| How do we respond? | Incident Management |
| Order of IM's middle phase | Contain → Eradicate → Recover |

---

# Reflection

Separating "what happened" from "how do we respond" clarified why both technical and management skills matter equally.

> **Detect → Triage → Contain → Eradicate → Recover → Learn**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Escalation level should be reassessed as new facts arrive, not fixed at the first guess
> - Every discussed action needs a named owner and a deadline
> - Isolated, offline backups are the real defence against ransomware reaching recovery copies
