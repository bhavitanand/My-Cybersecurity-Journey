<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-01-forensics-and-ir-incident-response-fundamentals.svg" alt="Incident Response Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Incident Response Fundamentals

**Path:** Stand-alone room (Incident Response)  
**Module Type:** Theory with a simulated response lab  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/incidentresponsefundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/incidentresponsefundamentals-1785241445975.png" width="110" alt="Incident Response Fundamentals room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/incidentresponsefundamentals"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

The room follows an event from raw log to declared incident and then through the response lifecycle. It covers alerts and their true or false positive verdicts, the common incident types, the SANS and NIST frameworks, detection tooling, playbooks and runbooks, and finishes with a phishing incident handled in a simulator.

The chain to remember:

> **Events produce alerts, analysis turns some alerts into incidents, severity decides which comes first.**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Why response needs planning | ✔ |
| 2 | What are Incidents? | Events, alerts, verdicts, severity | ✔ |
| 3 | Types of Incidents | Five common categories | ✔ |
| 4 | Incident Response Process | SANS, NIST, IR plan | ✔ |
| 5 | Incident Response Techniques | SIEM, AV, EDR, playbooks | ✔ |
| 6 | Lab Work | Phishing incident simulation | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Events, alerts and incidents
- True positives and false positives
- Severity levels and prioritisation
- Malware infection, security breach, data leak, insider attack, denial of service
- PICERL and the NIST four phases
- Incident Response Plan, playbooks and runbooks

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Event")
        n1("Alert")
        n2("True positive")
        n0 --> n1
        n1 --> n2
    end
    subgraph r1[" "]
        direction LR
        n3("Incident")
        n4("Severity")
        n5("Response")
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
  root((Incident Response Fundamentals))
    Introduction
      Why response needs planning
    What are Incidents?
      Events, alerts, verdicts, severity
    Types of Incidents
      Five common categories
    Incident Response Process
      SANS, NIST, IR plan
    Incident Response Techniques
      SIEM, AV, EDR, playbooks
    Lab Work
      Phishing incident simulation
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction to Incident Response

**Room Objective:**  
See why proactive controls are not enough.

---

### Key Learning

The room compares it to home security: guards and cameras are proactive, but you also need to know what to do once someone gets in. Incident Response covers an incident from start to end, including preparation, handling and limiting the impact.

---

### Q1: Proceed to the next task

No answer needed.

---

### Insight

> [!TIP]
> Response capability is built before it is needed; it cannot be bought during the incident.

---

### Common Struggles

> [!WARNING]
> - Equating incident response with only the firefighting part

---

## Task 2: What are Incidents?

**Room Objective:**  
Distinguish events, alerts and incidents.

---

### Key Learning

- Every process, interactive or background, generates events that are recorded as logs
- Security tools ingest the logs and raise an **alert** when events look harmful
- The team analyses the alert and gives a verdict

| Verdict | Meaning | Room example |
|---------|---------|--------------|
| False positive | Looked harmful, was not | Large outbound transfer that turned out to be a cloud backup |
| True positive | Really harmful | Phishing email aimed at compromising a user |

True positives are treated as **incidents** and given a severity (low, medium, high, critical) according to impact. When several arrive together, critical goes first, then high, and so on.

---

### Q1: What is triggered after an event or group of events points at harmful activity?

Alert

### Q2: If a solution correctly identifies harmful activity, what type of alert is it?

True positive

### Q3: A fire alarm triggered by cooking smoke: true or false positive?

False positive

> [!NOTE]
> **Explanation:** The detector fired, but there was no fire.

---

### Insight

> [!TIP]
> The tool does the noticing; the verdict is still a human judgement that needs context, as the backup example shows.

---

### Common Struggles

> [!WARNING]
> - Closing an alert as false positive without recording why
> - Ranking incidents by arrival order rather than impact

---

## Task 3: Types of Incidents

**Room Objective:**  
Classify an incident, since the type drives the response.

---

### Key Learning

| Type | Description |
|------|-------------|
| Malware infection | Malicious programs damaging a system, network or application, usually via files. The most common type |
| Security breach | Unauthorised access to confidential data |
| Data leak | Confidential information exposed to unauthorised parties; can be accidental, such as a misconfiguration |
| Insider attack | Deliberate harm from within, with the advantage of existing access |
| Denial of Service | Flooding with false requests until resources are exhausted and real users are shut out |

These can occur alone or together. Their severity cannot be compared in the abstract: a data leak may barely matter to one company while a DoS against another's main website is a serious loss.

---

### Q1: A system was compromised after downloading an email attachment. What type of incident?

Malware infection

### Q2: What type of incident aims to disrupt availability?

Denial of Service

> [!NOTE]
> **Explanation:** Availability is the pillar a DoS targets.

