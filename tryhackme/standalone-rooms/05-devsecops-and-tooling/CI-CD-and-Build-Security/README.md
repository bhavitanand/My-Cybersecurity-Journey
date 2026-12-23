<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-05-devsecops-and-tooling-ci-cd-and-build-security.svg" alt="CI/CD and Build Security banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: CI/CD and Build Security

**Path:** Stand-alone room (DevSecOps)  
**Module Type:** Network challenge (theory and five compromises)  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/cicdandbuildsecurity"><img src="https://cdn-images.tryhackme.com/room-icons/49688427a6da353a664c0059639ea881.png" width="110" alt="CI/CD and Build Security room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/cicdandbuildsecurity"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

A multi-host network that walks a build pipeline from source to secrets and breaks it at each stage: an over-shared GitLab, on-merge builds, a Jenkins server with weak credentials, approval rules that were never enforced, one runner shared by DEV and PROD, and variables readable from the wrong branch. Attack scripts and payloads are deliberately left out of these notes.

It covers:

- CI/CD fundamentals and pipeline components
- The SolarWinds supply chain compromise
- Securing source, build process, build server, pipeline, environments and secrets
- GitLab runners, Jenkins and merge request workflows

> A pipeline is remote code execution offered as a feature, so control who can trigger it and where it runs

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Setting up | Network access | ✔ |
| 3 | What is CI/CD and Build Security? | Components, SolarWinds | ✔ |
| 4 | Creating your own Pipeline | GitLab CI and runners | ✔ |
| 5 | Securing the Build Source | Repository access | ✔ |
| 6 | Securing the Build Process | Merge builds | ✔ |
| 7 | Securing the Build Server | Jenkins | ✔ |
| 8 | Securing the Build Pipeline | Access gates | ✔ |
| 9 | Securing the Build Environment | Shared runners | ✔ |
| 10 | Securing the Build Secrets | Variable scope | ✔ |
| 11 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Build orchestrators and build agents
- Least privilege on repositories and branches
- Two-person rule
- Environment and secret segregation

---

# The Attack Path

```mermaid
flowchart LR
    SRC["1. Source<br/>open registration,<br/>public repos"] --> PROC["2. Process<br/>builds on merge request"]
    PROC --> SRV["3. Server<br/>weak Jenkins login"]
    SRV --> PIPE["4. Pipeline<br/>self-approved merges"]
    PIPE --> ENV["5. Environment<br/>shared DEV and PROD runner"]
    ENV --> SEC["6. Secrets<br/>PROD key readable from DEV"]
    classDef a fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef b fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef c fill:#bf8700,stroke:#7d5800,color:#ffffff
    classDef d fill:#d1242f,stroke:#82071e,color:#ffffff
    class SRC,PROC a
    class SRV,PIPE b
    class ENV c
    class SEC d
```

---

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((CI/CD and Build Security))
    Introduction
      Objectives
    Setting up
      Network access
    What is CI/CD and Build Security?
      Components, SolarWinds
    Creating your own Pipeline
      GitLab CI and runners
    Securing the Build Source
      Repository access
    Securing the Build Process
      Merge builds
    Securing the Build Server
      Jenkins
    Securing the Build Pipeline
      Access gates
    Securing the Build Environment
      Shared runners
    Securing the Build Secrets
      Variable scope
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
See why build systems matter and how they are attacked. SDLC, SSDLC, pipeline automation and dependency management are the background.

---

### Q1: Ready to learn

No answer needed.

---

## Task 2: Setting up

**Room Objective:**  
Join the network, set up name resolution for the GitLab and Jenkins hosts and register with "Mother", the service that verifies each compromise. The VPN server and Mother are out of scope for testing.

---

### Q1: Ready to start

No answer needed.

### Q2: Connected and can reach GitLab

No answer needed.

### Q3: Registered with Mother

No answer needed.

---

## Task 3: What is CI/CD and Build Security?

**Room Objective:**  
Name the parts of a pipeline and learn from a real supply chain attack.

---

### Key Learning

GitLab's eight CI/CD fundamentals: one source repository, frequent check-ins, automated builds, self-testing builds, frequent iterations, stable test environments, maximum visibility and predictable deployments. None of them is about keeping the automation itself secure.

| Component | Role | In this network |
|-----------|------|-----------------|
| Developer workstation | Where code is written | AttackBox |
| Source control | Stores and tracks code | GitLab |
| Build orchestrator | Coordinates builds and deployments | GitLab and Jenkins |
| Build agents | Build, test and package | GitLab runners, Jenkins agents |
| Environments | Development, staging, production | DEV and PROD |

---

### SolarWinds

