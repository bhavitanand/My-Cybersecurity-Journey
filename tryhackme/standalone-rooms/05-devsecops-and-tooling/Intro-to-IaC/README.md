<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-05-devsecops-and-tooling-intro-to-iac.svg" alt="Intro to IaC banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Intro to IaC

**Path:** Stand-alone room (DevSecOps)  
**Module Type:** Concept + Simulations  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introtoiac"><img src="https://cdn-images.tryhackme.com/room-icons/54c07dc780df0ff984a4b47d0e506780.png" width="110" alt="Intro to IaC room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/introtoiac"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

**Infrastructure as Code (IaC)** replaces hand-built servers and networks with code that describes them. The room covers why that matters, how to tell IaC tools apart, a lifecycle for the work, the part virtualisation plays and how on-premises and cloud approaches differ.

It covers:

- Repeatable, versionable and scalable infrastructure
- Declarative and imperative, agent-based and agentless, mutable and immutable
- Provisioning against configuration management
- The room's IaC lifecycle
- Hypervisor and container virtualisation
- On-premises and cloud-based IaC

> When infrastructure is code, a mistake is repeatable too

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | The Concept | Why IaC | ✔ |
| 3 | The Tools Part 1 | Declarative, imperative, agents | ✔ |
| 4 | The Tools Part 2 | Mutability, provisioning, configuration | ✔ |
| 5 | Lifecycle | Continual and repeatable phases | ✔ |
| 6 | Virtualisation and IaC | VMs, containers, orchestration | ✔ |
| 7 | On-Prem and Cloud | Differences and uses | ✔ |
| 8 | The Final Push | Simulation | ✔ |

---

# Key Concepts Covered (Module-Level)

- Desired state and idempotence
- Choosing tools by behaviour and purpose
- Versioning and rollback
- Disaster recovery from code

---

# The Big Picture

```mermaid
flowchart LR
    CODE["Code in version control<br/>desired state"] --> PROV["Provision<br/>Terraform, CloudFormation"]
    PROV --> INFRA[("Servers, networks, storage")]
    INFRA --> CONF["Configure<br/>Ansible, Puppet, Chef"]
    CONF --> RUN["Running environment"]
    RUN -->|monitor| CHG{"Problem or<br/>new need?"}
    CHG -->|change the code| CODE
    classDef code fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef tool fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef live fill:#2ea44f,stroke:#165c2b,color:#ffffff
    classDef ask fill:#bf8700,stroke:#7d5800,color:#ffffff
    class CODE code
    class PROV,CONF tool
    class INFRA,RUN live
    class CHG ask
```

---

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Intro to IaC))
    Introduction
      Objectives
    The Concept
      Why IaC
    The Tools Part 1
      Declarative, imperative, agents
    The Tools Part 2
      Mutability, provisioning, configuration
    Lifecycle
      Continual and repeatable phases
    Virtualisation and IaC
      VMs, containers, orchestration
    On-Prem and Cloud
      Differences and uses
    The Final Push
      Simulation
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand why IaC is needed, its tools and lifecycle, and where virtualisation fits.

---

### Q1: Ready to learn

No answer needed.

---

## Task 2: IaC - The Concept

**Room Objective:**  
Understand what problem IaC solves.

---

### Key Learning

Before IaC, teams racked servers, set up addressing, routing and firewalls, installed operating systems and software and planned disaster recovery by hand. IaC writes the **desired state** in code, and a tool builds and keeps it.

| Property | What it gives |
|----------|---------------|
| **Scalable** | More or fewer resources with one change |
| **Versionable** | History of changes, self-documentation and a way back to the last working version |
| **Repeatable** | Identical development, staging and production |

It also spreads knowledge across the team and supports CI/CD.

---

### Disaster Recovery

The room's worked example: IaC can rebuild a secondary site, automate backups and restores, switch services over, keep configuration consistent and scale up the recovery work.

---

### Q1: Characteristic that streamlines building staging and production?

Repeatable

### Q2: Characteristic that allows return to the last working version?

Versionable

### Q3: Characteristic that lets resources grow with demand?

Scalable

---

### Insight

> [!TIP]
> The repository becomes both the documentation and the way to rebuild

