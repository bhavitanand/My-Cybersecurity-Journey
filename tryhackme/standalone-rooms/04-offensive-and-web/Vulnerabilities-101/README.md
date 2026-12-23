<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-04-offensive-and-web-vulnerabilities-101.svg" alt="Vulnerabilities 101 banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Vulnerabilities 101

**Path:** Stand-alone room (Vulnerability research)  
**Module Type:** Theory with guided research  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/vulnerabilities101"><img src="https://cdn-images.tryhackme.com/room-icons/d30e917f1945d3e25592ee34805bb900.png" width="110" alt="Vulnerabilities 101 room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/vulnerabilities101"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

What a vulnerability is, the main categories, how severity and risk are scored, where to look them up, and how a small information leak can lead to a serious exploit.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Scope | ✔ |
| 2 | Vulnerabilities | Categories | ✔ |
| 3 | Scoring | CVSS and VPR | ✔ |
| 4 | Databases | NVD, Exploit-DB | ✔ |
| 5 | Finding example | Version disclosure | ✔ |
| 6 | Showcase | ACKme | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Weakness, exploit, proof of concept
- Five categories
- Severity versus risk
- CVE identifiers
- Chaining findings

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Weakness")
    n1("CVE")
    n2("Proof of concept")
    n3("Exploit")
    n4("Severity score")
    n5("Risk in context")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n1 --> n4
    n4 --> n5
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
    class n4 c3
    class n5 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Vulnerabilities 101))
    Introduction
      Scope
    Vulnerabilities
      Categories
    Scoring
      CVSS and VPR
    Databases
      NVD, Exploit-DB
    Finding example
      Version disclosure
    Showcase
      ACKme
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### Why Research Is a Core Skill

Much of testing is knowing which resource answers the question in front of you.

---

### Q1: Read

No answer needed.

---

## Task 2: Introduction to Vulnerabilities

### Key Learning

A weakness in design, implementation or behaviour that can be exploited.

| Category | Example |
|----------|---------|
| Operating system | Privilege escalation |
| Misconfiguration | Exposed customer data |
| Weak or default credentials | admin/admin |
| Application logic | Authentication that allows impersonation |
| Human factor | Phishing |

---

### Many Definitions, One Idea

NIST phrases it as a weakness in a system, procedure, control or implementation that a threat source could exploit. Note that this includes procedures and controls, not only code.

---

### Where Flaws Come From

Poor design and unforeseen user behaviour are both sources. Operating system flaws tend to end in privilege escalation, which is why they are valuable after an initial foothold.

---

### Q1: A user account upgraded to administrator?

Operating system

### Q2: Login bypass using cookies?

Application logic

---

## Task 3: Scoring (CVSS and VPR)

### Key Learning

Not everything can be patched, and only a small share is ever exploited (the room cites about 2%).

| | CVSS | VPR |
|-|------|-----|
| By | Open framework (2005; room covers 3.1) | Tenable, commercial |
| Measures | Severity | Risk to your organisation |
| Changes over time | Rarely | Often |
| Bands | None 0, Low 0.1-3.9, Medium 4.0-6.9, High 7.0-8.9, Critical 9.0-10 | Same without None, Low from 0.0 |

CVSS has since reached version 4.0, which the room text described as a draft.

---

### What Goes Into a Score

CVSS considers ease of exploitation, exploit availability and effect on confidentiality, integrity and availability, which needs a calculator. Its criticisms are that it measures severity, not priority, and that scores rarely change after publication. VPR weighs relevance and changes as a vulnerability ages, but sits inside a commercial product and gives less weight to the CIA impact.

---

### Why Prioritise

Fixing everything is neither possible nor worthwhile. Management means evaluating, categorising and remediating, aiming effort at what is most dangerous and most likely to be used. The room cites that only about 20% of vulnerabilities have an exploit available, and about 2% are ever exploited.

### Same Flaw, Different Numbers

Because the methods differ, one vulnerability gets different CVSS and VPR scores, so a score should always be quoted with its system. VPR is said to weigh more than 150 factors.

---

### Q1: Year CVSS was first published?

2005

### Q2: Framework assessing risk to the organisation?

VPR

### Q3: Free and open framework?

CVSS

### Insight

> [!TIP]
> A critical score on software you do not run is no risk to you; a medium on an exposed, actively exploited system may be urgent.

---

## Task 4: Vulnerability Databases

### Key Learning

- **NVD** lists CVEs (`CVE-YEAR-ID`; WannaCry used CVE-2017-0144)
- **Exploit-DB** is searchable by product and version and holds proofs of concept

---

### Choosing a Database

NVD is authoritative for what has been assigned a CVE but is awkward for "what affects this product version". Exploit-DB is organised by product and version and shows proof of concept code.

| Term | Meaning |
|------|---------|
| Vulnerability | The weakness |
| Exploit | What uses it |
| Proof of concept | Demonstration that it can be used |

---

### Using the Databases

NVD can be filtered by category and month and shows the steady volume of new entries. Exploit-DB is searched by software name, author and version, which matches the question asked during an assessment.

---

### Q1: CVEs published in July 2021?

1585

### Q2: Author of Exploit-DB?

OffSec

---

## Task 5: Finding a Vulnerability

**Key Learning:** A version string (Apache Tomcat 9.0.17 in the example) leads to a search for matching exploits.

---

### Chaining

A small finding rarely stops there. A version disclosure is low severity alone, but it narrows the search to exploits that fit, which can lead to something serious.

---

### Q1: What type of vulnerability gave the name and version?

Version disclosure

---

## Task 6: Showcase

---

### Supervised Practice

The final showcase follows a senior tester through an engagement, linking an observation to research and then to impact.

---

### Q1: Flag after following the ACKme engagement?

THM{ACKME_ENGAGEMENT}

---

## Task 7: Conclusion

### Q1: Continue

No answer needed.

---

# Tools / Technologies Introduced

- NVD, Exploit-DB, CVSS calculator, VPR

---

# Cheat Sheet

| Prioritise by | Ask |
|---------------|-----|
| Presence | Do we run it? |
| Exposure | Is it reachable? |
| Exploitation | Is it being used now? |
| Impact | What does it hold? |

---

# Reflection

The scoring comparison is the lesson to carry into triage.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Correlate exploit alerts with actual versions on the asset
> - Suppress version banners
