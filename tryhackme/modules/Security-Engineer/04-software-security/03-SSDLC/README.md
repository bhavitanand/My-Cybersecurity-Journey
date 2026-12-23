<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-04-software-security-03-ssdlc.svg" alt="SSDLC banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: SSDLC

**Path:** Security Engineer  
**Module Type:** Concept (Secure Development Lifecycle)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/securesdlc"><img src="https://cdn-images.tryhackme.com/room-icons/dc3dd894bab489096b17750748245e2d.png" width="110" alt="SSDLC room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/securesdlc"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room builds security into **every phase** of software development.

It covers:

- Why early is cheaper
- Security posture and the processes to add
- Risk assessment and threat modelling
- SAST, DAST, IAST, RASP and SCA
- Vulnerability assessment, penetration testing and maturity models

> A design discussion is cheap; a **redesign** after a penetration test is not

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | What is SSDLC? | Cost of late fixes | ✔ |
| 3 | Implementing SSDLC | Posture and processes | ✔ |
| 4 | Risk Assessment | Qualitative and quantitative | ✔ |
| 5 | Threat Modelling | STRIDE, DREAD, PASTA | ✔ |
| 6 | Secure Coding | Testing tools | ✔ |
| 7 | Security Assessments | Assessment against pentest | ✔ |
| 8 | SSDLC Methodologies | SDL, S-SDLC, SAMM, BSIMM | ✔ |
| 9 | Secure Space Lifecycle | Exercise | ✔ |

---

# Key Concepts Covered

- Shift security left
- Match each activity to a phase
- Complementary testing methods
- Maturity models

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Plan")
    n1("Requirements")
    n2("Design")
    n3("Code")
    n4("Test")
    n5("Operate")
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
  root((SSDLC))
    Introduction
      Objectives
    What is SSDLC?
      Cost of late fixes
    Implementing SSDLC
      Posture and processes
    Risk Assessment
      Qualitative and quantitative
    Threat Modelling
      STRIDE, DREAD, PASTA
    Secure Coding
      Testing tools
    Security Assessments
      Assessment against pentest
    SSDLC Methodologies
      SDL, S-SDLC, SAMM, BSIMM
    Secure Space Lifecycle
      Exercise
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: What is SSDLC?

**Room Objective:**  
Understand why security moves earlier.

---

### Key Learning

- Security is built into **every phase** of development
- Each phase has its own security activity
- Early fixes are far cheaper than late ones

---

Testing only at the end finds flaws late. The IBM study the room cites puts the cost of a fix at 6 times the design-phase cost during implementation, 15 times during testing and up to 100 times in maintenance.

---

### Q1: How much more does it cost to identify vulnerabilities during the testing phase?

`15`

> [!NOTE]
> **Explanation:**  
> Fifteen times the cost of finding them in design.

---

### Insight

> [!TIP]
> Finding a flaw late costs far more

---

### Common Struggles

> [!WARNING]
> - Treating security as a final test

---

## Task 3: Implementing SSDLC

**Room Objective:**  
Start from where you are.

---

### Key Learning

- Start by understanding the current security posture
- Gap analysis shows what is missing
- Plan requirements before tooling

---

First understand your **security posture** with a gap analysis, then set achievable goals (software security initiatives), formalise processes and train engineers before enforcing tools.

| Process | Phase |
|---------|-------|
| Risk assessment | Planning and requirements |
| Threat modelling | Design |
| Code review and scanning | Development |
| Security assessments | Testing, operations and maintenance |

---

Before adding anything, understand the current **security posture**:

1. **Gap analysis:** which policies (what we do) and procedures (how) exist and work
2. **Software Security Initiatives:** realistic goals with metrics, such as a secure coding standard
3. **Formalise** the processes, with a period for engineers to adjust before enforcing
4. **Train** and tool up, ideally before the tool is onboarded

---

### Q1: What should you understand before implementing Secure SDLC processes?

`Security Posture`

> [!NOTE]
> **Explanation:**  
> You need to know your current state and gaps.

---

### Q2: During which stages should you perform a Risk Assessment?

`Planning and Requirements`

> [!NOTE]
> **Explanation:**  
> Security requirements are gathered with functional ones.

---

### Q3: What should be carried out during the design phase?

`Threat Modelling`

> [!NOTE]
> **Explanation:**  
> Design flaws can be found before code is written.

---

### Insight

> [!TIP]
> Requirements are where security is cheapest to add

---

### Common Struggles

> [!WARNING]
> - Adding tools before setting requirements

---

## Task 4: Risk Assessment

**Room Objective:**  
Rate risk in words or numbers.

---

### Key Learning

