<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-04-offensive-and-web-penetration-testing-frameworks.svg" alt="Penetration Testing Frameworks banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Penetration Testing Frameworks

**Path:** Stand-alone room (Offensive security methodology)  
**Module Type:** Theory with a scenario exercise  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/penetrationtestingframeworks"><img src="https://cdn-images.tryhackme.com/room-icons/5f04259cf9bf5b57aed2c476-1779119105504" width="110" alt="Penetration Testing Frameworks room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/penetrationtestingframeworks"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Without a framework a penetration test becomes a set of random checks. This room compares OSSTMM, OWASP WSTG, NIST SP 800-115, PTES and ISSAF, adds MITRE ATT&CK as a shared vocabulary, surveys specialist frameworks and practises choosing between them.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Why frameworks | ✔ |
| 2 | OSSTMM | Metrics | ✔ |
| 3 | OWASP WSTG | Web testing | ✔ |
| 4 | NIST SP 800-115 | Federal guidance | ✔ |
| 5 | PTES | Engagement flow | ✔ |
| 6 | ISSAF | Attack progression | ✔ |
| 7 | MITRE ATT&CK | Adversary behaviour | ✔ |
| 8 | Other frameworks | Specialist niches | ✔ |
| 9 | Choosing | Criteria | ✔ |
| 10 | Conclusion | Comparison | ✔ |

---

# Key Concepts Covered (Module-Level)

- Thoroughness, consistency, compliance, communication
- Phase structures of five frameworks
- Taxonomy versus methodology
- Selection by scope, regulation, measurability and team skill

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("PTES")
    n1("Choose by scope and rules")
    n2("OSSTMM")
    n3("OWASP")
    n4("NIST")
    n0 --> n1
    n2 --> n1
    n3 --> n1
    n4 --> n1
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c5
    class n2 c0
    class n3 c0
    class n4 c0
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Penetration Testing Frameworks))
    Introduction
      Why frameworks
    OSSTMM
      Metrics
    OWASP WSTG
      Web testing
    NIST SP 800-115
      Federal guidance
    PTES
      Engagement flow
    ISSAF
      Attack progression
    MITRE ATT&CK
      Adversary behaviour
    Other frameworks
      Specialist niches
    Choosing
      Criteria
    Conclusion
      Comparison
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Key Learning

A framework guides an engagement from scoping to remediation checks. It keeps coverage complete, results comparable across testers, aligned to regulation and understandable to clients.

---

### What Goes Wrong Without One

The room opens with a new engagement against an online retailer: web application, internal network and staff awareness. Without a method the tester chooses at random between scanning, testing the login page and sending phishing mail. Surfaces get missed, notes are not kept, results cannot be acted on and, worst, out-of-scope systems may be touched. The comparison offered is a building inspector who works through a code checklist.

---

### Q1: Which benefit would have prevented skipped mapping and undocumented scope?

Thoroughness

### Q2: Which benefit matters most to a HIPAA-bound client?

Compliance

---

## Task 2: OSSTMM

### Key Learning

From ISECOM (version 3): metrics over opinion. Five channels: human, physical, wireless, telecommunications, data networks. **Risk Assessment Values** balance attack surface against controls.

| Phase | Work |
|-------|------|
| Induction | Enumerate and verify |
| Interaction | Qualify and quantify exposure |
| Inquiry | Test escalation and access |
| Intervention | Quarantine, audit, enticement |

Reports use the STAR format. Rigorous and comparable, but hard to learn.

---

### Measurement as the Idea

Other frameworks produce judgements; OSSTMM tries to produce numbers that two testers could reproduce. Its five channels exist because a strong firewall is irrelevant if someone can walk into the server room or talk a help desk into a reset.

---

### A Worked OSSTMM Cycle

For a fictional finance firm: Induction lists and verifies assets such as VPN and mail hosts. Interaction counts exposure, for example how many services are reachable and how many accept unauthenticated connections. Inquiry tests whether that exposure yields access, in the example one customer reading others' statements. Intervention restricts the endpoint, reviews the wider access model and places a canary to test internal detection. A RAV near zero means controls roughly match exposure; a positive value shows residual risk.

---

### Q1: Metric balancing attack surface and controls?

Risk Assessment Values

### Q2: After Induction and Interaction, which phase?

Inquiry

---

## Task 3: OWASP WSTG

### Key Learning

Over 90 test cases in twelve categories, identified like `WSTG-INPV-01`, spread across the development life cycle: (1) before development, (2) definition and design, (3) development, (4) deployment, (5) maintenance. Thorough and current, with a risk of checklist thinking.

---

### Testing Across the Life Cycle

The guide is not only a penetration test checklist. Requirements are set before coding, threats modelled at design, code reviewed during development, configuration verified at deployment and tests repeated after changes.

---

### Q1: Identifier for input validation tests?

WSTG-INPV

### Q2: Phase number for just-coded features before deployment?

3

---

## Task 4: NIST SP 800-115

### Key Learning

Technical guide to security testing, broader than penetration testing. Phases: **Planning**, **Execution**, **Post-testing**. Execution techniques move from low to high impact:

1. Review (documents, rules, configurations)
2. Target identification and analysis
3. Target vulnerability validation
4. Penetration testing

Flexible and credible; it is guidance and enforces nothing.

---

### Findings That Can Be Acted On

The standard expects more than naming a flaw: which part is affected, what data is at risk, which control failed and how to fix it. Not every assessment needs to reach exploitation.

