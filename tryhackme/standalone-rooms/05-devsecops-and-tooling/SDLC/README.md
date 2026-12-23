<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-05-devsecops-and-tooling-sdlc.svg" alt="SDLC banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: SDLC

**Path:** Stand-alone room (DevSecOps)  
**Module Type:** Theory with a management simulation  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/sdlc"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735574713853" width="110" alt="SDLC room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/sdlc"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

The Software Development Lifecycle standardises how software is built. The room walks through its phases, the CALMS view of DevOps adoption, the delivery metrics teams watch and a factory simulation about allocating effort.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | SDLC | Phases and models | ✔ |
| 3 | Phases Part 1 | Plan to build | ✔ |
| 4 | Phases Part 2 | Test to maintain | ✔ |
| 5 | CALMS | Adoption | ✔ |
| 6 | DevOps Metrics | Measurement | ✔ |
| 7 | Production of the Droids | Simulation | ✔ |

---

# Key Concepts Covered (Module-Level)

- Six to eight phases
- Requirements and design documents (SRS, architecture review)
- Test cases, environments and execution
- Waterfall, Agile, DevOps
- Delivery and recovery metrics

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Plan")
    n1("Requirements")
    n2("Design")
    n3("Build")
    n4("Test")
    n5("Deploy")
    n6("Maintain")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
    n5 --> n6
    n6 --> n0
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c2
    class n4 c3
    class n5 c4
    class n6 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((SDLC))
    Introduction
      Objectives
    SDLC
      Phases and models
    Phases Part 1
      Plan to build
    Phases Part 2
      Test to maintain
    CALMS
      Adoption
    DevOps Metrics
      Measurement
    Production of the Droids
      Simulation
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### Aim

The room covers the framework, its phases, how security is added and the secure variant of the lifecycle.

---

### Q1: Ready to start

No answer needed.

---

## Task 2: SDLC

### Key Learning

A framework of tasks per stage, aiming for quality, predictable outcomes and cost and deadline control. Phases: planning, requirements definition, design and prototyping, development, testing, deployment, operations and maintenance. Teams split or merge them.

---

### What Standardising Buys

Defined tasks per phase can be measured and tracked, which keeps projects on schedule and budget and lets later projects reuse the process.

---

### Phases and Models

The phase list is not fixed. A team that tests during every development step may fold testing into development, which is the shape security-minded work tends to take. The model chosen (Waterfall, Agile or DevOps) decides how often the phases repeat, not whether the work in them is needed.

---

### Q1: How many phases (X-Y)?

6-8

---

## Task 3: Phases Part 1

### Key Learning

| Phase | Output |
|-------|--------|
| Planning (feasibility) | Scope, purpose, resources, schedule |
| Requirements | What it must do; SRS document |
| Design and prototyping | Interfaces, architecture, platform, communication, security measures |
| Development | Code and documentation, with secure coding guidance |

---

### Documents Between Phases

The requirements specification records what must be built; design turns it into structures, interfaces and plans for operating and maintaining it. An architecture review record keeps teams aligned, for instance when an API involves front end, back end and authentication teams.

---

### Planning Protects Everything After

Planning sets scope and boundaries early enough that problems surface before they cost much, and identifies the resources needed, which matters most when there is a market date. Requirements work then lists what the prototype must do, weighs alternatives and studies the end user. Design choices include user and system interfaces, network and database needs, platform, communication method and protections such as encrypted traffic and safe credential storage.

---

### Q1: Phase determining the first prototype idea?

Requirements definition

### Q2: "Feasibility stage"?

Planning

### Q3: When are user interfaces and network requirements outlined?

Design and prototyping

### Insight

> [!TIP]
> Security requirements are cheapest to add before design is fixed.

---

## Task 4: Phases Part 2

### Key Learning

Testing has its own cycle: design repeatable cases, set up a realistic environment, execute, report and regression test. Deployment can be automated (Netlify, Argo CD) and should support rollback. Operations handles user-reported issues, with standard tooling, automation and "as code" configuration that itself needs securing.

