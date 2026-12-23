<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-pre-security-legacy-01-introduction-to-cyber-security.svg" alt="Introduction to Cyber Security banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Module: Introduction to Cyber Security

**Path:** Pre Security (Legacy)  
**Module Type:** Theory  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/careersincybersnwtz"><img src="https://cdn-images.tryhackme.com/room-icons/8e875a7b45d0b70c5f7f6f8adbbf2794c0bfcd4858fa3bf4481dfffe4da7b56e.5de96d9ca744773ea7ef8c00-1782818141370" width="56" alt="Careers in Cyber" title="Careers in Cyber"></a>
  <a href="https://tryhackme.com/room/dsicyber1013n3"><img src="https://cdn-images.tryhackme.com/room-icons/c701983f3abc14e64ebd0c45a3677556ffc4c36ee4ca830987a14330b9c9f5ad.5de96d9ca744773ea7ef8c00-1777535212777" width="56" alt="Defensive Security Intro" title="Defensive Security Intro"></a>
  <a href="https://tryhackme.com/room/offensivesecurityintrokK"><img src="https://cdn-images.tryhackme.com/room-icons/85c37a8504a5db86f501beb204d2b78e8e7270d05ee0b036a4324cf48e04fecf.66704dd0e54a1f39bff7b1a1-1735573222714" width="56" alt="Offensive Security Intro" title="Offensive Security Intro"></a>
  <a href="https://tryhackme.com/room/redteamfundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735574324705" width="56" alt="Red Team Fundamentals" title="Red Team Fundamentals"></a>
</p>
<!-- /viz:icons -->

---

## Summary

This module introduces the offensive and defensive sides of cyber security and the careers built on them. It sets the mindset for the rest of the path: attackers and defenders work on the same systems from opposite directions.

---

## Rooms in This Module

| Order | Room Name | Primary Focus | Status |
|-------|-----------|---------------|--------|
| 1 | Offensive Security Intro | Red Team Fundamentals | ✔ |
| 2 | Defensive Security Intro | Blue Team Fundamentals | ✔ |
| 3 | Careers in Cyber | Industry Roles | ✔ |

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Authorisation")
    n1("Assessment")
    n2("Exploitation")
    n3("Reporting")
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

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Introduction to Cyber Security))
    Offensive Security Intro
      Red Team Fundamentals
    Defensive Security Intro
      Blue Team Fundamentals
    Careers in Cyber
      Industry Roles
```

---
<!-- /viz:diagram -->

# Room Notes & Key Learnings

---

## Offensive Security Intro

### Room Objective
Introduce the concept of offensive security and ethical hacking.

### Key Concepts Covered

- Ethical hacking
- Penetration testing
- Vulnerability assessment
- Exploitation
- Authorization and legal boundaries

### Core Understanding

Offensive security simulates attacks on systems to identify vulnerabilities before malicious actors exploit them. Activities include:

- Network scanning
- Exploiting misconfigurations
- Identifying weak authentication mechanisms
- Testing web applications

Ethical constraints are critical. All testing must be authorized.

---

## Defensive Security Intro

### Room Objective
Understand defensive security and Blue Team operations.

### Key Concepts Covered

- Monitoring
- Incident response
- Threat detection
- Log analysis
- SIEM systems

### Core Understanding

Defensive security focuses on:

- Monitoring system logs
- Detecting anomalies
- Responding to incidents
- Preventing recurrence

Common Blue Team responsibilities:

- Reviewing authentication logs
- Investigating suspicious IP connections
- Monitoring firewall alerts
- Analyzing endpoint alerts

Defensive operations rely heavily on logs and telemetry.

---

## Careers in Cyber

### Room Objective
Explore cybersecurity career paths.

### Roles Introduced

- SOC Analyst
- Penetration Tester
- Security Engineer
- Threat Intelligence Analyst
- DFIR Analyst
- Security Consultant
- Malware Analyst

### Key Insight

> [!TIP]
> Cybersecurity roles broadly fall into:
>
> - Offensive (Red Team)
> - Defensive (Blue Team)
> - Hybrid (Purple Team)
> - Governance, Risk & Compliance (GRC)
