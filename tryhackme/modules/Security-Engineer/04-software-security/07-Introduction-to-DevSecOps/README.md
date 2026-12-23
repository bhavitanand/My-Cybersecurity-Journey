<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-04-software-security-07-introduction-to-devsecops.svg" alt="Introduction to DevSecOps banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Introduction to DevSecOps

**Path:** Security Engineer  
**Module Type:** Concept (Culture and History)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introductiontodevsecops"><img src="https://cdn-images.tryhackme.com/room-icons/00050c31a2b84443dcc58d4513939515.png" width="110" alt="Introduction to DevSecOps room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/introductiontodevsecops"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room traces software development from **Waterfall** to **Agile** to **DevOps**, and shows where security fits.

It covers:

- Waterfall's blame games and Agile's manifesto
- What DevOps actually changed
- Shift left
- DevSecOps culture and its common challenges

> Shifting left means paying for a **design discussion**, not a rollback

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Learning path | ✔ |
| 2 | DevOps: A New Hope | History | ✔ |
| 3 | The Infinite Loop | CI/CD, IaC, orchestration | ✔ |
| 4 | Shifting Left | Why earlier is cheaper | ✔ |
| 5 | DevSecOps | Value and challenges | ✔ |
| 6 | DevSecOps Culture | Building it | ✔ |
| 7 | Exercise | Comic scenario | ✔ |

---

# Key Concepts Covered

- Siloed roles against shared ownership
- CI/CD and Infrastructure as Code
- Shift left
- Autonomy, visibility, empathy

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Development")
    n1("CI")
    n2("Testing")
    n3("CD")
    n4("Operations")
    n5("Security")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n5 --> n0
    n5 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c1
    class n1 c2
    class n2 c3
    class n3 c4
    class n4 c5
    class n5 c0
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Introduction to DevSecOps))
    Introduction
      Learning path
    DevOps A New Hope
      History
    The Infinite Loop
      CI/CD, IaC, orchestration
    Shifting Left
      Why earlier is cheaper
    DevSecOps
      Value and challenges
    DevSecOps Culture
      Building it
    Exercise
      Comic scenario
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: DevOps: A New Hope

**Room Objective:**  
Trace the shift from Waterfall through Agile to DevOps.

---

### Key Learning

- Waterfall, then Agile, then DevOps
- Waterfall is sequential, Agile iterative
- DevOps removes the handover wall

---

**Waterfall** (1970s) split work into rigid roles (sysadmins, developers, QA), which led to blame-shifting when something broke. The 2001 **Agile Manifesto** valued people and working software over rigid process. **DevOps** (coined around 2008) went further by uniting those roles through automation and shared visibility, so developers can touch deployment and operations can script, instead of throwing work over a wall.

---

### Q1: What methodology relies on self-organising teams that focus on constructive collaboration?

`agile`

> [!NOTE]
> **Explanation:**  
> Agile prizes flexible, self-organising teams.

---

### Q2: What methodology relies on automation and integration to drive cultural change and unite teams?

`DevOps`

> [!NOTE]
> **Explanation:**  
> Automation and shared visibility are its core.

---

### Q3: What traditional approach to project management led to mistrust and poor communication between teams?

`waterfall`

> [!NOTE]
> **Explanation:**  
> Its rigid handoffs created blame-shifting.

---

### Q4: What does DevOps emphasize?

`building trust`

> [!NOTE]
> **Explanation:**  
> Its philosophy centres on trust between teams.

---

### Insight

> [!TIP]
> DevOps joins building and running

---

### Common Struggles

> [!WARNING]
> - Treating DevOps as a tool

---

## Task 3: The Infinite Loop

**Room Objective:**  
Know DevOps's core practices.

---

### Key Learning

- Continuous integration, delivery, monitoring and IaC
- Infrastructure as code makes environments repeatable
- Monitoring feeds the next plan

---

