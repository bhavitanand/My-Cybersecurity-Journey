<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-01-forensics-and-ir-ir-preparation.svg" alt="Preparation (Incident Response) banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Preparation (Incident Response)

**Path:** Stand-alone room (first room of the Nexus Financial IR chain)  
**Module Type:** Theory with a document review lab  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/irpreparation"><img src="https://cdn-images.tryhackme.com/room-icons/6645aa8c024f7893371eb7ac-1781000889976" width="110" alt="Preparation room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/irpreparation"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

The first of four rooms that follow one incident at Nexus Financial (Preparation, Detection and Analysis, Response and Recovery, Post-Incident Activity). This one looks at the organisation before the attack: what an IR capability needs in people, processes and technology, how NIST SP 800-61r2 structures the work, why logging without detection is not enough, and which gaps in Nexus Financial's own documents set up the later breach.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | The four-room storyline | ✔ |
| 2 | What Is Incident Response | Events, alerts, incidents, triggers | ✔ |
| 3 | IR Frameworks | NIST SP 800-61 | ✔ |
| 4 | People, Processes, Technology | CSIRT, documents, tooling | ✔ |
| 5 | Visibility, Logging, Detection | Log types, sources, detection gaps | ✔ |
| 6 | Practical | Reviewing preparation documents | ✔ |
| 7 | Conclusion | Consequences of the gaps | ✔ |

---

# Key Concepts Covered (Module-Level)

- Event versus alert versus incident
- The IR process starts at incident declaration
- NIST's four phases as a cycle
- CSIRT roles and least-privilege access
- IR plan, communication plan, playbooks, custody records, asset inventory
- Visibility versus detection

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Preparation")
    n1("Detection and analysis")
    n2("Containment, eradication, recovery")
    n3("Post-incident review")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n0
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
  root((Preparation Incident Response))
    Introduction
      The four-room storyline
    What Is Incident Response
      Events, alerts, incidents, triggers
    IR Frameworks
      NIST SP 800-61
    People, Processes, Technology
      CSIRT, documents, tooling
    Visibility, Logging, Detection
      Log types, sources, detection gaps
    Practical
      Reviewing preparation documents
    Conclusion
      Consequences of the gaps
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand where Preparation sits in the module.

### Key Learning

Preparation is the base of the response capability: without people, processes and technology in place, even a skilled analyst will struggle.

### Q1: I am ready to start

No answer needed.

### Insight

> [!TIP]
> The storyline makes preparation concrete: each gap found here has a consequence later.

### Common Struggles

> [!WARNING]
> - Treating preparation as paperwork with no operational effect

---

## Task 2: What Is Incident Response

**Room Objective:**  
Define the terms that decide when response begins.

### Key Learning

| Term | Definition |
|------|------------|
| Event | Any observable occurrence (login, email delivery, file open). Mostly normal |
| Alert | A tool's notification that something may need attention |
| Incident | A confirmed violation of security policy or practice with negative impact |

Everything before incident declaration is **alert triage**; everything after is **incident response**.

Triggers are not only SIEM alerts: an analyst escalation, a user report, an EDR detection, a third party or law enforcement, or an intelligence feed naming your infrastructure. At Nexus, SOC engineers build detections, analysts triage, and a compliance team takes external reports.

### Q1: What is declared after a threat is confirmed?

Incident

### Q2: What must be completed on an alert before the IR process can formally begin?

Alert triage

> [!NOTE]
> **Explanation:** Triage is what turns suspicion into confirmation.

### Insight

> [!TIP]
> If only automated alerts are watched, incidents first reported by a user or an outside party are missed.

### Common Struggles

> [!WARNING]
> - Using "alert" and "incident" interchangeably in tickets

---

## Task 3: IR Frameworks

**Room Objective:**  
See why a framework exists and what NIST's looks like.

### Key Learning

A framework gives a repeatable process so structural decisions are not made under pressure, and a shared language for internal teams, legal and law enforcement.

| NIST SP 800-61r2 phase | Covers |
|------------------------|--------|
| Preparation | Team, policies, tooling, logging |
| Detection and Analysis | Identifying, triaging, confirming, scoping |
| Containment, Eradication, and Recovery | Limiting damage, removing the threat, restoring |
| Post-Incident Activity | Lessons learned, documentation, improvement |

It is a cycle: post-incident findings feed preparation. SANS PICERL and the NCSC framework follow similar principles. The room follows revision 2.

Nexus has a policy that references NIST, with CSIRT roles and communication procedures, yet several foundational preparation controls are missing.

### Q1: How many phases does the NIST lifecycle have?

4

### Q2: What phase follows Containment, Eradication, and Recovery?

Post-Incident Activity

### Insight

> [!TIP]
> Having a framework on paper is different from being able to execute it.

### Common Struggles

> [!WARNING]
> - Treating the lifecycle as a straight line

---

## Task 4: People, Processes, and Technology

