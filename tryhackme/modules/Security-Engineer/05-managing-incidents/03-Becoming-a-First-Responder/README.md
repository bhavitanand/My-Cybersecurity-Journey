<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-05-managing-incidents-03-becoming-a-first-responder.svg" alt="Becoming a First Responder banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Becoming a First Responder

**Path:** Security Engineer  
**Module Type:** Concept (Evidence, Escalation, Containment)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/becomingafirstresponder"><img src="https://cdn-images.tryhackme.com/room-icons/50af11745cfcedd8e37ab1cf1e1cb6b2.svg" width="110" alt="Becoming a First Responder room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/becomingafirstresponder"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Info-3b82f6?style=for-the-badge" alt="Difficulty: Info">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers what to do in the first minutes of discovering an incident, **before** the blue team takes over.

It covers:

- Order of volatility and chain of custody
- Playbooks and call trees
- Containment methods
- Business Continuity Plan and its metrics
- Documentation and handover

> Preserve first, isolate carefully, document everything

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Preservation of Evidence | Order of volatility | ✔ |
| 3 | Alerting the Relevant Stakeholders | Playbooks, call trees | ✔ |
| 4 | Isolation of the Incident | Containment methods | ✔ |
| 5 | Business Continuity Plan | BCP vs DRP, metrics | ✔ |
| 6 | Documentation of Actions | Templates | ✔ |
| 7 | Handing Over | Final step | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Order of volatility
- Never trust the compromised host's own tools
- Containment before eradication or recovery
- BCP bypasses normal change control

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Memory")
    n1("Network state")
    n2("Running processes")
    n3("Disk")
    n4("Backups")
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
  root((Becoming a First Responder))
    Introduction
      Objectives
    Preservation of Evidence
      Order of volatility
    Alerting the Relevant Stakeholders
      Playbooks, call trees
    Isolation of the Incident
      Containment methods
    Business Continuity Plan
      BCP vs DRP, metrics
    Documentation of Actions
      Templates
    Handing Over
      Final step
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Preservation of Evidence

**Room Objective:**  
Capture evidence in the right order, and keep its chain of custody.

---

### Key Learning

- Collect the most volatile evidence first
- Chain of custody records every handover

---

Never power off the host: it destroys volatile evidence and can tip off the attacker.

| Order | Evidence |
|-------|----------|
| 1 | Registers and cache |
| 2 | Routing table, ARP cache, process table, kernel stats, memory |
| 3 | Temporary file systems |
| 4 | Disk |
| 5 | Remote logging and monitoring |
| 6 | Physical configuration and network topology |
| 7 | Archival media |

Don't trust programs already on the host, and don't run anything that changes file access times. **Chain of custody** documents that evidence was collected and handled without tampering, which is required for it to be usable later.

---

### Q1: What priority order for preservation (number only) is given for the Disk?

`4`

> [!NOTE]
> **Explanation:**  
> Less volatile than memory, more volatile than remote logs.

---

### Q2: What priority order for preservation (number only) is given for Archival Media?

`7`

> [!NOTE]
> **Explanation:**  
> The least volatile, so captured last.

---

### Q3: What priority order for preservation (number only) is given for the Register and Cache?

`1`

> [!NOTE]
> **Explanation:**  
> The most volatile evidence on the host.

---

### Q4: What is the term used to describe ensuring that evidence can be used in legal proceedings?

`Chain of Custody`

> [!NOTE]
> **Explanation:**  
> It proves the evidence was not tampered with.

---

### Insight

> [!TIP]
> Evidence handled badly may be useless later

---

### Common Struggles

> [!WARNING]
> - Rebooting before capturing memory

---

## Task 3: Alerting the Relevant Stakeholders

**Room Objective:**  
Escalate using playbooks and call trees.

---

### Key Learning

- Playbooks and call trees say who to tell
- Notify by agreed order and channel
- Share facts, not guesses

---

A **playbook** gives predefined, repeatable steps for a known incident type. A **call tree** defines who informs whom, with backups if someone is unavailable. As a first responder, your job is to raise the alarm correctly, not to run the whole response.

---

**Playbooks** give predefined, repeatable steps for a type of incident and link to each other: a phishing playbook hands over to account compromise when credentials are taken. A security engineer may need one for how their own division raises incidents. Alerting can run through a ticketing system that escalates by severity, or a **call tree** that states who informs whom.

---

### Q1: What is the term that describes a defined process that the blue team follows during an incident?

`Playbook`

> [!NOTE]
> **Explanation:**  
> It makes the response repeatable.

---

### Q2: What is the term that describes the structure used to inform all the relevant parties about the incident?

`Call Tree`

> [!NOTE]
> **Explanation:**  
> It defines who contacts whom.

---

### Insight

> [!TIP]
> Having contacts ready saves the first hour

---

### Common Struggles

> [!WARNING]
> - Alerting too late for fear of being wrong

---

## Task 4: Isolation of the Incident

**Room Objective:**  
Contain before eradicating or recovering.

---

### Key Learning

- Isolation can be virtual or physical
- Virtual isolation uses network controls, physical removes the cable
- Choose with evidence and business impact in mind

---

| Method | How |
|--------|-----|
| Network segmentation | Move the host to a different network segment |
| Physical isolation | Confiscate the device entirely |
| Virtual isolation | EDR restricts what the host can reach |

Sometimes rate-limiting rather than full isolation buys time to investigate without tipping off the attacker.

---

Containment, eradication and recovery are grouped by NIST but happen **in that order**. Eradicating before access is cut off means doing it again. First responders rarely contain without the blue team's input.