| Practice | Does |
|----------|------|
| CI/CD | Frequent, tested merges |
| Infrastructure as Code | Infrastructure defined and provisioned as code |
| Configuration management | Keeps infrastructure state consistent |
| Orchestration | Automates workflows and responses |
| Monitoring | Tracks performance and stability |
| Microservices | Splits an app into small, independent services |

---

DevOps is drawn as an **infinite loop** because the phases keep feeding each other.

| Practice | Purpose |
|---------|---------|
| CI/CD | Merge small changes often, test automatically, roll back reliably |
| Infrastructure as Code | Provision repeatably from code (Terraform, Vagrant) |
| Configuration management | Keep infrastructure state consistent and visible |
| Orchestration | Automate workflows, such as reacting to failed health checks |
| Monitoring | Collect performance and stability data |

---

### Q1: What helps add tests automatically and deals with frequent merging of small code changes?

`CI/CD`

> [!NOTE]
> **Explanation:**  
> It tests on every merge.

---

### Q2: What process focuses on collecting data to analyse the performance and stability of services?

`Monitoring`

> [!NOTE]
> **Explanation:**  
> It watches systems continuously.

---

### Q3: What is a way to provision infrastructure through reusable and consistent code?

`IaC`

> [!NOTE]
> **Explanation:**  
> Infrastructure as Code.

---

### Insight

> [!TIP]
> The loop never finishes, so checks must be automatic

---

### Common Struggles

> [!WARNING]
> - Automating delivery without monitoring

---

## Task 4: Shifting Left

**Room Objective:**  
Move security earlier instead of testing only at the end.

---

### Key Learning

- Shifting left moves testing earlier
- Tests run during build, not after release
- Developers get security help early

---

Testing only before release causes late-stage rejections, rollbacks and friction. **Shifting left** means adding code analysis and automated security tests throughout development, so flaws are cheaper to fix and releases do not stall.

---

**Shifting left** moves security from the end of the cycle to every stage. When testing came last, its result was a pass or a rejection back to developers, causing delay and friction. Cloud infrastructure that once took weeks now appears automatically, so a review after development cannot keep pace: even found problems are not fixed before the next release.

---

### Q1: What term describes accounting for security from the earliest stages of a development lifecycle?

`shift left`

> [!NOTE]
> **Explanation:**  
> Security moves toward the start of the process.

---

### Q2: What is the approach where security runs from early stages through to the final stages?

`DevSecOps`

> [!NOTE]
> **Explanation:**  
> Security becomes continuous rather than a gate.

---

### Insight

> [!TIP]
> Earlier feedback is cheaper feedback

---

### Common Struggles

> [!WARNING]
> - Handing developers noisy results with no help

---

## Task 5: DevSecOps: Security Strikes Back

**Room Objective:**  
Recognise its value and common obstacles.

---

### Key Learning

- Silos and low visibility hold security back
- Late security reviews cause friction
- Shared tools improve visibility

---

DevSecOps treats security as a shared responsibility, reducing vulnerabilities and easing audits. Common challenges:

| Challenge | Problem |
|-----------|---------|
| Security silos | Security kept separate, seen as someone else's job |
| Lack of visibility and prioritisation | Teams cannot see or rank their own risk |
| Stringent processes | Heavy process applied to low-risk work |

Sandboxes (isolated test environments with no customer data) let developers experiment safely.

---

DevSecOps makes security a **shared, automated responsibility**.

| Challenge | What goes wrong | Better |
|----------|----------------|--------|
| Security silos | Security seen as someone else's job | Share responsibility; security supports |
| Lack of visibility and priority | Blame and policing | Treat security as a normal part of the application |
| Stringent processes | Every experiment faces heavy review | Match the process to the risk and give test environments |

---

### Q1: What DevSecOps challenge can lead to a siloed culture?

`Security Silos`

> [!NOTE]
> **Explanation:**  
> Security becomes a separate, blocking entity.

---

### Q2: What challenge affects not prioritising the right risks at the right times?

`Lack of visibility`

> [!NOTE]
> **Explanation:**  
> Teams cannot see what matters most.

---

### Q3: What challenge stems from needlessly overcomplicated security processes?

