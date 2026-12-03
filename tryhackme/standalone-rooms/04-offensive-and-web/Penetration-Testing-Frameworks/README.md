# TryHackMe Room: Penetration Testing Frameworks

**Path:** Stand-alone room (Offensive security methodology)  
**Module Type:** Theory with a scenario exercise  
**Difficulty:** Easy  
**Status:** Completed  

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

Study it for the progression, not its tool advice. Modern engagements show how access could persist or logs be missing rather than tampering with them.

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

- Ask testers to include technique IDs and timestamps
- Compare each to alerts that did or did not fire