- Risk = severity x likelihood; qualitative or quantitative
- Qualitative uses ratings, quantitative uses figures
- Reassess as the design changes

---

Assume the software will be attacked, then weigh data value, dependencies, users affected, attack complexity and exposure, and agree what level is acceptable.

```text
Qualitative:  Risk = Severity x Likelihood
Quantitative: ALE = loss per event x number of customers x ARO
```

The room's example: 20,000 dollars per customer, 100 customers and an ARO of 0.001 give an ALE of 2,000 dollars, so a control costing less than that is not overspending.

---

Start by assuming the software **will be attacked** and consider what motivates the attacker: the value of the data, the security of suppliers the code depends on, who the clients are and how widely it is distributed. Then agree an acceptable level of risk. The room's trade off is a data loss costing millions against removing every bug for perhaps $40,000. **Risk evaluation** looks at the worst case.

---

### Q1: What is a formula to assign a Qualitative Risk level?

`Severity x Likelihood`

> [!NOTE]
> **Explanation:**  
> Impact combined with probability.

---

### Q2: Which type of Risk Assessment assigns numerical values to determine risk?

`Quantitative Risk Assessment`

> [!NOTE]
> **Explanation:**  
> It uses numbers instead of bands.

---

### Insight

> [!TIP]
> Ranking risks decides where effort goes

---

### Common Struggles

> [!WARNING]
> - Treating all findings as equal

---

## Task 5: Threat Modelling

**Room Objective:**  
Choose a method for the design phase.

---

### Key Learning

- STRIDE, DREAD and PASTA structure the thinking
- Done during design with a diagram of data flows
- Each threat gets a mitigation or acceptance

---

- **STRIDE:** apply six threat types to each element of a data flow diagram
- **DREAD:** score damage, reproducibility, exploitability, affected users and discoverability from 0 to 10
- **PASTA:** seven stages linking threats to business objectives

More detail is in [Threat Modelling](../../02-threats-and-risks/02-Threat-Modelling).

---

Threat modelling fits the **design phase**, before code is written. **STRIDE** (Microsoft) is applied to each node of a data flow diagram:

| Letter | Threat | Property broken |
|--------|--------|----------------|
| S | Spoofing | Authentication |
| T | Tampering | Integrity |
| R | Repudiation | Accountability |
| I | Information disclosure | Confidentiality |
| D | Denial of service | Availability |
| E | Elevation of privilege | Authorisation |

DREAD and PASTA are the other methods the room names.

---

### Q1: What threat modelling methodology assigns a rating system based on risk probability?

`DREAD`

> [!NOTE]
> **Explanation:**  
> It scores each threat.

---

### Q2: What threat modelling methodology is built upon the CIA triad?

`STRIDE`

> [!NOTE]
> **Explanation:**  
> Its categories extend CIA.

---

### Q3: What threat modelling methodology helps align technical requirements with business objectives?

`PASTA`

> [!NOTE]
> **Explanation:**  
> It starts from business objectives.

---

### Insight

> [!TIP]
> Do it during design

---

### Common Struggles

> [!WARNING]
> - Modelling after the code is written

---

## Task 6: Secure Coding

**Room Objective:**  
Pick the right testing tool for the stage.

---

### Key Learning

- Code review plus SAST and DAST
- SAST runs without executing, DAST against a running app
- Reviews catch logic that tools miss

---

| Tool | Method | When |
|------|--------|------|
| SAST | White box, reads source | From the first code |
| SCA | Checks third-party dependencies | Throughout |
| DAST | Black box, attacks the running app | Test or staging |
| IAST | Grey box, agent inside the running app, gives the line | Test |
| RASP | Inside the app, blocks attacks | Production |

Code review can be manual (thorough) or automated (fast). Use more than one tool and avoid blocking developers without support.

---

**Static** analysis reads source code without running it and finds implementation bugs. **Dynamic** analysis watches the running program. **SAST** is automated, white box static testing. Manual review goes line by line and needs conversation with the developers to understand intent; reviewing during development is cheaper than patching later.

---

### Q1: Is it recommended to use SAST at the beginning of the SDLC? (y/n)

`y`

> [!NOTE]
> **Explanation:**  
> It needs no running application.

---

### Q2: Which type of code analysis uses the black-box method?

`DAST`

> [!NOTE]
> **Explanation:**  
> It has no view of the source.

---

### Q3: Which type of code analysis uses the white-box method?

`SAST`

> [!NOTE]
> **Explanation:**  
> It analyses the source directly.

---

### Insight

> [!TIP]
> SAST reads code, DAST tests the running app

---

### Common Struggles

> [!WARNING]
> - Swapping the two

