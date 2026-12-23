<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-10-defensive-security-01-defensive-security-introduction.svg" alt="Defensive Security — Introduction banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Defensive Security — Introduction

**Path:** Start Your Cyber Security Journey  
**Module Type:** Conceptual (Blue Team Fundamentals)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/dsicyber1013n3"><img src="https://cdn-images.tryhackme.com/room-icons/c701983f3abc14e64ebd0c45a3677556ffc4c36ee4ca830987a14330b9c9f5ad.5de96d9ca744773ea7ef8c00-1777535212777" width="110" alt="Defensive Security Intro room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/dsicyber1013n3"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **Defensive Security (Blue Team)** and its role in protecting organisations.

It covers:
- SOC (Security Operations Centre)  
- Digital Forensics  
- Incident Response  
- SIEM-based monitoring  

> Defensive Security focuses on:
> **Prevention + Detection + Response**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Blue Team fundamentals | ✔ |
| 2 | SOC | Monitoring & detection | ✔ |
| 3 | Digital Forensics | Evidence analysis | ✔ |
| 4 | Incident Response | Handling attacks | ✔ |
| 5 | Practical | SIEM workflow | ✔ |

---

# Key Concepts Covered

- Blue Team operations  
- Security monitoring & alerting  
- Log analysis (system + network)  
- Digital evidence handling  
- Incident response lifecycle  
- SIEM fundamentals  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Monitor")
    n1("Detect")
    n2("Triage")
    n3("Contain")
    n4("Recover")
    n5("Improve")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
    n5 --> n0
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
  root((Defensive Security — Introduction))
    Introduction
      Blue Team fundamentals
    SOC
      Monitoring & detection
    Digital Forensics
      Evidence analysis
    Incident Response
      Handling attacks
    Practical
      SIEM workflow
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction to Defensive Security

**Room Objective:**  
Understand the purpose of defensive security.

---

### Q1: Which team focuses on defensive security?

`Blue Team`

> [!NOTE]
> **Explanation:**  
> Blue Team is responsible for protecting systems and responding to threats.

---

### Key Learning

- Two main goals:
  - Prevent attacks  
  - Detect & respond to attacks  

---

### Core Activities

- Security awareness training  
- Asset management  
- Firewalls / IPS  
- Logging & monitoring  
- Policies & procedures  

---

### Insight

> [!TIP]
> You cannot defend what you don’t know exists (asset visibility)

---

### Common Struggles

> [!WARNING]
> - Ignoring logging importance  
> - Over-focusing on tools instead of processes  

---

## Task 2: Security Operations Centre (SOC)

**Room Objective:**  
Understand SOC responsibilities.

---

### Q1: Team monitoring networks for threats?

`Security Operations Centre`

> [!NOTE]
> **Explanation:**  
> SOC continuously monitors systems for suspicious activity.

---

### Key Learning

SOC responsibilities include:

- Threat intelligence awareness  
- Policy violation detection  
- Detecting unauthorized activity  
- Identifying breaches  

---

### Insight

> [!TIP]
> SOC = real-time defense layer

---

### Common Struggles

> [!WARNING]
> - Not understanding baseline behavior  
> - Treating alerts without context  

---

## Task 3: Digital Forensics

**Room Objective:**  
Understand how evidence is analyzed.

---

### Q1: Malware running only in memory → what to analyze?

`System Memory`

> [!NOTE]
> **Explanation:**  
> Memory forensics reveals in-memory malware.

---

### Key Learning

Evidence sources:

| Source | Purpose |
|-------|--------|
| File System | Files, artifacts, deleted data |
| Memory | In-memory malware |
| System Logs | System activity |
| Network Logs | Traffic analysis |

---

### Insight

> [!TIP]
> Logs + memory = truth of what happened

---

### Common Struggles

> [!WARNING]
> - Ignoring volatile data (memory)  
> - Over-relying on disk artifacts  

---

## Task 4: Incident Response

**Room Objective:**  
Understand incident handling lifecycle.

---

### Q1: Phase involving cyber awareness training?

`Preparation`

> [!NOTE]
> **Explanation:**  
> Preparation includes training, planning, and readiness.

---

### Incident Response Phases

| Phase | Purpose |
|------|--------|
| Preparation | Readiness & prevention |
| Detection & Analysis | Identify incidents |
| Containment, Eradication, Recovery | Stop & fix |
| Post-Incident | Learn & improve |

---

### Insight

> [!TIP]
> Detection without response = useless

---

### Common Struggles

> [!WARNING]
> - Skipping post-incident analysis  
> - Weak preparation phase  

---

## Task 5: Practical — SIEM Simulation

**Room Objective:**  
Apply SOC workflow using SIEM.

---

### Scenario

- Monitor alerts  
- Investigate suspicious activity  
- Identify threat  

---

### Q1: Final flag?

`THREAT-BLOCKED`

> [!NOTE]
> **Explanation:**  
> Detected and responded to malicious activity via SIEM.

---

### Key Learning

- SIEM aggregates logs  
- Alerts indicate anomalies  
- Analyst investigates + responds  

---

### Insight

> [!TIP]
> SIEM = central nervous system of SOC

---

### Common Struggles

> [!WARNING]
> - Alert fatigue  
> - Not correlating events properly  

---

# Questions From the Updated Room Version

## Task 2

### Q1: Username in the Suspicious Login alert?

`dave.saunders`

> [!NOTE]
> **Explanation:**  
> Read from the alert.

## Task 3

### Q1: Value shown after locking the account?

`THM{ACCOUNT-LOCKED}`

> [!NOTE]
> **Explanation:**  
> Appears once the account is locked.

## Task 4

### Q1: Value shown after adding the page and username tried?

`THM{INTEL-UPDATED}`

> [!NOTE]
> **Explanation:**  
> Records what the attacker targeted.

## Task 5

### Q1: Identifier of the incident report?

`SEC-2026-341`

> [!NOTE]
> **Explanation:**  
> Generated when the report is submitted.

---

# Tools / Technologies Introduced

- SIEM (Security Information and Event Management)  
- Logging systems  
- Network monitoring tools  

---

# Workflow Summary (SOC Perspective)

1. Collect logs  
2. Detect anomalies  
3. Investigate alerts  
4. Contain threat  
5. Recover systems  
6. Document findings  

---

# Reflection

This module defines your **core career direction**:

> **Blue Team → SOC → DFIR**

Key takeaways:

- Defense is continuous, not reactive  
- Logs are the most valuable asset  
- Detection + response must work together  
- SIEM is central to modern security  
