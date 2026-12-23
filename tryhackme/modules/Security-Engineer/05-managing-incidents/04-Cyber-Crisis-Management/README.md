<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-05-managing-incidents-04-cyber-crisis-management.svg" alt="Cyber Crisis Management banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Cyber Crisis Management

**Path:** Security Engineer  
**Module Type:** Concept (CMT Process)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/cybercrisismanagement"><img src="https://cdn-images.tryhackme.com/room-icons/d6cf7fbc786f9b4b32863e1fcba28fc4.svg" width="110" alt="Cyber Crisis Management room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/cybercrisismanagement"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers the **Crisis Management Team**: who sits on it, the critical first hour, and the cyclic process that follows.

It covers:

- Severity classification
- CMT roles
- The Golden Hour
- The ongoing CMT cycle
- SMEs and crisis actions

> A CMT runs on autocracy, not consensus, because indecision costs more than a wrong call

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | What is a Cyber Crisis | Severity classification | ✔ |
| 3 | Roles and Responsibilities in a CMT | Chair, executives, SMEs | ✔ |
| 4 | The Golden Hour | Assembly to notification | ✔ |
| 5 | The CMT Process | Updates, triage, action, closure | ✔ |
| 6 | The Importance of SMEs | Technical input | ✔ |
| 7 | The Actions Available to the CMT | Communication, legal, regulators | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Severity matrix: impact x scope
- CMT stays static, SMEs bring information to it
- Golden Hour steps
- Holding statements

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Detect")
        n1("Score impact and scope")
        n2("Crisis team")
        n0 --> n1
        n1 --> n2
    end
    subgraph r1[" "]
        direction LR
        n3("Golden Hour actions")
        n4("Statements")
        n5("Recovery")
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
  root((Cyber Crisis Management))
    Introduction
      Objectives
    What is a Cyber Crisis
      Severity classification
    Roles and Responsibilities in a CMT
      Chair, executives, SMEs
    The Golden Hour
      Assembly to notification
    The CMT Process
      Updates, triage, action, closure
    The Importance of SMEs
      Technical input
    The Actions Available to the CMT
      Communication, legal, regulators
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: What is a Cyber Crisis

**Room Objective:**  
Classify severity by impact and scope.

---

### Key Learning

- Severity levels decide when an incident becomes a crisis
- Triage rates the event before declaring a crisis
- Impact on operations, money and reputation counts

---

Only a level 4 incident invokes the CMT. Severity is usually rated against the number of users or systems affected versus the difficulty of recovery.

---

### Q1: What would the severity rating be where multiple users are affected and the impact is medium?

`Moderate`

> [!NOTE]
> **Explanation:**  
> Medium impact across multiple users.

---

### Q2: What would the severity rating be where multiple users are affected and the impact is low?

`Low`

> [!NOTE]
> **Explanation:**  
> Limited impact, limited users.

---

### Q3: What would the severity rating be where an entire business unit is affected and the impact is high?

`Critical`

> [!NOTE]
> **Explanation:**  
> Wide scope and high impact together.

---

### Insight

> [!TIP]
> A crisis threatens the business, not only a system

---

### Common Struggles

> [!WARNING]
> - Escalating too slowly

---

## Task 3: The Roles and Responsibilities in a CMT

**Room Objective:**  
Know who does what.

---

### Key Learning

- The crisis team has a chair, scribe, legal and others
- The chair decides, the scribe records
- Legal and communications advise on duties

---

| Role | Responsibility |
|------|-----------------|
| CMT Chair | Leads, usually CEO or COO, final say |
| Executives | Vote, held accountable |
| Communication | Internal and external messaging |
| Legal | Confirms actions are lawful (ransom payment, contact with attackers) |
| Operations | Keeps the business running |
| Subject Matter Experts | Bring technical detail |
| Scribe | Records the full timeline |

---

Unlike most decisions, a crisis is run **autocratically**: the **CMT Chair**, usually the CEO or COO, has the final say. Some organisations instead give votes to a few key people, usually no more than five. Members join as the crisis requires. Executives (CIO, CTO, CFO, CISO and others) are accountable for the outcome, and communication, internal and external, is a role of its own.

---

### Q1: Who is responsible for note-taking in the CMT?

`Scribe`

> [!NOTE]
> **Explanation:**  
> They build the record of events.

---

### Q2: Who is responsible for leading the CMT session?

`Chair`

> [!NOTE]
> **Explanation:**  
> Usually the CEO or COO.

---

### Q3: Who is responsible for ensuring that the actions taken by the CMT do not break the law?

`Legal`

> [!NOTE]
> **Explanation:**  
> Some actions, like paying a ransom, may be illegal.

---

### Q4: Who is responsible for making sure that the stakeholders are informed during the CMT?

`Communication`

> [!NOTE]
> **Explanation:**  
> They control internal and external messaging.

---

### Q5: Who is responsible for providing more technical information to the CMT to ensure that they can take the appropriate actions?

`Subject Matter Experts`

> [!NOTE]
> **Explanation:**  
> They translate technical detail for non-technical decision makers.

---

### Insight

> [!TIP]
> Decisions need an owner and a record

---

### Common Struggles

> [!WARNING]
> - Technical staff left to make business decisions

---

## Task 4: The Golden Hour

**Room Objective:**  
Act fast in the first critical hour.

---

### Key Learning

- Early actions in the golden hour shape the outcome
- Gather the right people quickly
- Establish facts and secure communication

---

