# TryHackMe Room: Senior Security Analyst Intro

**Path:** Stand-alone room (SOC Level 2 introduction)  
**Module Type:** Theory with a simulated shift  
**Difficulty:** Easy  
**Status:** Completed  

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

Technical ability gets an analyst noticed; ownership gets them trusted with an incident.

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

Silence is a signal. Monitoring source health is a detection in itself.

### Common Struggles

- Judging an event by the command alone, ignoring the parent process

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

- Add log source health checks
- Treat reconnaissance commands from web server processes as high priority
