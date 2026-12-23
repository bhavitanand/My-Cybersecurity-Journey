<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-04-offensive-and-web-red-team-fundamentals.svg" alt="Red Team Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Red Team Fundamentals

**Path:** Stand-alone room (Offensive security)  
**Module Type:** Theory with a worked engagement  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/redteamfundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735574324705" width="110" alt="Red Team Fundamentals room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/redteamfundamentals"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Why vulnerability assessments and penetration tests are not enough to measure detection and response, and how red team engagements fill that gap: goals, cells, roles and kill-chain structure.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Limits of VA and pentest | Comparison | ✔ |
| 3 | Engagements | Goals, surfaces, formats | ✔ |
| 4 | Teams | Cells and roles | ✔ |
| 5 | Structure | Kill chain | ✔ |
| 6 | Overview | Example | ✔ |
| 7 | Conclusion | Next rooms | ✔ |

---

# Key Concepts Covered (Module-Level)

- Assessment versus test versus red team
- Advanced Persistent Threats
- Crown jewels and TTP emulation
- Red, blue and white cells
- Full, assumed breach and tabletop formats

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Red cell: attacks")
    n1("White cell: referees")
    n2("Blue cell: defends")
    n3("Lessons")
    n0 --> n1
    n2 --> n1
    n1 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c0
    class n3 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Red Team Fundamentals))
    Introduction
      Objectives
    Limits of VA and pentest
      Comparison
    Engagements
      Goals, surfaces, formats
    Teams
      Cells and roles
    Structure
      Kill chain
    Overview
      Example
    Conclusion
      Next rooms
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### The Gap Being Filled

Vulnerability work says what could be fixed beforehand. It does not tell a company how it would cope while a motivated adversary was actually inside.

---

### Prevention Findings Are Not Response Readiness

Conventional engagements describe the technical posture well and help fix things in advance. The room's concern is what they leave untested: how people and tools behave while an intrusion is actually under way. General hacking familiarity is assumed.

---

### Q1: Continue

No answer needed.

---

## Task 2: Limitations of VA and Pentests

### Key Learning

| Engagement | Aim | Limit |
|------------|-----|-------|
| Vulnerability assessment | Find as many flaws on as many hosts as possible, scanner allowlisted if needed | No exploitation |
| Penetration test | Exploit and pivot to show impact | Loud, usually no social or physical vectors, controls may be relaxed |

APTs are skilled, often state or organised-crime groups that stay undetected for long periods.

---

### Why a Pentest Differs From a Real Attack

Testers are loud because time is short and they are paid to find as much as possible; social and physical routes are often excluded; and controls may be relaxed or the tester allowlisted. A real group does none of that and may stay for months. The questions then are whether the initial access would be noticed, whether the persistence would be found and whether anyone is ready for a zero-day.

---

### The Example Network Under Each Engagement

An assessment scans every reachable host and exploits nothing, and much of it can be done with automated tools. A penetration test also confirms exploitation, accounting for compensating controls that might stop a listed flaw, then pivots from compromised hosts to reach others. It gives only a rough view of detection, because broad scope and limited time make the testers noisy. APT groups mainly target critical infrastructure, finance and government.

---

### Q1: Would assessments prepare us to detect a real attacker?

Nay

### Q2: Are pentesters concerned about being detected?

Nay

### Q3: Highly organised skilled groups are called?

Advanced Persistent Threats

---

## Task 3: Red Team Engagements

### Key Learning

Emulate a real actor's tactics, techniques and procedures to measure and improve **detection and response**; it complements pentests. Objectives are "crown jewels", the blue team is often not told, and the team seeks one quiet path rather than every flaw. The aim is not to beat the blue team.

Surfaces: technical, social engineering, physical. Formats: full engagement, assumed breach, tabletop.

---

### Formats

| Format | Start point | Good for |
|--------|-------------|----------|
| Full engagement | Outside | End-to-end realism |
| Assumed breach | Credentials or a workstation given | Testing internal detection |
| Tabletop | Discussion | When live action is impractical |

---

### One Path to One Goal

If the goal is an intranet server, the red team plans a route that touches as little else as possible. Hosts that are not on the route are left alone, since scanning them would only risk detection. Physical examples include lock picking and cloning access cards; social ones include phishing, phone calls and social media. Keeping the defenders uninformed avoids biasing what is measured.

---

### Q1: Goals are often called flags or?

Crown jewels

### Q2: What does TTP stand for?

Tactics, techniques and procedures

### Q3: Is the objective to find as many vulnerabilities as possible?

Nay

---

## Task 4: Teams and Functions

### Key Learning

| Cell | Role |
|------|------|
| Red | Offence |
| Blue | Defenders and management of the target |
| White | Referee: controls the environment, enforces rules, correlates actions |

Red team roles: lead, assistant lead, operators.

---

### Why a White Cell

Someone neutral has to enforce the rules, keep activities safe and later match each red action with each blue response. Without that correlation the exercise cannot say what was missed.

---

### Who Is in Each Cell

The blue cell is wider than the SOC: defenders, internal staff and management. Within the red cell the lead plans and delegates, an assistant lead helps oversee and document, and operators carry out the assignments. Companies vary in how they structure this.

---

### Q1: Cell responsible for offence?

Red cell

### Q2: Cell the trusted agent belongs to?

White cell

---

## Task 5: Engagement Structure

### Key Learning

Adversary emulation is mapped to a kill chain (Lockheed Martin, Unified, Varonis, AD attack cycle, ATT&CK). Lockheed Martin focuses on perimeter breach and says little about internal movement.

---

### Kill Chain as a Planning Tool

The blue team uses kill chains to break down an adversary; the red team reverses this to plan and report an emulation. Choosing one chain gives both sides a shared vocabulary.

---

### Stages With Their Examples

| Stage | Example in the room |
|-------|---------------------|
| Reconnaissance | Harvesting email addresses |
| Weaponisation | Malicious office document |
| Delivery | Email, web, USB |
| Exploitation | Known flaws such as MS17-010 |
| Installation | Credential and attack tooling |
| Command and control | C2 frameworks |
| Actions on objectives | Ransomware, exfiltration |

Emulating a specific adversary is common, though not mandatory.

---

### Q1: Deploying Mimikatz on a machine falls in which stage?

Installation

### Q2: Stage that exploits the system to execute code?

Exploitation

---

## Task 6: Overview of an Engagement

**Key Learning:** The example runs reconnaissance, a phishing attachment, privilege escalation, tool deployment and credential dumping, lateral movement and finally the target.

---

### Following the Example

One path, not every host: public research, a phishing attachment, local privilege escalation, credential dumping, movement and arrival at the target.

---

### Q1: Flag from the example engagement?

THM{RED_TEAM_ROCKS}

---

## Task 7: Conclusion

---

### What Later Rooms Add

Planning, the use of threat intelligence, evasion and lateral movement are left for following rooms.

---

### Q1: Continue learning

No answer needed.

---

# Tools / Technologies Introduced

- Kill chains, MITRE ATT&CK, C2 frameworks (named as examples)

---

# Cheat Sheet

| Question | Engagement |
|----------|------------|
| What is vulnerable? | Assessment |
| What could be reached? | Penetration test |
| Would we notice and respond? | Red team |

---

# Reflection

For a defender, the value of a red team is the list of things that happened without an alert.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Review the engagement timeline against your telemetry
> - Turn each miss into a detection task