---

## Task 7: Security Assessments

**Room Objective:**  
Tell assessment from penetration testing.

---

### Key Learning

- Vulnerability assessment lists, penetration testing proves
- Assessments are broad, tests are deep
- Scope and permission come first

---

| | Vulnerability assessment | Penetration test |
|---|-------------------------|------------------|
| Does | Finds, mostly with scanners | Validates and exploits |
| Cost and time | Lower | Higher |
| Weakness | No proof of real impact | Needs planning |

---

| | Vulnerability assessment | Penetration test |
|-|-------------------------|------------------|
| Goal | Find weaknesses | Validate and exploit them |
| Method | Mostly automated (OpenVAS, Nessus) | Manual testing on top of scanning |
| Output | List with severity ratings | Demonstrated impact and countermeasures |

A finding that looks low risk alone can matter when it gives leverage for something bigger.

---

### Q1: Which form of assessment is more budget-friendly and takes less time?

`Vulnerability Assessment`

> [!NOTE]
> **Explanation:**  
> It is largely automated.

---

### Q2: Which type of assessment identifies vulnerabilities and attempts to exploit them?

`Penetration Testing`

> [!NOTE]
> **Explanation:**  
> Exploitation shows the real risk.

---

### Q3: When do you typically carry out Vulnerability Assessments or Pentests?

`Operations & Maintenance`

> [!NOTE]
> **Explanation:**  
> The system has all its parts working.

---

### Insight

> [!TIP]
> They answer different questions

---

### Common Struggles

> [!WARNING]
> - Calling a scan a pentest

---

## Task 8: SSDLC Methodologies

**Room Objective:**  
Know the named approaches.

---

### Key Learning

- SDL, SAMM and BSIMM are established models
- Each model describes activities and maturity
- Choose what suits the organisation's size

---

- **Microsoft SDL:** mandatory security activities by phase (training, requirements, metrics, threat modelling, cryptography standards, third-party risk, approved tools, testing, response). Principles: secure by design, by default, in deployment, and communications
- **OWASP S-SDLC:** agile security sprints as quality gates, built on **SAMM**, a maturity model tailored to your risks
- **BSIMM:** observes what real security programmes do, as a comparison

---

The room names Microsoft's **SDL**, OWASP's S-SDLC and **Software Security Touchpoints**. Microsoft's principles are secure by **design**, by **default**, in **deployment**, plus **communications**. SDL is a set of mandatory activities grouped by development phase, with training measured and metrics before and after release.

---

### Q1: What methodology follows a set of mandatory procedures embedded in the SDLC?

`Microsoft SDL`

> [!NOTE]
> **Explanation:**  
> Teams must complete its activities.

---

### Q2: What Maturity Model helps you measure tailored risks facing your organisation?

`SAMM`

> [!NOTE]
> **Explanation:**  
> OWASP's model is shaped around the organisation's own risks.

---

### Q3: What maturity model acts as a measuring stick to determine your security posture?

`BSIMM`

> [!NOTE]
> **Explanation:**  
> It compares you with others.

---

### Insight

> [!TIP]
> SAMM and BSIMM help measure maturity

---

### Common Struggles

> [!WARNING]
> - Copying a model without adapting it

---

## Task 9: Secure Space Lifecycle

**Room Objective:**  
Place each process in its phase.

---

### Key Learning

- Apply the phases to a scenario
- Place each activity in the phase where it belongs
- Security continues after release

---

A game that asks which secure process belongs at each stage.

---

### Q1: What is the flag?

`THM{D0-A-Barr3l-R011}`

> [!NOTE]
> **Explanation:**  
> Shown after placing the processes correctly.

---

### Insight

> [!TIP]
> The tools matter less than whether their findings reach developers early enough to act

---

### Common Struggles

> [!WARNING]
> - Remembering which phase each activity belongs to
> - Mixing up SAMM and BSIMM
> - Treating a scan as a penetration test

---

# Tools / Technologies Introduced

- SAST, DAST, IAST, RASP, SCA
- Microsoft SDL, OWASP SAMM, BSIMM

---

# SSDLC Cheat Sheet

| Phase | Security activity |
|-------|-------------------|
| Requirements | Risk assessment |
| Design | Threat modelling |
| Code | Review, SAST, SCA |
| Test | DAST, IAST |
| Operate | Pentest, assessment, RASP |

---

# Reflection

The room tied together risk, threat modelling and testing that I had met separately.

> **Assess → Model → Code → Test → Operate**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Dependency inventories from SCA speed up response to a new library flaw
> - RASP and application logs add detection inside the app
> - Incidents should feed back into requirements