**Room Objective:**  
Assess the three pillars; weakness in one reduces the whole capability.

### Key Learning

**People:** the CSIRT (also CERT, SIRT, IRT). Smaller organisations borrow SOC analysts during incidents. Access should be least-privilege, formally approved and audited. Responders need tool and analysis training; end users need to know how to recognise and report.

**Processes:**

| Document or tool | Purpose |
|------------------|---------|
| IR Plan | Roles, escalation, communication, measuring effectiveness |
| Communication Plan | Contacts per incident type, when to involve law enforcement or third parties |
| Playbooks | Steps for specific incident types |
| Chain of custody | Who handled evidence, when and why |
| Ticketing system | Auditable record of actions and decisions |
| Asset inventory | You cannot know what is compromised without knowing what exists |

**Technology:**

| Tool | Purpose |
|------|---------|
| SIEM | Central log collection, correlation, alerting |
| EDR | Endpoint detection and automated response |
| IDS/IPS | Network detection, optionally blocking |
| DLP | Controls movement of sensitive data |
| Threat intelligence platform | Context on actors and indicators |
| Forensic tools | Imaging, capture, log analysis |

### Q1: What document tracks the handling of evidence from collection to storage?

Chain of custody

### Insight

> [!TIP]
> Tools matter only when configured, monitored and used by trained people.

### Common Struggles

> [!WARNING]
> - Stale asset inventories
> - Responders discovering during an incident that they lack access

---

## Task 5: Visibility, Logging, and Detection

**Room Objective:**  
Separate being able to see from being able to notice.

### Key Learning

**Visibility** is observing activity through log collection; **detection** is recognising that something observed is malicious. Logs must be enabled, collected and protected from modification.

| Log entry type | Records |
|----------------|---------|
| Event | Logins, application activity, connections |
| Audit | Who did what and how the system responded, with success and failure |
| Error | Crashes and application errors |
| Debug | Diagnostic detail for troubleshooting |

| Log source | Examples |
|------------|----------|
| Network | Routers, switches, firewalls |
| Host perimeter | Proxies, VPN servers, boundary firewalls |
| System | Logins, process execution, configuration changes |
| Application | Business apps, cloud, databases (Exchange Online, SharePoint, Entra ID for identity attacks) |

A **detection gap** is logs collected with no rule watching them. The Nexus attacker's actions were all logged and still unnoticed.

### Q1: What type of log records who performed an action, what it was, and how the system responded?

Audit log

### Q2: What technology centralises log collection and analysis?

SIEM

### Q3: What term describes logs collected with no alerting rules?

Detection gap

### Insight

> [!TIP]
> "We have the logs" is a statement about investigation, not about detection.

### Common Struggles

> [!WARNING]
> - Assuming SIEM ingestion equals coverage

---

## Task 6: Practical

**Room Objective:**  
Review Nexus Financial's preparation documents (asset inventory, IR policy, communication plan, 2025 pentest report, historic incidents) and the workstation's Local Security Policy (`secpol.msc`).

### Key Learning

The documents and the live policy have to be read together; the weak password and audit settings are only visible on the host.

### Q1: According to the asset inventory, what is the mail server's IP?

10.10.10.2

### Q2: Which authentication control is flagged as missing on standard user accounts?

Multi-Factor Authentication

### Q3: How many high-severity findings were identified?

2

### Q4: What attack type was recorded in NXF-INC-001?

Phishing campaign

### Q5: Minimum password length configured on the workstation?

6

### Q6: Audit setting for "Audit account logon events"?

No auditing

> [!NOTE]
> **Explanation:** No logon auditing means credential attacks leave no local record.

### Insight

> [!TIP]
> A prior phishing incident, no MFA and no logon auditing together describe the likely next incident.

### Common Struggles

> [!WARNING]
> - Reading the policy document and not checking what is actually enforced

---

## Task 7: Conclusion

**Room Objective:**  
Connect findings to consequences.

### Key Learning

Missing MFA, no email authentication on the domain and an earlier incident closed without a root-cause fix. The next room starts from an anomalous sign-in alert.

### Q1: Ready for Detection and Analysis

No answer needed.

---

# Tools / Technologies Introduced

- SIEM, EDR, IDS/IPS, DLP, threat intelligence platforms
- Windows Local Security Policy (`secpol.msc`)
- Microsoft 365 and Entra ID as the log sources of the scenario

---

# Cheat Sheet

| Preparation check | Question |
|-------------------|----------|
| Identity | Is MFA enforced on every account? |
| Email | Are SPF, DKIM and DMARC configured? |
| Auditing | Are logon events audited? |
| Assets | Is the inventory current? |
| History | Were root causes of past incidents fixed? |

---

# Reflection

Reading the documents as an attacker would made the point: the pentest report and the incident log already listed the way in.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Test detections against past incidents
> - Treat open pentest findings as hunting leads
> - Close incidents only when the root cause has an owner