`Stringent Processes`

> [!NOTE]
> **Explanation:**  
> Heavy gates slow low-risk work unnecessarily.

---

### Insight

> [!TIP]
> Security as a separate gate slows everything

---

### Common Struggles

> [!WARNING]
> - Involving security only at release

---

## Task 6: DevSecOps Culture

**Room Objective:**  
Build it on autonomy, visibility and empathy.

---

### Key Learning

- Shared ownership and autonomy form the culture
- Give teams autonomy with guard rails
- Explain risk in developers' terms

---

- **Autonomy:** automate security checks so they feel like any other test, and teach teams to fix flaws themselves
- **Visibility and transparency:** dashboards and clear, actionable tool output so teams understand their own risk
- **Understanding and empathy:** accept that other teams define risk and priority differently, and build processes that fit how they actually work

---

- **Autonomy:** automate so security tests are just another kind of test, and give playbooks so engineers can decide well without a security person present
- **Visibility:** for example a dashboard of findings by severity for each service, so teams can prioritise
- **Transparency:** developers can open the tool that blocked their merge and see the line, the explanation and a fix
- **Empathy:** adapt the process to how each team works

---

### Q1: How can you make security scalable so it is not left behind during hypergrowth or in large companies?

`promote autonomy of teams`

> [!NOTE]
> **Explanation:**  
> Teams need to act on security themselves.

---

### Q2: How can you support teams in understanding risk and educating on security flaws?

`Visibility and Transparency`

> [!NOTE]
> **Explanation:**  
> Clear, accessible information builds understanding.

---

### Q3: What are key factors to instil security by accounting for flexibility?

`Understanding and Empathy`

> [!NOTE]
> **Explanation:**  
> Processes must fit how each team actually works.

---

### Insight

> [!TIP]
> Culture decides whether tools get used

---

### Common Struggles

> [!WARNING]
> - Buying tools without changing how teams work

---

## Task 7: Exercise: Fuel Trouble

**Room Objective:**  
Match comic scenarios to development models.

---

### Key Learning

- Apply the ideas to a scenario
- Compare how each way of working handles the same problem
- Pick the option that keeps teams collaborating

---

A static-site exercise matching three short scenarios to Waterfall, Agile and DevOps based on how each team made and revised its decision.

---

### Q1: What Software Development Model did the team in Comic 1 follow?

`Waterfall`

> [!NOTE]
> **Explanation:**  
> One rigid decision, carried through regardless of new results.

---

### Q2: What Software Development Model did the team in Comic 2 follow?

`Agile`

> [!NOTE]
> **Explanation:**  
> A decision changed once risk was reassessed.

---

### Q3: What Software Development Model did the team in Comic 3 follow?

`DevOps`

> [!NOTE]
> **Explanation:**  
> Roles collaborated and adjusted together in real time.

---

### Q4: What is the flag?

`THM{ONE_TWO_THREE}`

> [!NOTE]
> **Explanation:**  
> Shown after completing the exercise.

---

### Insight

> [!TIP]
> DevOps is a culture change enabled by automation, not a toolset bolted onto Waterfall

---

### Common Struggles

> [!WARNING]
> - Treating DevSecOps as a single tool rather than a culture shift
> - Letting security stay a separate, blocking team
> - Applying the same heavy process to every change regardless of risk

---

# Tools / Technologies Introduced

- CI/CD pipelines
- Infrastructure as Code (Terraform, Vagrant)

---

# DevSecOps Cheat Sheet

| Era | Weakness | What followed |
|-----|----------|---------------|
| Waterfall | Rigid handoffs, blame | Agile |
| Agile | Still missing ops integration | DevOps |
| DevOps | Security bolted on late | DevSecOps |

---

# Reflection

The comic exercise made the difference between the three models obvious: who decides, and how fast they can change course.

> **Collaborate → Automate → Shift left**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Security findings need to reach the owning team directly, not sit in a separate queue
> - A sandbox environment is the right place to test anything uncertain
> - CI/CD pipelines are themselves part of the attack surface to monitor
