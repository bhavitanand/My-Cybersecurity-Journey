<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-06-ai-agents-and-events-containment.svg" alt="ContAInment banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: ContAInment

**Path:** Stand-alone room (AI-assisted incident response challenge)  
**Module Type:** Challenge  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/containment"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775756760371" width="110" alt="ContAInment room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/containment"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Initial access")
    n1("Exfiltration")
    n2("Encryption")
    n3("Recovery")
    n0 --> n1
    n1 --> n2
    n2 --> n3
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

---
<!-- /viz:diagram -->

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

> [!TIP]
> An assistant with access to the host reads attacker-written files too, so its conclusions need checking against the raw evidence.

### Common Struggles

> [!WARNING]
> - Asking the assistant broad questions instead of giving it specific file paths
> - Accepting its summary without verification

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

> [!IMPORTANT]
> - Preserve evidence before running recovery steps
> - Decide what data an AI assistant is allowed to see in a sensitive environment
