<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-02-soc-detection-and-intel-intro-to-detection-engineering.svg" alt="Intro to Detection Engineering banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Intro to Detection Engineering

**Path:** Stand-alone room (Detection Engineering)  
**Module Type:** Theory with a guided scenario  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introtodetectioneng"><img src="https://cdn-images.tryhackme.com/room-icons/68dac5d6d4d4f23175b3296f-1776713701233" width="110" alt="Intro to Detection Engineering room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/introtodetectioneng"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Alerts do not appear by themselves: someone decided what to detect and what to ignore. This room introduces Detection Engineering as the systematic work of designing, building, testing and maintaining detections, with its life cycle, mindset, performance measures and practical problems.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | What is Detection Engineering? | Role, tools, pillars | ✔ |
| 3 | Life Cycle | Stages and frameworks | ✔ |
| 4 | Mentality | Detection gap, precision, recall | ✔ |
| 5 | Challenges | What goes wrong | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Proactive versus reactive work
- Creation, tuning and management
- CREDO and ADS
- The detection gap and kill chain advantage
- Durable, behaviour-based detections
- Precision, recall and false negatives

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Threat research")
    n1("Write detection")
    n2("Test")
    n3("Deploy")
    n4("Tune")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n0
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c4
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Intro to Detection Engineering))
    Introduction
      Objectives
    What is Detection Engineering?
      Role, tools, pillars
    Life Cycle
      Stages and frameworks
    Mentality
      Detection gap, precision, recall
    Challenges
      What goes wrong
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### Before Starting

The room assumes familiarity with SIEM and alert triage, and notes it is a refreshed version of an earlier room.

---

### Q1: Ready to dive in

No answer needed.

---

## Task 2: What is Detection Engineering?

**Room Objective:**  
Define the discipline and where it sits.

### Key Learning

It combines threat intelligence, data engineering and security analysis. Placement varies with budget and maturity: a dedicated team, or L2 and L3 analysts.

| Tool type | Examples |
|-----------|----------|
| SIEM | Splunk, Sentinel, Elastic |
| EDR | CrowdStrike, SentinelOne, Defender |
| Intelligence | MISP, OpenCTI, The DFIR Report |
| Automation | Python, SOAR |
| Version control | Git |
| Testing | Atomic Red Team, VMs, breach and attack simulation |

| Pillar | Meaning |
|--------|---------|
| Creation | Research a technique, write logic, deploy |
| Tuning | Reduce false positives without creating blind spots |
| Management | Document, version, retire |

---

### Analyst Versus Detection Engineer

An analyst reacts to what the tools surface. A detection engineer decides beforehand what should surface, studying techniques before they are used against the organisation. The failed alerts in the room's opening scenario were all somebody's design choice, including what to ignore. Teams also often absorb automation, intelligence and hunting, because there is no standard scope.

---

### Q1: First flag?

THM{PR0ACT1V3_D3T3CT10N_3NG1N33R}

### Q2: Second flag?

THM{V3RS10N_C0NTR0L_1S_K3Y}

---

## Task 3: Detection Engineering Life Cycle

**Room Objective:**  
Treat detections as products.

### Key Learning

The cycle runs from prioritisation and threat research through data review, design, testing, deployment and maintenance. A failed test returns to design; a significant change in attacker behaviour restarts from research.

- **CREDO:** Creation, Review, Evaluation, Deployment, Operations
- **ADS (Alerting and Detection Strategy):** a template recording goal, ATT&CK technique, data sources and expected false positives

---

### Why Call It Engineering

A query that matches something bad once is not enough. It needs research behind it, validation against real data, accuracy testing, documentation, version control, monitoring for drift and revision. The two feedback loops matter: failed tests go back to design, and changed attacker behaviour restarts the research.

---

### What Each Stage Protects Against

Research prevents detecting the wrong thing, data review prevents rules on absent fields, design turns behaviour into logic, testing shows it fires, deployment under version control makes it reversible and maintenance stops it decaying.

---

### Q1: Third flag?

THM{D4T4_R3V13W_B3F0R3_D3S1GN}