---

### Passive to Active

The four execution techniques form a ladder from low to high impact. Reviewing rules and configurations changes nothing; identification touches hosts; validation proves a scanner finding is real; penetration testing chains findings to show reach. Planning must also settle who is told about a critical finding mid-test, permitted hours and emergency stop conditions.

---

### Q1: Technique category before exploiting 15 scanner findings?

Target vulnerability validation

---

## Task 5: PTES

### Key Learning

Seven phases mirroring a real engagement: pre-engagement, intelligence gathering, threat modelling, vulnerability analysis, exploitation, post-exploitation, reporting (executive and technical). Practical but dated in tool guidance.

---

### Where PTES Spends Effort

Scoping gets detail because it is where disputes start. Threat modelling chooses which assets and paths deserve effort, and post-exploitation turns access into business impact.

---

### The PTES Walkthrough

For a healthcare client: scope and a written authorisation letter, then intelligence from job adverts and certificate logs, then a threat model naming the patient database as the main asset with two likely paths, then verified weaknesses, purposeful exploitation, measurement of what records were reachable, and a report split between leadership and technical readers.

---

### Q1: Phase number for scope and authorisation?

1

---

## Task 6: ISSAF

### Key Learning

From OISSG, last draft around 2006, unmaintained. Three phases (planning, assessment, reporting and cleanup). The assessment's nine steps: information gathering, network mapping, vulnerability identification, penetration, access and privilege escalation, further enumeration, lateral movement, maintaining access, covering tracks.

---

### Why the Order Matters

The nine steps divide naturally: the first three are study, the next four are active compromise and the last two concern staying and hiding. Reporting and cleanup then remove test artefacts and temporary accounts.

---

### Q1: Ninth step?

Covering tracks

### Insight

> [!TIP]
> Study it for the progression, not its tool advice. Modern engagements show how access could persist or logs be missing rather than tampering with them.

---

## Task 7: MITRE ATT&CK

### Key Learning

A knowledge base of observed adversary behaviour, not a testing method. Columns are tactics (why), entries are techniques and sub-techniques (how). Mapping findings lets the client check detection for each behaviour.

| Finding | Technique |
|---------|-----------|
| Spearphishing attachment | T1566.001 |
| Exploited public application | T1190 |
| Cached credential extraction | T1003 |
| Reuse of authentication material | T1550 |
| Collection from repositories | T1213 |

---

### A Medical Dictionary, Not a Procedure

ATT&CK names what was done so that findings from any method can be compared with real adversary behaviour and with existing detections.

---

### Q1: What do columns represent?

Tactics

### Q2: What do the rows in a column represent?

Techniques

### Q3: ID for exploiting a public-facing application?

T1190

---

## Task 8: Other Notable Frameworks

### Key Learning

| Framework | Use |
|-----------|-----|
| WASC Threat Classification | Older web threat taxonomy |
| CSA Cloud Controls Matrix | Cloud controls assessment |
| OWASP MASTG (with MASVS) | Mobile testing |
| PCI DSS Req. 11.4 | Mandatory testing for cardholder data, at least yearly and after significant change, including segmentation |
| CBEST | Intelligence-led testing for UK finance |

---

### Regulation Versus Guidance

PCI DSS is an obligation with its own frequency and segmentation checks; NIST 800-115 is advice; CBEST is regulator-backed and starts from threat intelligence about the specific institution.

---

### Q1: Governs a European retailer taking card payments?

PCI DSS Penetration Testing Guidelines

### Q2: For an iOS banking app?

OWASP Mobile Application Security Testing Guide

### Q3: For assessing AWS controls without a pentest?

CSA Cloud Controls Matrix

---

## Task 9: Choosing the Right Framework

### Key Learning

Ask about target type, regulation, whether results must be measurable over time, and team expertise. Engagements often combine a primary method with supplements.

---

### Combining Frameworks

A hospital portal might use PTES for flow, WSTG for the web part and ATT&CK for reporting. A mobile banking application needs both mobile test cases and card industry requirements. Regulation takes precedence over preference.

---

### Q1: US federal internal network assessment?

NIST SP 800-115

### Q2: Web, mobile and payment regulation acronyms?

WSTG, MASTG, PCI DSS

---

## Task 10: Conclusion

---

### Strengths and Limits Side by Side

| Framework | Strength | Limit |
|-----------|----------|-------|
| OSSTMM | Measurable | Learning curve |
| WSTG | Concrete test cases | Checklist habit |
| SP 800-115 | Credible and flexible | Not enforced |
| PTES | Follows real workflow | Ageing guidance |
| ISSAF | Clear progression | Unmaintained |
| ATT&CK | Shared language | Not a method |

---

### Q1: Flag from the scenario page?

THM{pen-test-fr4m3work5}

### Q2: Finished

No answer needed.

---

# Tools / Technologies Introduced

- OSSTMM, WSTG, SP 800-115, PTES, ISSAF, ATT&CK, MASTG, CCM, CBEST

---

# Cheat Sheet

| Need | Pick |
|------|------|
| Repeatable metrics | OSSTMM |
| Web | WSTG |
| Federal | SP 800-115 |
| General engagement | PTES |
| Shared language | ATT&CK |
| Mobile | MASTG |
| Cards | PCI DSS |

---

# Reflection

ATT&CK is the bridge to my side: a report with technique IDs can be turned straight into detection checks.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Ask testers to include technique IDs and timestamps
> - Compare each to alerts that did or did not fire
