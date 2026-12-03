# TryHackMe Room: Intro to IR and IM

**Path:** Security Engineer  
**Module Type:** Concept (Incident Response and Management)  
**Difficulty:** Beginner  
**Status:** Completed  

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

**Explanation:**  
The whole SOC focuses on a CSIRT incident.

---

### Q2: At what level (number only) of an incident would it be classified as a cyber crisis?

`4`

**Explanation:**  
Level 4 invokes the Crisis Management Team.

---

### Q3: Which component (IR or IM) answers "How do we respond to what happened?"

`IM`

**Explanation:**  
Incident Management handles the response decisions.

---

### Q4: Which component (IR or IM) answers "What happened?"

`IR`

**Explanation:**  
Incident Response investigates the technical facts.

---

### Insight

> Both run at the same time and need each other

---

### Common Struggles

- Treating them as one role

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

**Explanation:**  
Shown after completing the static site exercise.

---

### Insight

> Decide roles before the incident

---

### Common Struggles

- Everyone investigating and nobody communicating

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

**Explanation:**  
Shown after completing the exercise.

---

### Insight

> Preparation decides how the rest goes

---

### Common Struggles

- Skipping lessons learned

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

**Explanation:**  
Shown after completing the exercise.

---

### Insight

> Discussing an action is not the same as someone being responsible for doing it

---

### Common Struggles

- Treating IR and IM as one job rather than two complementary skill sets
- Escalating to the wrong level too early or too late
- Over-alerting until real alerts are ignored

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

- Escalation level should be reassessed as new facts arrive, not fixed at the first guess
- Every discussed action needs a named owner and a deadline
- Isolated, offline backups are the real defence against ransomware reaching recovery copies