---

### Common Struggles

> [!WARNING]
> - Changing things by hand in the console, so the code no longer describes reality

---

## Task 3: IaC - The Tools Part 1

**Room Objective:**  
Tell tools apart by how they work.

---

### Declarative and Imperative

| | Declarative | Imperative |
|---|-------------|------------|
| You write | The end state (**what**) | The ordered steps (**how**) |
| Run it twice | Same result (idempotent) | May duplicate or break things |
| State | Compared against a state file | Commands run regardless |
| Examples | Terraform, CloudFormation, Pulumi, Puppet | Chef, also SaltStack and Ansible modes |

The room's analogy: imperative is a list of directions that only works from the expected starting point, declarative works out a route from wherever you are.

---

### Agent-based and Agentless

| | Agent-based | Agentless |
|---|-------------|-----------|
| Needs | Software on every managed system | SSH, WinRM or cloud APIs |
| Strengths | Finer control, more monitoring data, works with limited connectivity | Quick to set up, little upkeep, suits short-lived machines |
| Costs | Maintenance, sometimes extra open ports | Less control |
| Examples | Puppet, Chef, SaltStack | Terraform, CloudFormation, Pulumi, Ansible |

---

### Q1: Type that considers where you are and works out the route?

Declarative

---

### Insight

> [!TIP]
> Every agent is one more piece of privileged software to patch

---

### Common Struggles

> [!WARNING]
> - Assuming a script is safe to run again

---

## Task 4: IaC - The Tools Part 2

**Room Objective:**  
Compare mutable with immutable infrastructure, and provisioning with configuration.

---

### Mutable and Immutable

**Mutable** infrastructure is changed in place. It is cheap, but a half-failed update leaves a version nobody tested. **Immutable** infrastructure is never edited: a new copy is built, and the old one is removed only when the new one works.

```mermaid
flowchart TB
    subgraph M["Mutable"]
        direction LR
        m1["Server v1"] -->|update in place| m2["v1.5?<br/>partly updated"]
    end
    subgraph I["Immutable"]
        direction LR
        i1["Server v1"] -.kept until v2 passes.-> i2["New server v2"]
    end
    classDef old fill:#6e7781,stroke:#424a53,color:#ffffff
    classDef risk fill:#d1242f,stroke:#82071e,color:#ffffff
    classDef good fill:#2ea44f,stroke:#165c2b,color:#ffffff
    class m1,i1 old
    class m2 risk
    class i2 good
```

A critical database is the room's example where patching in place can be the safer choice.

---

### Provisioning and Configuration Management

Four jobs exist: provisioning infrastructure, managing it, installing software and maintaining software. One tool of each kind is usually combined.

| Tool | Kind | Style | Agent | Infrastructure |
|------|------|-------|-------|----------------|
| Terraform | Provisioning | Declarative | No | Immutable |
| Pulumi | Provisioning | Declarative | No | Immutable |
| CloudFormation | Provisioning (AWS) | Declarative | No | Immutable |
| Ansible | Configuration | Hybrid | Usually no | Mutable |
| Chef | Configuration | Imperative | Yes | Mutable |
| Puppet | Configuration | Declarative | Yes | Mutable |

Pulumi lets you use general-purpose languages. Chef calls its files recipes, grouped in cookbooks.

---

### Q1: Flag from the static site?

thm{l4b_C0mpl3x_co0rds}

---

### Insight

> [!TIP]
> Replacing a server also removes whatever an intruder left on it, along with the evidence

---

### Common Struggles

> [!WARNING]
> - Expecting one tool to provision and configure equally well

---

## Task 5: Infrastructure as Code Lifecycle

**Room Objective:**  
Follow the phases of IaC work.

---

### Key Learning

The room notes there is no agreed industry lifecycle and defines its own, with two kinds of phase.

| Continual (best practice) | Repeatable (create and configure) |
|---------------------------|-----------------------------------|
| Version control | Design |
| Collaboration | Define |
| Monitoring and maintenance | Test (lint, then a staging replica) |
| Rollback | Provision |
| Review and change | Configure |