### Q2: Fourth flag?

THM{P33R_R3V13W_B3F0R3_D3PL0Y}

### Insight

> [!TIP]
> The flags summarise two cheap gates that prevent most broken rules: check the data first, and have someone review before deploying.

---

## Task 4: Mentality of a Detection Engineer

**Room Objective:**  
Decide what is worth detecting.

### Key Learning

- **Detection gap:** attackers move first, so defenders narrow the gap but never close it
- You do not need to detect everything: an attack chains many techniques, and catching one step starts the response
- Attackers study published detections, test against EDRs and blend into normal activity
- **Durable detections** target what an attacker must do. Higher on the Pyramid of Pain (behaviour and TTPs) costs more to evade than hashes and IPs

| Measure | Question | Failure |
|---------|----------|---------|
| Precision | Of alerts fired, how many were real? | Analyst fatigue |
| Recall | Of real attacks, how many fired? | Silent false negatives |

---

### The Defender's Advantage

The attacker must succeed at several steps without being noticed; the defender needs to notice one. That is the argument for choosing a few durable detections over trying to cover everything. Renaming a binary defeats a name-based rule, but the underlying action (such as reading credential memory) is harder to avoid.

### A Worked Trade-off

Suppose a rule fires 100 times and 5 are real: precision is 5%. If there were 20 real events in total, recall is 25%. Narrowing the rule may raise precision while dropping the other real events, so both numbers need tracking from actual case outcomes. These figures are my own illustration.

---

### Where Evasion Comes From

Attackers read published detections, test against commercial products and know which events are usually forwarded. A technique can also be implemented several ways, so one rule rarely covers all of them.

---

### Q1: Fifth flag?

THM{PR3C1S10N_PR0BL3M_D3T3CT3D}

### Q2: Sixth flag?

THM{B3HAV10UR_0V3R_10CS}

### Insight

> [!TIP]
> False negatives are the worst case because nothing tells you they happened. Only testing or later discovery reveals them.

### Common Struggles

> [!WARNING]
> - Tuning for precision until recall disappears

---

## Task 5: Detection Engineering Challenges

**Room Objective:**  
Anticipate failure modes.

### Key Learning

| Challenge | Effect | Stage |
|-----------|--------|-------|
| Missing log sources | Rule never fires, silently | Data review |
| Parsing problems | Logic breaks on field names or timestamps | Design |
| Data volume trade-offs | Cost and speed | Data review |
| No test environment | Production is the test | Testing |
| Library decay | Obsolete noisy rules | Maintenance |
| Alert fatigue | Real alerts dismissed | Testing |
| TTP drift | Rules go blind to new variants | Research |
| Adjacent duties | Less time for detection | All |

Remedies: a data inventory mapping each detection to its log source, and a named owner and review date per rule.

---

### Treating Causes

Missing logs and parsing errors are silent, which makes them worse than noise: nothing indicates the rule is blind. A data inventory and automatic checks before deployment expose them. Decay and fatigue are ownership problems, addressed with a named owner, review date and performance data for retirement decisions.

---

### Q1: Seventh flag?

THM{D3_G03S_B3Y0ND_RUL3S}

### Q2: Eighth flag?

THM{D3T3CT10N_L1BR4RY_D3GR4D3S}

---

## Task 6: Conclusion

---

### Maintenance Is the Long Part

Deployment starts the operating life of a rule. Environments, attacker methods and log formats keep changing, so an untouched detection steadily loses value.

---

### Q1: Ready to create detections

No answer needed.

---

# Tools / Technologies Introduced

- SIEM, EDR, MISP, OpenCTI, Atomic Red Team, Git

---

# Cheat Sheet

| Before shipping a rule | Check |
|------------------------|-------|
| Data | Is the source collected and parsed? |
| Intent | Which technique does it cover? |
| Test | Did a simulation trigger it? |
| Noise | What are the expected false positives? |
| Ownership | Who reviews it, and when? |

---

# Reflection

This changed how I see an alert: as a design decision that can be wrong and can be improved.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Report noisy rules with evidence instead of silently closing
> - Turn post-incident misses into new test cases