---

### Testing Qualities

Test cases should be simple, unique, identifiable and repeatable, and run in an environment that matches how users actually use the product. Regression testing confirms fixes did not break anything else.

---

### Deployment and Operations

Deployment tools automate rollout to all or selected machines, including steps such as restarts, and make rollback possible. In operations the priority shifts from development speed to stability, with self-service for developers, standard tooling and automation of routine tasks. Defining infrastructure as code means that code must be stored, versioned and secured like any other.

---

### The Testing Sub-Cycle

| Step | Concern |
|------|---------|
| Case design | Core functions first, within the time available |
| Environment | Hardware, software, data and network matching real users |
| Execution | Report bugs, compare performance with requirements, retest |

Automation is what keeps coverage up as the number of cases grows. Self-service tooling in operations only works if the tooling is standardised and compliant, and automated provisioning has a security benefit: it can be logged and alerted on.

---

### Q1: Phase handling end-user bugs?

Operations and maintenance

### Q2: Phase releasing new versions?

Deployment

### Q3: Phase ensuring requirements are met?

Testing

---

## Task 5: CALMS

### Key Learning

| Letter | Meaning |
|--------|---------|
| Culture | Small increments, everyone adapts |
| Automation | Repeatable integration, configuration as code |
| Lean | Small tasks, early versions, feedback |
| Measurement | Metrics driving improvement |
| Sharing | Joint responsibility |

---

### Why Culture Comes First

Moving from one large release to short sprints changes how product, quality and operations teams work, not only developers. Automation usually starts at delivery and extends to integration as teams mature, and configuration as code can strip verbose errors and developer shortcuts from production builds.

---

### Lean and Sharing

Lean prefers an early, small version that improves with user feedback over a late perfect one. Sharing makes development and operations jointly responsible for the result, which is also the argument for sharing security responsibility.

---

### Q1: What does CALMS stand for?

Culture, Automation, Lean, Measurement, Sharing

---

## Task 6: DevOps Metrics

### Key Learning

Mean time to production, deployment frequency and speed, lead time, change failure rate, mean time to recover. Different teams mean different things by "risk"; learning theirs helps security win support.

---

### Measurements as Evidence

Showing a metric improving over time is how a security change earns support.

---

### What Each Metric Answers

| Metric | Question |
|--------|----------|
| Mean time to production | How long from commit to deployed? |
| Deployment frequency | How often does code reach production? |
| Change failure rate | What share of releases need a fix afterwards? |
| Mean time to recover | How long to restore service? |

Small batches and automated tests improve both speed and failure rate. Failures caught before release are not counted in the failure rate. Recovery means either a fast fix or a rollback, and depends on monitoring and on operations having the permissions to act.

---

### Q1: Two metrics for deployment agility?

Deployment speed and frequency

### Q2: Rate showing whether code meets security requirements?

Failure rate

### Q3: Measurement of recovery time?

MTTR

---

## Task 7: Production of the Droids

**Key Learning:** Allocate budget, developers and sprints across phases. Brooks's law: adding people to a late project makes it later.

---

### The Management Lesson

Spreading effort across phases matters more than adding people. Too little testing or maintenance undermines output even with many developers.

---

### Q1: Flag after doubling the investment?

THM{Ruler.of.the.SDLC.Droids}

---

# Tools / Technologies Introduced

- Netlify, Argo CD, Terraform, Ansible, Vagrant

---

# Cheat Sheet

| Phase | Security activity |
|-------|-------------------|
| Requirements | Security requirements |
| Design | Threat modelling |
| Development | Secure coding, review |
| Testing | SAST, DAST, pentest |
| Operations | Patching, monitoring |

---

# Reflection

The last table connects this room to the SSDLC, SAST and DAST rooms in the Security Engineer path.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Deployment records help explain whether a spike of errors is a release or an attack
> - Rollback capability is also a containment option
