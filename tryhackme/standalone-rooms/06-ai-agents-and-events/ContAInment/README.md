# TryHackMe Room: ContAInment

**Path:** Stand-alone room (AI-assisted incident response challenge)  
**Module Type:** Challenge  
**Difficulty:** Medium  
**Status:** Completed  

---

# Summary

An incident at a defence contractor, West Tech: unusual traffic from a senior researcher's workstation, a ransom note, and data apparently exfiltrated and encrypted. The task is to find how the attacker got in, trace actions, recover data and neutralise the threat, with SSH access to the workstation and an AI incident response assistant that has tools and file access.

> Note: I did not keep my investigation steps for this challenge, so these notes record the scenario, the approach it calls for and the flag, not a replay of what I did.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Challenge | Ransomware investigation | ✔ |

---

# Key Concepts Covered (Module-Level)

- Initial access tracing
- Exfiltration and encryption evidence
- Data recovery
- Using an AI assistant as an investigation aid

---

# Room Notes & Task Breakdown

---

## Task 1: Challenge

**Room Objective:** Contain the threat and find the flag.

### Key Learning

The room says every step can be done without the AI but faster with it. A sound order for this kind of case:

| Phase | Questions |
|-------|-----------|
| Scope | What does the ransom note say, and which files changed? |
| Access | Which mail, download or login came first? |
| Actions | What ran, and what persists? |
| Exfiltration | What left, to where, and can it be recovered? |
| Containment | What must be stopped or blocked? |

### Q1: Flag?

thm{23,82,20,17,53}

### Insight

An assistant with access to the host reads attacker-written files too, so its conclusions need checking against the raw evidence.

### Common Struggles

- Asking the assistant broad questions instead of giving it specific file paths
- Accepting its summary without verification

---

# Tools / Technologies Introduced

- AI IR assistant with tool access, SSH

---

# Cheat Sheet

| With an AI assistant | Do |
|----------------------|----|
| Give | Specific paths and questions |
| Verify | Every finding at source |
| Record | Prompts and results in the case notes |

---

# Reflection

Connects the AI security rooms with ordinary incident response.

### From a SOC / DFIR POV

- Preserve evidence before running recovery steps
- Decide what data an AI assistant is allowed to see in a sensitive environment