Found in December 2020: attackers inserted the SUNBURST backdoor into Orion software updates, reaching government agencies and companies through a trusted vendor. The room draws two lessons, **isolate and segment** the build system and **limit access** with least privilege, MFA and reviewed privileged accounts.

---

### Q1: Element that coordinates build and deployment environments?

build orchestrator

### Q2: Element that builds, tests and packages code?

build agents

### Q3: Fundamental giving developers access to the latest builds and code?

maximum visibility

---

### Insight

> [!TIP]
> A compromised build turns your own update channel into the delivery method

---

### Common Struggles

> [!WARNING]
> - Treating the build server as internal tooling rather than production infrastructure

---

## Task 4: Creating your own Pipeline

**Room Objective:**  
Build a working pipeline before attacking one.

---

### Key Learning

GitLab reads `.gitlab-ci.yml` and runs its jobs on each commit. Jobs in the same stage run in parallel, later stages do not start if one fails, and a job with no stage goes to `test`. A **runner** is a machine registered to execute those jobs. The room has you fork a small PHP project, register your own attack machine as its runner and watch a deployment happen.

| Stage | Purpose |
|-------|---------|
| build | Fetch dependencies and compile |
| test | Check the build |
| deploy | Release, normally only from `main` to production |

---

### Q1: Build agent used with GitLab?

GitLab Runner

### Q2: Flag from the Timekeep application?

THM{Welcome.to.CICD.Pipelines}

---

### Insight

> [!TIP]
> Whoever can edit the CI file can choose what the runner executes

---

### Common Struggles

> [!WARNING]
> - A runner that ignores jobs because "Run untagged jobs" is off

---

## Task 5: Securing the Build Source

**Room Objective:**  
Stop unauthorised changes and unauthorised reading of code.

---

### Key Learning

Two risks: **tampering** (who can push) and **disclosure** (who can read). In the lab, anyone on the network can register an account, and developers have marked repositories public because the server is "internal". In the room's bank example that lets any of 10,000 compromised employees read code meant for 2,000 developers. A script using the GitLab API with a personal access token downloads every visible repository, and a search of the copies finds a key in a mobile app.

---

### Protections

- Group-based permissions and roles (Guest, Reporter, Developer, Maintainer, Owner)
- `.gitignore` and CI variables to keep secrets out of repositories
- Protected branches, MFA, audit logs and secret scanning

> [!CAUTION]
> **Study note:** `.gitignore` stops new files being added. It does not remove a secret already committed, which has to be revoked.

---

### Q1: File that excludes paths from version control?

.gitignore

### Q2: What can be protected to stop direct pushes?

branches

### Q3: Issue caused by weak access control and unauthorised changes?

unauthorised tampering

### Q4: API key in the mobile application?

THM{You.Found.The.API.Key}

---

### Insight

> [!TIP]
> "Internal only" still means everyone who has, or can steal, an internal account

---

### Common Struggles

> [!WARNING]
> - Setting visibility per project and never reviewing it

---

## Task 6: Securing the Build Process

**Room Objective:**  
Control what starts a build, who can start it and where it runs.

---

### Key Learning

The three questions above define the pipeline's attack surface. Dependency risks (supply chain and confusion) are covered in the Dependency Management room.

---

### The On-Merge Problem

A repository is set to build every merge request to catch breakages early, which Jenkins does by default. A merge request can change the `Jenkinsfile` as well as the code, so opening one is enough to make the build agent run the author's commands. In the lab, a fork and a merge request give a shell on the agent.

```mermaid
sequenceDiagram
    participant A as Attacker (fork)
    participant G as GitLab
    participant J as Jenkins agent
    A->>G: merge request with edited Jenkinsfile
    G->>J: webhook
    J->>J: runs the new pipeline steps
    J-->>A: code execution before any review
```

---

### Best Practices

Isolated build containers, least privilege for CI tools, managed secrets, immutable artefacts in a secure registry, dependency scanning, pipeline as code, updates and monitoring of build logs.

---

### Q1: Where to store artefacts to prevent tampering?

secure registry

### Q2: Mechanism for storing and injecting sensitive data?

secret management

### Q3: Attack that injects malicious code through the build?

dependency confusion

### Q4: Flag 1?

THM{7753f7e9-6543-4914-90ad-7153609831c3}

---

### Insight

> [!TIP]
> Review happens after the build when builds run on unreviewed merge requests

---

### Common Struggles

> [!WARNING]
> - Running untrusted and trusted builds on the same agent

---

## Task 7: Securing the Build Server

**Room Objective:**  
Protect the machine that orchestrates everything.

---

### Key Learning

The lab's Jenkins server accepts a guessable username and password. Once in, its script console runs commands, either by hand or through Metasploit's `jenkins_script_console` module.

