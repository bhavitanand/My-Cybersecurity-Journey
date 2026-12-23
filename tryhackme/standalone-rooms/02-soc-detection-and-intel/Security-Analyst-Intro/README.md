<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-02-soc-detection-and-intel-security-analyst-intro.svg" alt="Security Analyst Intro banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Security Analyst Intro

**Path:** Stand-alone room (SOC introduction)  
**Module Type:** Theory with short interactive exercises  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/securityanalystintroda"><img src="https://cdn-images.tryhackme.com/room-icons/5de96d9ca744773ea7ef8c00-1785914632703" width="110" alt="Security Analyst Intro room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/securityanalystintroda"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

An introduction to the Security Operations Centre: who is on the team, what a security analyst does during a shift, and a small exercise that takes an alert from discovery to containment.

> Note: I completed this room a long time ago and no longer have my answers, so those further down are taken from the room's own labs.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Meet the SOC | Roles and duties | ✔ |
| 2 | A Day in the Life | Analyst routine | ✔ |
| 3 | Become a Security Analyst | Alert handling exercise | ✔ |

---

# Key Concepts Covered (Module-Level)

- What a SOC is
- Analyst, engineer, manager and responder roles
- Alert queue work
- Investigate, escalate, block

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Alert queue")
    n1("Analyst triage")
    n2("False positive: close")
    n3("Real: escalate")
    n4("Block")
    n0 --> n1
    n1 --> n2
    n1 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c3
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Security Analyst Intro))
    Meet the SOC
      Roles and duties
    A Day in the Life
      Analyst routine
    Become a Security Analyst
      Alert handling exercise
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Meet the Security Operations Centre

**Room Objective:**  
Understand the team around an analyst.

### Key Learning

A SOC watches an organisation's systems and steps in when something is wrong.

| Role | Responsibility |
|------|----------------|
| Security analyst | First line: monitors and investigates suspicious activity; has seniority levels |
| SOC engineer | Keeps security tools running and configured so alerts are useful |
| SOC manager | Runs the team, reports to senior management, unblocks problems |
| Incident responder | Brought in for major incidents |

Typical duties: stopping malware on a laptop, investigating phishing against finance, helping with large data theft incidents, building detection rules, and training staff. Defensive roles usually begin with analyst experience.

---

### The Roles Together

The roles depend on each other. The engineer's configuration decides what the analyst can see, the manager unblocks problems and carries information upward, and the responder takes over when an incident is too large for the shift.

---

### Q1: True or false: when the SOC detects hackers, they hack them back.

See Additional Room Questions further down.

> [!CAUTION]
> **Study note:** The task text describes the SOC as monitoring, investigating and responding; attacking an intruder's systems is not among the duties and would generally be unlawful.

### Insight

> [!TIP]
> Detection quality depends on the engineer as much as the analyst.

### Common Struggles

> [!WARNING]
> - Thinking the analyst role is the whole SOC

---

## Task 2: A Day in the Life of a Security Analyst

**Room Objective:**  
Picture a normal shift.

### Key Learning

The analyst watches system activity, decides whether something is malicious and reports it. A shift often starts with security news. Daily work: reviewing alerts, team discussions, working with other departments and keeping up with new techniques. The exercise walks through a colleague's journal for one Monday.

---

### Awareness as Part of the Job

Besides alerts, the analyst keeps up with breaches, campaigns and new vulnerabilities, because any of them may concern the organisation that day, and works with other teams when something affects them.

---

### Q1: Flag after retracing the working day?

See Additional Room Questions further down.

### Insight

> [!TIP]
> Reading about other organisations' breaches is practical preparation: those techniques may arrive in your queue.

---

## Task 3: Become a Security Analyst

**Room Objective:**  
Handle an alert.

### Key Learning

Alerts are tickets describing activity in the organisation. The exercise sequence is:

1. Find the important alert and copy the IP address
2. Check the IP with the lookup tool
3. Escalate to the correct person
4. Block the IP while the investigation continues

### Q1: Flag at the end of the investigation?

See Additional Room Questions further down.

### Insight

> [!TIP]
> The order matters: enrich before escalating so the escalation carries evidence.

### Common Struggles

> [!WARNING]
> - Blocking first and losing the context of what the address was doing

---

# Additional Room Questions

> [!NOTE]
> I completed this room a long time ago and no longer have my answers to these questions, so these particular answers are taken from the sources referenced here, with credit to their authors. All other answers in this writeup are my own.

References: the room's [shift journal](https://static-labs.tryhackme.cloud/apps/jrsocl1-day-in-the-life/) and [investigation lab](https://static-labs.tryhackme.cloud/apps/junior-soc-analyst-refresh), and its answer options

## Task 1

### Q1: True or false: when the SOC detects hackers, they hack them back.

`False`

> [!NOTE]
> **Explanation:**  
> The SOC monitors and responds; it does not attack back.

## Task 2

### Q1: Flag after retracing the working day?

`THM{journal_reviewed}`

> [!NOTE]
> **Explanation:**  
> Awarded at the end of the shift journal.

## Task 3

### Q1: Flag after investigating the alert and stopping the attacker?

`THM{until-we-meet-again}`

> [!NOTE]
> **Explanation:**  
> Shown after the address is blocked.

---

# Tools / Technologies Introduced

- Alert queue, IP reputation lookup, blocking control

---

# Cheat Sheet

| Step | Question |
|------|----------|
| Triage | Which alert matters most? |
| Enrich | What is known about the indicator? |
| Escalate | Who owns the decision? |
| Contain | What stops it for now? |

---

# Reflection

A simple loop, expanded by the SOC Level 1 path into triage, reporting and workbooks.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Know the escalation contacts before the first shift
> - Write down what the lookup showed, not only the verdict
