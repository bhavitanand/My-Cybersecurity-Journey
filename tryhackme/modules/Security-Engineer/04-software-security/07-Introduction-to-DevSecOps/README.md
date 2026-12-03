# TryHackMe Room: Introduction to DevSecOps

**Path:** Security Engineer  
**Module Type:** Concept (Culture and History)  
**Difficulty:** Intermediate  
**Status:** Completed  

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

**Explanation:**  
Agile prizes flexible, self-organising teams.

---

### Q2: What methodology relies on automation and integration to drive cultural change and unite teams?

`DevOps`

**Explanation:**  
Automation and shared visibility are its core.

---

### Q3: What traditional approach to project management led to mistrust and poor communication between teams?

`waterfall`

**Explanation:**  
Its rigid handoffs created blame-shifting.

---

### Q4: What does DevOps emphasize?

`building trust`

**Explanation:**  
Its philosophy centres on trust between teams.

---

### Insight

> DevOps joins building and running

---

### Common Struggles

- Treating DevOps as a tool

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

**Explanation:**  
It tests on every merge.

---

### Q2: What process focuses on collecting data to analyse the performance and stability of services?

`Monitoring`

**Explanation:**  
It watches systems continuously.

---

### Q3: What is a way to provision infrastructure through reusable and consistent code?

`IaC`

**Explanation:**  
Infrastructure as Code.

---

### Insight

> The loop never finishes, so checks must be automatic

---

### Common Struggles

- Automating delivery without monitoring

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

**Explanation:**  
Security moves toward the start of the process.

---

### Q2: What is the approach where security runs from early stages through to the final stages?

`DevSecOps`

**Explanation:**  
Security becomes continuous rather than a gate.

---

### Insight

> Earlier feedback is cheaper feedback

---

### Common Struggles

- Handing developers noisy results with no help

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

**Explanation:**  
Security becomes a separate, blocking entity.

---

### Q2: What challenge affects not prioritising the right risks at the right times?

`Lack of visibility`

**Explanation:**  
Teams cannot see what matters most.

---

### Q3: What challenge stems from needlessly overcomplicated security processes?

`Stringent Processes`

**Explanation:**  
Heavy gates slow low-risk work unnecessarily.

---

### Insight

> Security as a separate gate slows everything

---

### Common Struggles

- Involving security only at release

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

**Explanation:**  
Teams need to act on security themselves.

---

### Q2: How can you support teams in understanding risk and educating on security flaws?

`Visibility and Transparency`

**Explanation:**  
Clear, accessible information builds understanding.

---

### Q3: What are key factors to instil security by accounting for flexibility?

`Understanding and Empathy`

**Explanation:**  
Processes must fit how each team actually works.

---

### Insight

> Culture decides whether tools get used

---

### Common Struggles

- Buying tools without changing how teams work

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

**Explanation:**  
One rigid decision, carried through regardless of new results.

---

### Q2: What Software Development Model did the team in Comic 2 follow?

`Agile`

**Explanation:**  
A decision changed once risk was reassessed.

---

### Q3: What Software Development Model did the team in Comic 3 follow?

`DevOps`

**Explanation:**  
Roles collaborated and adjusted together in real time.

---

### Q4: What is the flag?

`THM{ONE_TWO_THREE}`

**Explanation:**  
Shown after completing the exercise.

---

### Insight

> DevOps is a culture change enabled by automation, not a toolset bolted onto Waterfall

---

### Common Struggles

- Treating DevSecOps as a single tool rather than a culture shift
- Letting security stay a separate, blocking team
- Applying the same heavy process to every change regardless of risk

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

- Security findings need to reach the owning team directly, not sit in a separate queue
- A sandbox environment is the right place to test anything uncertain
- CI/CD pipelines are themselves part of the attack surface to monitor