| Method | Idea |
|-------|------|
| Network segmentation | Move the host to a segment where it cannot spread |
| Physical isolation | Collect the machine and remove it from users and network |

---

### Q1: What containment method can be performed remotely using the EDR?

`Virtual Isolation`

> [!NOTE]
> **Explanation:**  
> Software restricts the host's communication.

---

### Q2: What containment method requires the blue team to collect the infected host?

`Physical Isolation`

> [!NOTE]
> **Explanation:**  
> The device itself is confiscated.

---

### Q3: What containment method aims to ensure that the infected host cannot communicate with other hosts?

`Network Segmentation`

> [!NOTE]
> **Explanation:**  
> It separates the host at the network level.

---

### Insight

> [!TIP]
> Contain without destroying evidence

---

### Common Struggles

> [!WARNING]
> - Powering off as the first reaction

---

## Task 5: Business Continuity Plan

**Room Objective:**  
Invoke the BCP after containment, and know its metrics.

---

### Key Learning

- Continuity and recovery plans keep the business going
- Continuity keeps operations going
- Disaster recovery restores systems and data

---

A **BCP** lets select senior staff bypass normal change control to recover faster; it is broader than a **DRP**, which focuses on technical recovery and usually sits inside the BCP.

| Metric | Meaning |
|--------|---------|
| Recovery Point Objective | Acceptable data loss, in time |
| Recovery Time Objective | Time to recover hardware |
| Work Recovery Time | Time to recover software and data |
| Maximum Tolerable Downtime | RTO + WRT must not exceed this |
| Mean Time Between Failures | Average time between incidents |
| Mean Time To Repair | Average time to recover |

---

A **Business Continuity Plan** restores business as usual. Invoking it, which only certain senior managers can do, allows normal change processes to be bypassed, and it should follow containment.

| | BCP | DRP |
|-|-----|-----|
| Scope | The whole business, including communication | Technical recovery |
| Relationship | Contains the DRP | Part of the BCP |

Writing one starts with a **Business Impact Analysis** of the worst case for the organisation and its customers.

---

### Q1: What does BCP stand for?

`Business Continuity Plan`

> [!NOTE]
> **Explanation:**  
> The broader recovery plan.

---

### Q2: What does DRP stand for?

`Disaster Recovery Plan`

> [!NOTE]
> **Explanation:**  
> The technical recovery plan, usually part of the BCP.

---

### Q3: What BCP metric describes the amount of time required to recover the hardware of our system?

`Recovery Time Objective`

> [!NOTE]
> **Explanation:**  
> RTO covers hardware recovery time.

---

### Q4: What BCP metric describes the average amount of time required to recover our system?

`Mean Time to Repair`

> [!NOTE]
> **Explanation:**  
> An average recovery time across incidents.

---

### Insight

> [!TIP]
> Continuity is about the service, recovery about the systems

---

### Common Struggles

> [!WARNING]
> - Mixing up the two plans

---

## Task 6: Documentation of Actions

**Room Objective:**  
Record every action with enough detail to retrace it.

---

### Key Learning

- Record actions with times in **UTC**
- UTC avoids time zone confusion
- Record who did what and why

---

A good template records: time requested, description, reasoning, who approved it, who performed it, time performed, and the observed effect. Recording both request and performance time stops actions being assumed done when they were only discussed.

---

Record for each action: time requested (UTC), the action, the reason, who approved it, who is responsible, when it was performed and what changed. Naming an owner matters because actions are often discussed and never done. A template prepared in advance saves time.

---

### Q1: What time format should be used in our incident notes to ensure that all times match?

`UTC`

> [!NOTE]
> **Explanation:**  
> A single time zone keeps timelines consistent across sources.

---

### Insight

> [!TIP]
> Notes written at the time beat memory

---

### Common Struggles

> [!WARNING]
> - Reconstructing the timeline afterwards from recall

---

## Task 7: Handing Over

**Room Objective:**  
Complete the handover to the blue team.

---

### Key Learning

- A clear handover keeps momentum
- Summarise state, actions taken and open questions
- Evidence custody must be handed over too

---

A static-site exercise that puts the first responder steps into practice end to end.

---

The last duty is an accurate handover, with everything written down, and then staying available to support the blue team.

---

### Q1: What is the value of the flag you receive after responding to the incident?

`THM{I.am.ready.to.become.a.first.responder}`

> [!NOTE]
> **Explanation:**  
> Shown after completing the exercise.

---

### Insight

> [!TIP]
> Powering off a compromised host destroys exactly the evidence you need and can alert the attacker at the same moment

---

### Common Struggles

> [!WARNING]
> - Reaching for the power switch out of instinct
> - Using the host's own tools to collect evidence
> - Discussing containment without a documented order of actions

---

# Tools / Technologies Introduced

- EDR (for virtual isolation)
- Documentation templates, call trees

---

# First Responder Cheat Sheet

| Step | Action |
|------|--------|
| First | Preserve, don't power off |
| Second | Alert via playbook/call tree |
| Third | Contain |
| Fourth | Invoke BCP if needed |
| Always | Document in UTC |

---

# Reflection

The order-of-volatility list turned "preserve evidence" into a concrete checklist I can follow under pressure.

> **Preserve → Alert → Contain → Recover → Document**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - A still-running host, left online but isolated, keeps far more evidence than a powered-off one
> - Call trees should be tested before they are needed, not during the incident
> - Documentation gaps are themselves a finding worth raising afterward
