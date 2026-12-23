<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-02-soc-detection-and-intel-senior-security-analyst-intro.svg" alt="Senior Security Analyst Intro banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Senior Security Analyst Intro

**Path:** Stand-alone room (SOC Level 2 introduction)  
**Module Type:** Theory with a simulated shift  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/seniorsecanalystintro"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1778180168556" width="110" alt="Senior Security Analyst Intro room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/seniorsecanalystintro"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

A roadmap from SOC Level 1 to Level 2: the wider duties, the soft skills and ownership expected, why thinking like an attacker matters, and how to prepare for promotion.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Journey to Senior | Objectives | ✔ |
| 2 | New Role, New Duties | L2 definition | ✔ |
| 3 | Fun of Being SOC L2 | Growth areas | ✔ |
| 4 | Mindset Shift | Ownership and attacker thinking | ✔ |
| 5 | Your Day as Level 2 | Challenge | ✔ |
| 6 | Next Steps | Promotion plan | ✔ |

---

# Key Concepts Covered (Module-Level)

- Escalation triage, detection rules and threat hunting
- Incident handling and engineering duties
- Soft skills and mentoring
- Senior versus junior judgement
- Assume breach

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Escalation from juniors")
    n1("Triage")
    n2("Incident handling")
    n3("Threat hunting")
    n4("New detection rules")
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
  root((Senior Security Analyst Intro))
    Journey to Senior
      Objectives
    New Role, New Duties
      L2 definition
    Fun of Being SOC L2
      Growth areas
    Mindset Shift
      Ownership and attacker thinking
    Your Day as Level 2
      Challenge
    Next Steps
      Promotion plan
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Journey to Senior

### Key Learning

Covers how responsibilities differ, which skills are needed and a typical L2 day.

---

### The Step Up

Level 2 is presented as the natural next role, in which someone new grows into an experienced person trusted with decisions.

---

### Q1: Let's get started

No answer needed.

---

## Task 2: New Role, New Duties

**Room Objective:**  
Define the L2 analyst.

### Key Learning

A middle or senior technical role that investigates escalated alerts and responds to threats, with strong log analysis and some engineering and IR. Besides shift triage, without a dedicated L3 or DFIR team L2 may build detections and hunt, work with IT on secure configuration, clean infections and rotate credentials, and lead major response. The biggest difference from L1 is responsibility, attitude and communication.

---

### How the Week Splits

Part is shift-based triage of escalations, which remains the core duty, and part is supporting work whose breadth depends on whether the company has separate Level 3 and incident response staff. Mentoring and communicating with other teams are part of the job description, not extras.

---

### Q1: Tech skills, soft skills or both to become L2?

Both

### Insight

> [!TIP]
> Technical ability gets an analyst noticed; ownership gets them trusted with an incident.

---

## Task 3: Fun of Being SOC L2

**Room Objective:**  
See the areas of growth.

### Key Learning

| Area | Work |
|------|------|
| Incident handling | Infostealers that beat prevention, supply chain, insider and AD cases; host, network, malware analysis and OSINT |
| Engineering | Simulate attacks and write rules, understand SIEM and EDR internals, automate routine tasks |
| General security | Patching and hardening with IT, compliance, pentest results, red team exercises, learning enterprise software |

Only large MSSPs usually keep L2 purely analytical.

---

### Why Side Tasks Help

Simulating an attack and writing the rule for it teaches both how attacks look and how SIEM and EDR logic actually works. Working with IT shows how services are exposed and patched, which is usually how a breach really happens. The role is meant to push beyond one favourite activity.

---

### Q1: Does exploring new security areas help you grow?

Yea

---

## Task 4: L1 vs L2 Mindset Shift

**Room Objective:**  
Think with ownership.

### Key Learning

Never ignore a security concern, whoever raised it.

| Situation | Junior view | Senior view |
|-----------|-------------|-------------|
| No server alerts for two weeks, though there used to be regular false positives | Less work | Logging is probably broken: find the cause, check for tampering |
| IIS spawns PowerShell running only `whoami` | Harmless command | Likely web shell test; assume breach and investigate |

Attacker mindset, with MITRE ATT&CK and the Kill Chain, helps reconstruct what happened before an alert and what comes next.

---

### Applying Assume Breach

The web server example is worth unpacking: the command itself is harmless, but a web server process should not normally start a shell. The senior treats that parent and child pair as the finding, then looks for how it got there (new files, odd requests) and what followed. Ruling it out takes evidence, not a shrug.

---

### Q1: Which mindset helps predict how incidents unfold?

Attacker mindset

### Insight

> [!TIP]
> Silence is a signal. Monitoring source health is a detection in itself.

### Common Struggles

> [!WARNING]
> - Judging an event by the command alone, ignoring the parent process

---

## Task 5: Your Day as Level 2

**Room Objective:**  
From a SIEM interface, triage escalations, tune rules and handle urgent threats.

### Q1: Flag after completing the challenge?

THM{much_more_than_alert_triage}

---

## Task 6: Next Steps

### Key Learning

| Goal | Suggestions |
|------|-------------|
| L2 technical skills | SOC Level 2 path, blue team challenges, observe how L2 works at your company |
| Attacker mindset | Red teaming rooms, past incidents, threat reports |
| Broader awareness | Learn other teams' work, volunteer for engineering and IR tasks |
| Validation | A practical SOC or IR certification such as SAL2 |

---

### Turning It Into a Plan

The suggestions combine study (paths and certification), practice (challenges, historical incidents, threat reports) and visibility at work (volunteering for a rule fix or incident task, watching how current Level 2 staff operate).

---

### Q1: Complete the room

No answer needed.

---

# Tools / Technologies Introduced

- SIEM, EDR, MITRE ATT&CK, Cyber Kill Chain

---

# Cheat Sheet

| Senior habit | Example |
|--------------|---------|
| Question silence | Missing logs |
| Read context | Parent process of a command |
| Own outcomes | Raise gaps even when not yours |

---

# Reflection

The two scenarios are the most practical part and apply at L1 already.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Add log source health checks
> - Treat reconnaissance commands from web server processes as high priority