```mermaid
flowchart LR
    DES[Design] --> DEF[Define] --> TST[Test] --> PRO[Provision] --> CFG[Configure]
    CFG --> MON["Monitor"]
    MON -->|failure| RB["Rollback"]
    MON -->|improve| REV["Review and change"] --> DES
    classDef rep fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef con fill:#2ea44f,stroke:#165c2b,color:#ffffff
    class DES,DEF,TST,PRO,CFG rep
    class MON,RB,REV con
```

Security is considered from design onwards, since even a poor scaling policy becomes an availability problem.

---

### Q1: Phases that guide development and configuration?

Repeatable

### Q2: Phases that keep best practice throughout?

Continual

### Q3: Continual phase that monitoring can trigger?

Rollback

---

### Insight

> [!TIP]
> A rollback plan only works if the previous version was saved and tested

---

### Common Struggles

> [!WARNING]
> - Skipping the test phase because the change looks small

---

## Task 6: Virtualisation and IaC

**Room Objective:**  
See why IaC depends on virtualisation.

---

### Key Learning

| Level | What is virtualised | Trade-off |
|-------|--------------------|-----------|
| Hypervisor (for example VMware) | Whole machines, each with its own OS | Flexible, slower to deploy |
| Container (for example Docker) | The operating system, shared kernel | Light and fast |

Virtualisation gives IaC scalability, resource isolation, snapshots and rollbacks, templates, multi-tenancy and portability.

---

### Working with Kubernetes

IaC can build the cluster, deploy onto it and set scaling policies. Terraform also understands dependencies, so it will not create a resource whose prerequisite failed. **Vagrant** (local development machines) and **OpenStack** (your own cloud) are the other examples.

---

### Q1: Virtualisation at operating system level?

Containerisation

### Q2: Virtualisation allowing several operating systems on one machine?

Hypervisor

### Q3: Use of IaC that stops one component starving the others?

Resource Isolation

### Q4: Orchestration software that automates rapid scaling?

Kubernetes

---

### Insight

> [!TIP]
> Templates copy good configuration and bad configuration equally well

---

### Common Struggles

> [!WARNING]
> - Treating a snapshot as a backup

---

## Task 7: On-Prem IaC vs Cloud-Based IaC

**Room Objective:**  
Choose between the two.

---

### Key Learning

| | On-premises | Cloud-based |
|---|-------------|-------------|
| Location | Your building or rented data centre space | A cloud provider |
| Typical tools | Ansible, Chef, Puppet | Terraform, CloudFormation, ARM templates, Deployment Manager |
| Resources | Physical hardware you maintain | Virtual, the provider runs the hardware |
| Scaling | Slow, bounded by what you bought | Elastic |
| Cost | Hardware and upkeep | Pay as you go |

On-premises keeps full control, which matters for data sovereignty and strict regulation. Cloud suits changing demand and global reach, such as video streaming, games or a sales weekend.

---

### Q1: Who handles the underlying cloud infrastructure?

cloud service provider

### Q2: Where does on-premises struggle when traffic rises?

scalability

---

### Insight

> [!TIP]
> The provider secures the hardware, the code you wrote is still yours to secure

---

### Common Struggles

> [!WARNING]
> - Leaving cloud resources running and being billed for them

---

## Task 8: IaC - The Final Push

**Room Objective:**  
A game: provision and configure defences quickly enough to protect the server.

---

### Q1: Flag from the simulation?

thm{1Nfr4StrUctUr3_Pr0}

---

# Tools / Technologies Introduced

- Terraform, Pulumi, AWS CloudFormation
- Ansible, Chef, Puppet, SaltStack
- Vagrant, OpenStack, Kubernetes

---

# Cheat Sheet

| Question | Answer to look for |
|----------|--------------------|
| What should exist? | Declarative code |
| Safe to run twice? | Idempotence |
| Change or replace? | Mutable or immutable |
| Build or set up? | Provisioning or configuration tool |

---

# Reflection

IaC moves risk into a repository. Whoever can change the code or read the state file can change or learn a great deal.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Treat changes to IaC repositories and pipelines as infrastructure changes and log them
> - Alert on drift between the code and the running environment
> - Protect state files, they can hold secrets
> - Use version history to find when a risky setting appeared