---

### Protections

Private network and firewall for agents, VPN for remote access, token or SSH key authentication for agents, MFA and granular permissions for users, patching, audits, monitoring and no default credentials.

---

### Q1: Technology for secure remote access to the build server?

VPN

### Q2: Extra authentication layer for build agents?

Token-based authentication

### Q3: Flag 2?

THM{1769f776-e03c-40b6-b2eb-b298297c15cc}

---

### Insight

> [!TIP]
> A script console is a shell with a web page in front of it

---

### Common Struggles

> [!WARNING]
> - Leaving default or shared credentials because the server is not public

---

## Task 8: Securing the Build Pipeline

**Room Objective:**  
Make approval a technical control.

---

### Key Learning

**Access gates** (manual approval, tests, security scans, release checks) hold code until criteria are met. The **two-person rule** means the author cannot approve their own change. Where a tool cannot enforce "someone else", requiring two approvals has the same effect.

In the lab, `main` blocks direct pushes, but approval on merge requests is optional. A developer account opens a merge request, merges it itself and so puts code on `main`, where the runner executes it.

---

### Protections

Restrict pushes to `main`, require merge request approvals, keep secrets in CI variables, tag runners so only trusted ones build `main`, audit permissions and alert on pipeline activity.

---

### Q1: What raises merges for review?

merge requests

### Q2: How to ensure only trusted runners execute jobs?

limit runner access

### Q3: Flag 3?

THM{2411b26f-b213-462e-b94c-39d974e503e6}

---

### Insight

> [!TIP]
> A policy the tool does not enforce is a suggestion

---

### Common Struggles

> [!WARNING]
> - Assuming a protected branch also requires approval

---

## Task 9: Securing the Build Environment

**Room Objective:**  
Keep a DEV compromise away from PROD.

---

### Key Learning

Developers are rightly given more freedom in DEV. Here one runner (number 6 in the lab) builds both DEV and PROD, so changing the CI file on the DEV branch compromises the machine that later builds production.

Use separate runners or tags, restrict who can deploy to protected environments, limit access to runner hosts and alert on odd build activity.

---

### Q1: What stops one environment affecting another?

isolate environments

### Q2: Flag 4 (DEV)?

THM{28f36e4a-7c35-4e4d-bede-be698ddf0883}

### Q3: Flag 5 (PROD)?

THM{e9f99dbe-6bae-4849-adf7-18a449c93fe6}

---

### Insight

> [!TIP]
> Separate branches are not separate environments if they share a machine

---

### Common Struggles

> [!WARNING]
> - Sharing a runner to save money

---

## Task 10: Securing the Build Secrets

**Room Objective:**  
Scope variables to the environment that needs them.

---

### Key Learning

Runners are now separated, but variable scope is not. The DEV pipeline uses `API_KEY_DEV`, and editing the DEV CI file to ask for the production variable and print it works.

GitLab variables can be **masked** (hidden in job logs) and **protected** (only available on protected branches and tags). Scope each secret to its environment and limit who can see logs.

> [!CAUTION]
> **Study note:** the room describes masking through `CI_JOB_TOKEN`. In GitLab, masking is a setting on the variable itself. It only hides the value from logs, so a job that can read a secret can still send it elsewhere.

---

### Q1: Are environment variables enough to protect secrets?

nay

### Q2: Value of the PROD API key?

THM{Secrets.are.meant.to.be.kept.Secret}

---

### Insight

> [!TIP]
> Scope decides who can use a secret, masking only decides who sees it in a log

---

### Common Struggles

> [!WARNING]
> - Relying on masking as access control

---

## Task 11: Conclusion

### Key Learning

Pipeline security, access control on branches and variables, hardened runners, secret management, separated environments and regular review.

---

### Q1: I understand

No answer needed.

---

# Tools / Technologies Introduced

- GitLab CI/CD and GitLab Runner
- Jenkins, `Jenkinsfile`
- Metasploit

---

# Cheat Sheet

| Weakness | Fix |
|----------|-----|
| Open registration, public repos | Disable sign-up, group permissions |
| Builds on any merge request | Require approval to build, isolated agent |
| Weak server login | Strong auth, MFA, private network |
| Self-merge | Required approval by another person |
| Shared runner | One per trust level |
| Broad secrets | Protected, environment-scoped variables |

---

# Reflection

Nothing in this network needed an unknown vulnerability. Each step used a feature that was configured too generously.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Collect GitLab audit events: registrations, tokens created, permission and protection changes
> - Alert on merge requests that modify CI files
> - Watch build agents for outbound connections that no build should make
> - Rotate every secret a compromised runner could reach
