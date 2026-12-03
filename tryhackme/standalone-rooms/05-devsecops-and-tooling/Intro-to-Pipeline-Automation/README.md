# TryHackMe Room: Intro to Pipeline Automation

**Path:** Stand-alone room (DevSecOps)  
**Module Type:** Theory with a pipeline exercise  
**Difficulty:** Easy  
**Status:** Completed  

---

# Summary

Automation speeds delivery and also makes the pipeline itself a target. The room goes stage by stage: source control, dependencies, testing, CI/CD and environments, each with a failure case.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1-2 | Introduction, pipelines | Overview | ✔ |
| 3 | Source and version control | Secrets in history | ✔ |
| 4 | Dependencies | Supply chain | ✔ |
| 5 | Automated testing | SAST, DAST | ✔ |
| 6 | CI/CD | Orchestrators and agents | ✔ |
| 7 | Environments | DEV to PROD | ✔ |
| 8-9 | Challenge, conclusion | Build a pipeline | ✔ |

---

# Key Concepts Covered (Module-Level)

- Pipeline as attack surface
- Git history
- Internal and external dependencies
- Quality and security gates
- Build agent separation
- Developer bypasses

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### What the Module Introduces

The room is an overview: it introduces the pipeline, its tools and the security principles for each part, leaving depth to later rooms.

---

### Q1: Ready

No answer needed.

---

## Task 2: Pipelines Explained

---

### Why Attackers Move to the Pipeline

When releases were manual an attacker needed a particular person's account or machine. Automation concentrates that power in systems that run without anyone watching.

---

### Q1: Where is the end product deployed?

Environments

---

## Task 3: Source Code and Version Control

### Key Learning

Consider access control, change tracking, integration and hosting. Git is distributed, SVN centralised. Source is not a secret store: **Git never forgets**, and a later commit removing a secret leaves it in history for scanners to find.

---

### Version Control Does Two Jobs

It manages many versions as features arrive and it merges the work of many developers. Access control protects the source, but source access is shared by design, so it cannot be relied on to protect secrets.

---

### Questions Before Choosing Storage

How is access controlled, are changes tracked, does it integrate with development tools, can several versions be worked on, and should it be hosted internally or by a third party.

---

### Q1: Largest Git host?

GitHub

### Q2: Product for self-hosting Git?

GitLab

### Q3: Tool that scans commits for secrets?

GittyLeaks

---

## Task 4: Dependency Management

### Key Learning

| | Internal | External |
|-|----------|----------|
| Risk | Abandoned legacy libraries, you secure the repository, one flaw spreads widely | Limited control, compromised registries or CDNs, researched for zero-days |
| Tools | JFrog Artifactory, Azure Artifacts | PyPI, NuGet, RubyGems |

Log4Shell (2021) showed how one small logging library reached almost everywhere.

---

### Code You Did Not Write

Most of an application is libraries. A flaw or a compromised package registry therefore reaches products whose own developers did nothing wrong, and tracking what is in use is the hard part.

---

### Internal Versus External Tooling

Public ecosystems have their own repositories; internal libraries need a private one that the organisation must secure itself. A shared internal authentication library is efficient and also a single point whose flaw affects every application.

---

### Q1: Dependency created by our organisation?

Internal

### Q2: jQuery is?

External

### Q3: Python's public repository?

PyPI

### Q4: Dependency zero-day of 2021?

Log4j

---

## Task 5: Automated Testing

### Key Learning

Unit and integration tests act as **quality** gates; SAST (source) and DAST (running application, source to sink) act as **security** gates. They miss business logic and access control context, so manual testing remains. Roll tools out carefully: a proof of concept can swamp source control.

---

### Gates

A quality gate stops a build that fails functional tests; a security gate stops one with unresolved findings. Automated tools struggle with context, such as a payment step that can be skipped.

---

### Unit and Integration Tests

Unit tests check small parts; integration tests check they work together, including regression. Both focus on function, which is why separate security testing is needed. Security tooling has costs: performance load, integration points and calibration must be planned before a gate is switched on.

---

### Q1: Tool scanning code?

SAST

### Q2: Tool running code with test input?

DAST

### Q3: Can they replace penetration tests?

Nay

---

## Task 6: Continuous Integration and Delivery

### Key Learning

Trigger, build, test, deploy, deliver (including monitoring). An **orchestrator** directs **agents**. Sharing an agent between DEV and PROD lets a compromised developer persist there and tamper with a later production build.

---

### Elements of a Pipeline

Trigger, build actions, test actions, deployment actions and delivery actions, including monitoring. The terms behind CD have shifted over time from development to deployment to delivery.

---

### Q1: CI?

Continuous Integration

### Q2: CD?

Continuous Delivery

### Q3: Element controlling builds?

Build orchestrator

### Q4: Element performing builds?

Build agent

---

## Task 7: Environments

### Key Learning

| Environment | Security | Customer data |
|-------------|----------|---------------|
| DEV | Weakest | No |
| UAT | Second weakest | No |
| PreProd | Should mirror PROD | No |
| PROD | Strongest | Yes |
| DR / HA | As PROD | Yes |

Blue/green switches traffic between two production copies; canary moves users gradually. **Developer bypasses** (such as a fixed OTP) can slip into production.

---

### Hardening by Environment

Remove unneeded services, patch and firewall, with rigour increasing towards production, where change management applies.

---

### Production Rules

Production serves real users and data, so changes go through change management, few people or services may modify it, and it must also withstand outsiders. A recovery environment should mirror it in both stability and security.

---

### Q1: Weakest environment?

DEV

### Q2: Used to test the application?

UAT

### Q3: Mirrors PROD for final verification?

PreProd

### Q4: Vulnerability class creeping from DEV to PROD?

Developer bypasses

---

## Task 8: Challenge

### Q1: Flag after building the pipeline?

THM{Pipeline.Automation.Is.Fun}

---

## Task 9: Conclusion

### Q1: Ready for deep dives

No answer needed.

---

# Tools / Technologies Introduced

- GitHub, GitLab, Jenkins, Snyk, SonarQube, Terraform, Vagrant, Docker, Kubernetes

---

# Cheat Sheet

| Stage | Question |
|-------|----------|
| Source | Who can push, and are secrets scanned? |
| Dependencies | Pinned and tracked? |
| Build | Separate agents for PROD? |
| Deploy | Who approves? |

---

# Reflection

A build agent with production rights deserves the same monitoring as a domain controller.

### From a SOC / DFIR POV

- Log pipeline definition changes and manual runs
- Keep an inventory of dependencies to answer "are we affected" quickly