---

### Insight

> [!TIP]
> Severity is a business judgement as much as a technical one.

---

### Common Struggles

> [!WARNING]
> - Treating "breach" and "leak" as synonyms; a leak need not involve an attacker at all

---

## Task 4: Incident Response Process

**Room Objective:**  
Follow a structured framework.

---

### Key Learning

| SANS phase | Meaning | Example |
|------------|---------|---------|
| Preparation | Teams, plan and tooling in place | Phishing awareness training |
| Identification | Looking for abnormal behaviour | Large data transfer traced to a downloaded malicious file |
| Containment | Minimising impact | Isolating the host, disabling accounts |
| Eradication | Removing the threat | Deep malware scan and removal |
| Recovery | Restoring and testing systems | Reconfiguring the host, restoring from backup |
| Lessons Learned | Documenting gaps | Post-incident review of root cause |

NIST has four phases: Preparation; Detection and Analysis; Containment, Eradication and Recovery; Post-Incident Activity.

An **Incident Response Plan** is the formal, senior-management-approved document covering what happens before, during and after an incident. It includes:

- Roles and responsibilities
- Response methodology
- Communication plan, including law enforcement
- Escalation path

---

### Q1: The team disables a machine's internet connection. Which SANS phase?

Containment

### Q2: Which NIST phase corresponds with Lessons Learned?

Post-Incident Activity

> [!NOTE]
> **Explanation:** Cutting the connection limits damage without yet removing anything.

---

### Insight

> [!TIP]
> Management approval matters: during an incident the plan is what authorises disruptive actions.

---

### Common Struggles

> [!WARNING]
> - Having no agreed escalation path until one is urgently needed

---

## Task 5: Incident Response Techniques

**Room Objective:**  
Know the tooling and the documents that guide action.

---

### Key Learning

| Solution | Role |
|----------|------|
| SIEM | Centralises logs and correlates them to find incidents |
| Antivirus | Detects known malicious programs through scanning |
| EDR | Runs on endpoints, catches more advanced threats, can contain and eradicate |

**Playbooks** are comprehensive guidelines for responding to a type of incident. For phishing: notify stakeholders, analyse header and body, examine attachments, find who opened them, isolate infected systems, block the sender.

**Runbooks** are the detailed step-by-step execution of particular actions, which can differ with the resources available.

---

### Q1: Step-by-step comprehensive guidelines for incident response are known as?

Playbooks

> [!NOTE]
> **Explanation:** This is the room's wording; runbooks are the finer-grained execution steps inside them.

---

### Insight

> [!TIP]
> A playbook answers "what do we do for this kind of incident"; a runbook answers "how exactly is this step carried out here".

---

### Common Struggles

> [!WARNING]
> - Mixing up the two terms
> - Playbooks that are never exercised and drift out of date

---

## Task 6: Lab Work Incident Response

**Room Objective:**  
Respond to a phishing campaign that hit several hosts.

---

### Key Learning

- First scope the incident: which hosts received the same file
- Distinguish hosts that only downloaded it from hosts that executed it
- Apply the appropriate action to each and review the infected host's timeline

---

### Q1: What was the name of the malicious email sender?

Jeff Johnson

### Q2: What was the threat vector?

Email attachment

### Q3: How many devices downloaded the attachment?

3

### Q4: How many devices executed the file?

1

### Q5: What is the flag at the end of the exercise?

THM{My_First_Incident_Response}

> [!NOTE]
> **Explanation:** Three devices were exposed but only one ran the file, so the three need different handling.

---

### Insight

> [!TIP]
> Downloaded and executed are very different states. Treating them the same either wastes effort or misses a compromised machine.

---

### Common Struggles

> [!WARNING]
> - Stopping at the first affected host
> - Not checking who else received the email

---

## Task 7: Conclusion

**Room Objective:**  
Recap.

---

### Key Learning

Incident definition and severity, incident types, SANS and NIST, tooling and playbooks, and a hands-on case.

---

### Q1: Complete the room

No answer needed.

---

# Tools / Technologies Introduced

- SIEM, Antivirus, EDR
- Incident Response Plan, playbooks, runbooks

---

# Cheat Sheet

| Step in a phishing incident | Action |
|-----------------------------|--------|
| 1 | Notify stakeholders |
| 2 | Analyse header and body |
| 3 | Examine attachments |
| 4 | Find who received, downloaded and executed |
| 5 | Isolate infected systems |
| 6 | Block the sender and document |

---

# Reflection

The lab made scoping concrete: the same email produced different levels of exposure across hosts.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Always pivot from one alert to every recipient of the same file hash or sender
> - Record verdict reasoning so the next analyst can check it
> - Feed lessons learned back into detections and playbooks
