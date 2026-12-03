# TryHackMe Room: Red Team Fundamentals

**Path:** Stand-alone room (Offensive security)  
**Module Type:** Theory with a worked engagement  
**Difficulty:** Easy  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 1: Introduction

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

### Q1: Cell responsible for offence?

Red cell

### Q2: Cell the trusted agent belongs to?

White cell

---

## Task 5: Engagement Structure

### Key Learning

Adversary emulation is mapped to a kill chain (Lockheed Martin, Unified, Varonis, AD attack cycle, ATT&CK). Lockheed Martin focuses on perimeter breach and says little about internal movement.

### Q1: Deploying Mimikatz on a machine falls in which stage?

Installation

### Q2: Stage that exploits the system to execute code?

Exploitation

---

## Task 6: Overview of an Engagement

**Key Learning:** The example runs reconnaissance, a phishing attachment, privilege escalation, tool deployment and credential dumping, lateral movement and finally the target.

### Q1: Flag from the example engagement?

THM{RED_TEAM_ROCKS}

---

## Task 7: Conclusion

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

- Review the engagement timeline against your telemetry
- Turn each miss into a detection task
