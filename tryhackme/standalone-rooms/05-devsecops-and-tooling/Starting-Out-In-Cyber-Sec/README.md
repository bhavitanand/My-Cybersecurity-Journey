<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-05-devsecops-and-tooling-starting-out-in-cyber-sec.svg" alt="Starting Out In Cyber Sec banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Starting Out In Cyber Sec

**Path:** Stand-alone room (Careers)  
**Module Type:** Theory  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/startingoutincybersec"><img src="https://cdn-images.tryhackme.com/room-icons/2872c789f749c4be44eb42f762181330.jpeg" width="110" alt="Starting Out In Cyber Sec room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/startingoutincybersec"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

A short map of the two broad career directions, offensive and defensive security, and the roles in each.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Welcome | Orientation | ✔ |
| 2 | Offensive Security | Penetration testing | ✔ |
| 3 | Defensive Security | Analyst, responder, malware | ✔ |

---

# Key Concepts Covered (Module-Level)

- Offence versus defence
- Penetration tester
- Security analyst, incident responder, malware analyst

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Cyber security")
    n1("Offence")
    n2("Penetration tester")
    n3("Defence")
    n4("Analyst and responder")
    n0 --> n1
    n1 --> n2
    n0 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c5
    class n3 c2
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Starting Out In Cyber Sec))
    Welcome
      Orientation
    Offensive Security
      Penetration testing
    Defensive Security
      Analyst, responder, malware
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Welcome To TryHackMe

### Key Learning

Use learning paths for structure or individual rooms for specific topics.

### Q1: Read and proceed

No answer needed.

---

## Task 2: Offensive Security

### Key Learning

Attacking applications and technology to find weaknesses. Suits curious, analytical, lateral thinkers. A penetration tester is legally employed to do this and needs web, network and scripting breadth, increasingly cloud (AWS, Azure). Start broad before specialising.

---

### Traits

The room suggests offensive work suits people who like understanding how things work, analyse well and think around problems.

---

### Q1: Role legally employed to find vulnerabilities?

Penetration tester

---

## Task 3: Defensive Security

### Key Learning

| Role | Focus |
|------|-------|
| Security analyst | Monitor systems and detect attacks |
| Incident responder | Establish what an attacker did and the impact |
| Malware analyst | Understand malicious software to stop and identify it |

All require knowing how the technology works normally.

---

### Traits

Defensive work suits analytical problem solvers.

---

### Q1: Role that identifies attacks against an organisation?

Security analyst

### Insight

> [!TIP]
> The three defensive roles feed each other: detection, investigation, understanding the tool used.

---

# Tools / Technologies Introduced

- Splunk and Volatility are referenced as further rooms

---

# Cheat Sheet

| Interest | Start with |
|----------|------------|
| Breaking and testing | Offensive paths |
| Monitoring and investigating | SOC Level 1 |

---

# Reflection

My path in this repository leans to the defensive roles, particularly SOC and DFIR.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Basics of operating systems and networks come before any tool