1. **Assembly:** notify the CMT via playbook and call tree, decide in-person or remote, and out-of-band if channels may be compromised
2. **Information gathering:** CSIRT briefing on findings, actions so far and recommended nuclear actions
3. **Crisis triage:** weigh proposed actions and their business impact, decide who else to involve
4. **Notifications:** prepare holding statements that reassure without over-disclosing

---

1. **Assembly:** playbook and call tree, with named deputies and their deputies. Decide on remote or in person, and use out of band channels if normal ones may be compromised
2. **Information gathering:** a CSIRT briefing on findings, actions already taken and their effect, and recommended drastic actions
3. **Crisis triage:** judge severity and what must happen now

---

### Q1: What is the first step that has to be performed during the CMT golden hour?

`Assembly`

> [!NOTE]
> **Explanation:**  
> The team has to be gathered before anything else.

---

### Q2: In the event of a cyber crisis, who provides the update to the CMT?

`CSIRT`

> [!NOTE]
> **Explanation:**  
> They brief the CMT on findings so far.

---

### Insight

> [!TIP]
> Assemble first, then act together

---

### Common Struggles

> [!WARNING]
> - Acting alone before the team is gathered

---

## Task 5: The CMT Process

**Room Objective:**  
Follow the cyclic update, triage, discuss, approve and close process.

---

### Key Learning

- Triage, notify, decide, act, close
- Notification includes executives and others affected
- Closure records decisions and follow up

---

The CMT itself stays static; SMEs bring updates to it rather than members splitting off. Each cycle: information updates, triage, action discussions (weighing impact, such as cutting VPN access or switching to DR) and time-limited action approvals, usually decided by the CEO. Closure produces a documented crisis record for lessons learned.

---

The CMT cycles through **information updates → triage → action discussion → action**, and so on until closure. The team stays together; subject matter experts bring information to it. Updates are frequent early on and should explain **business impact** more than technical detail. Each triage can raise or lower severity and add experts or communications.

---

### Q1: What is the term used to describe the process by which the CMT determines the severity of the crisis?

`Triage`

> [!NOTE]
> **Explanation:**  
> Severity is reassessed as information arrives.

---

### Q2: Who is ultimately responsible for ensuring that the CMT takes action?

`CMT Chair`

> [!NOTE]
> **Explanation:**  
> They keep discussion from becoming indecision.

---

### Q3: Who will ultimately be held accountable for the crisis?

`CEO`

> [!NOTE]
> **Explanation:**  
> Final accountability sits with the chief executive.

---

### Insight

> [!TIP]
> A process keeps pressure from steering decisions

---

### Common Struggles

> [!WARNING]
> - Skipping triage

---

## Task 6: The Importance of SMEs

**Room Objective:**  
Translate technical detail for a non-technical team.

---

### Key Learning

- Subject matter experts inform the team's decisions
- They bring system and business knowledge
- Bring them in for the decision at hand

---

The CMT is broad but not deep; SMEs provide the depth, such as backup retention, DR feasibility and the impact of taking an asset offline, so the CMT's decisions are informed.

---

The CMT needs an accurate picture of scope and impact, and to know which actions are available with their cost and effect. An engineer can answer how long backups are kept, whether the environment can fail over to DR and what taking an asset offline would break.

---

### Q1: Who is responsible for providing the CMT with technical and in-depth information to allow them to make an informed decision during the crisis?

`Subject Matter Experts`

> [!NOTE]
> **Explanation:**  
> They supply the depth the CMT itself lacks.

---

### Insight

> [!TIP]
> The team decides, experts advise

---

### Common Struggles

> [!WARNING]
> - Deciding without asking those who know the system

---

## Task 7: The Actions Available to the CMT

**Room Objective:**  
Know the non-technical actions a crisis requires.

---

### Key Learning

- Actions range from containment to public communication
- Weigh containment against business disruption
- Decisions are logged with reasons

---

Internal communication (including the help desk), external communication (customers, press, social media), informing regulators (financial sector, data protection authorities under laws like GDPR) and contacting law enforcement, which can also help preserve chain of custody for prosecution.

---

| Action | Note |
|-------|------|
| Internal communication | Include the help desk; prepare holding statements in advance |
| External communication | Customers, press and social media, informing without causing panic |
| Regulators | Some sectors, such as finance, are legally required to notify |

---

### Q1: What is the value of the flag you receive after successfully dealing with the cyber crisis?

`THM{The.Crisis.has.been.managed!}`

> [!NOTE]
> **Explanation:**  
> Shown after completing the exercise.

---

### Insight

> [!TIP]
> A CMT works by having one person decide quickly, not by seeking agreement from everyone

---

### Common Struggles

> [!WARNING]
> - Letting discussion run too long while the incident keeps spreading
> - Treating SME briefings as technical reports instead of translating them
> - Forgetting legal and regulatory obligations under crisis pressure

---

# Tools / Technologies Introduced

- Holding statements (pre-drafted communication)
- Crisis severity matrix

---

# CMT Cheat Sheet

| Need | Who |
|------|-----|
| Final decision | Chair / CEO |
| Legality check | Legal |
| Technical depth | SMEs |
| Timeline record | Scribe |
| Golden Hour order | Assemble → Brief → Triage → Notify |

---

# Reflection

Seeing the CMT stay in one place while SMEs rotate through explained why the model avoids wasting the Golden Hour.

> **Assemble → Brief → Decide → Communicate → Close**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Regulatory and law enforcement notification deadlines start running from discovery, not from CMT activation
> - Holding statements prepared in advance save critical minutes
> - A documented crisis record is what turns one crisis into lessons for the next
