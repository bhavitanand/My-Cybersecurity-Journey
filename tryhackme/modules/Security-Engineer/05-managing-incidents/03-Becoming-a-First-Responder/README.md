# TryHackMe Room: Becoming a First Responder

**Path:** Security Engineer  
**Module Type:** Concept (Evidence, Escalation, Containment)  
**Difficulty:** Beginner  
**Status:** Completed  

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

**Explanation:**  
Less volatile than memory, more volatile than remote logs.

---

### Q2: What priority order for preservation (number only) is given for Archival Media?

`7`

**Explanation:**  
The least volatile, so captured last.

---

### Q3: What priority order for preservation (number only) is given for the Register and Cache?

`1`

**Explanation:**  
The most volatile evidence on the host.

---

### Q4: What is the term used to describe ensuring that evidence can be used in legal proceedings?

`Chain of Custody`

**Explanation:**  
It proves the evidence was not tampered with.

---

### Insight

> Evidence handled badly may be useless later

---

### Common Struggles

- Rebooting before capturing memory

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

**Explanation:**  
It makes the response repeatable.

---

### Q2: What is the term that describes the structure used to inform all the relevant parties about the incident?

`Call Tree`

**Explanation:**  
It defines who contacts whom.

---

### Insight

> Having contacts ready saves the first hour

---

### Common Struggles

- Alerting too late for fear of being wrong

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

**Explanation:**  
Software restricts the host's communication.

---

### Q2: What containment method requires the blue team to collect the infected host?

`Physical Isolation`

**Explanation:**  
The device itself is confiscated.

---

### Q3: What containment method aims to ensure that the infected host cannot communicate with other hosts?

`Network Segmentation`

**Explanation:**  
It separates the host at the network level.

---

### Insight

> Contain without destroying evidence

---

### Common Struggles

- Powering off as the first reaction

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

**Explanation:**  
The broader recovery plan.

---

### Q2: What does DRP stand for?

`Disaster Recovery Plan`

**Explanation:**  
The technical recovery plan, usually part of the BCP.

---

### Q3: What BCP metric describes the amount of time required to recover the hardware of our system?

`Recovery Time Objective`

**Explanation:**  
RTO covers hardware recovery time.

---

### Q4: What BCP metric describes the average amount of time required to recover our system?

`Mean Time to Repair`

**Explanation:**  
An average recovery time across incidents.

---

### Insight

> Continuity is about the service, recovery about the systems

---

### Common Struggles

- Mixing up the two plans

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

**Explanation:**  
A single time zone keeps timelines consistent across sources.

---

### Insight

> Notes written at the time beat memory

---

### Common Struggles

- Reconstructing the timeline afterwards from recall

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

**Explanation:**  
Shown after completing the exercise.

---

### Insight

> Powering off a compromised host destroys exactly the evidence you need and can alert the attacker at the same moment

---

### Common Struggles

- Reaching for the power switch out of instinct
- Using the host's own tools to collect evidence
- Discussing containment without a documented order of actions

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

- A still-running host, left online but isolated, keeps far more evidence than a powered-off one
- Call trees should be tested before they are needed, not during the incident
- Documentation gaps are themselves a finding worth raising afterward
