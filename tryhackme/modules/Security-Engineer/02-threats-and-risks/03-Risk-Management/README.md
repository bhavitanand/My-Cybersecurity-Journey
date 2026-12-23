<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-02-threats-and-risks-03-risk-management.svg" alt="Risk Management banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Risk Management

**Path:** Security Engineer  
**Module Type:** Concept + Calculation (SLE, ALE)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/seriskmanagement"><img src="https://cdn-images.tryhackme.com/room-icons/1a302ea6dd9e7f4caf267505fe243746.png" width="110" alt="Risk Management room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/seriskmanagement"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers how to **frame, assess, respond to and monitor** risk, and how to justify a control with numbers.

It covers:

- Threat, vulnerability, asset and risk
- NIST SP 800-30 and other methods
- Qualitative and quantitative analysis
- Avoid, transfer, mitigate or accept
- Monitoring and supply chain risk

> A control is only worth buying if it saves **more than it costs**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Everyday risk | ✔ |
| 2 | Basic Terminology | Threat, vulnerability, asset | ✔ |
| 3 | Risk Assessment Methodologies | NIST SP 800-30 and others | ✔ |
| 4 | Frame Risk | Context and tolerance | ✔ |
| 5 | Assess Risk | Impact and likelihood | ✔ |
| 6 | Risk Analysis | SLE and ALE | ✔ |
| 7 | Respond to Risk | Four responses | ✔ |
| 8 | Monitor Risk | Effectiveness, change, compliance | ✔ |
| 9 | Supply Chain Risk Management | Suppliers | ✔ |
| 10 | Putting It All Together | Safeguard exercise | ✔ |

---

# Key Concepts Covered

- Four risk responses
- SLE, ARO, ALE and the value of a safeguard
- Ignoring risk is not a response
- Suppliers as a source of risk

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Frame")
    n1("Assess")
    n2("Respond: avoid, reduce, transfer, accept")
    n3("Monitor")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n0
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
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Risk Management))
    Introduction
      Everyday risk
    Basic Terminology
      Threat, vulnerability, asset
    Risk Assessment Methodologies
      NIST SP 800-30 and others
    Frame Risk
      Context and tolerance
    Assess Risk
      Impact and likelihood
    Risk Analysis
      SLE and ALE
    Respond to Risk
      Four responses
    Monitor Risk
      Effectiveness, change, compliance
    Supply Chain Risk Management
      Suppliers
    Putting It All Together
      Safeguard exercise
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
See risk responses in an everyday case.

---

### Key Learning

- Avoid, accept, reduce or transfer
- The choice depends on likelihood, impact and cost
- Accepted risks should be recorded and owned

---

Coffee near a keyboard can be handled three ways: keep it away (avoidance), drink it knowing the danger (acceptance) or buy a spill-resistant keyboard (reduction). Risk management is the same thinking applied to information systems.

---

The room starts with coffee at the desk: finish the coffee first (**avoidance**), drink while working knowing it could spill (**acceptance**) or buy a spill resistant keyboard (**reduction**). Risk management is identifying, assessing and responding to risk, and for information systems that means threats to the system and its resources.

---

### Q1: You decide to carry an extra laptop to a workshop in case your main laptop fails. What would you call this response to risk?

`Risk Reduction`

> [!NOTE]
> **Explanation:**  
> The failure can still happen, but its effect is reduced.

---

### Q2: You think your laptop has never failed before and decide not to take any extra actions. What do you call this response to risk?

`Risk Acceptance`

> [!NOTE]
> **Explanation:**  
> The risk is known and nothing more is done.

---

### Insight

> [!TIP]
> Doing nothing should be a decision, not an oversight

---

### Common Struggles

> [!WARNING]
> - Confusing ignoring a risk with accepting it

---

## Task 2: Basic Terminology

**Room Objective:**  
Define the words used throughout.

---

### Key Learning

- Threat, vulnerability, asset, risk
- Threats can be human, technical or natural
- Assets include data and people, not only hardware

---

| Term | Meaning |
|------|---------|
| Threat | Intentional or accidental event that can compromise a system |
| Vulnerability | Weakness that can be exploited |
| Asset | Anything of value the organisation relies on |
| Risk | Probability of a threat exploiting a vulnerability and harming the business |

Threats are **human-made** (cyber attack, arson, unrest), **technical** (power or hardware failure) or **natural** (flood, earthquake). Assets include hardware, software, data and documentation.

---

| Threat category | Examples |
|----------------|---------|
| Human made | Cyber attacks, war, unrest, industrial accidents, arson |
| Technical | Power cuts, hardware or software failure, breaches |
| Natural | Earthquakes, floods, which depend on location |

A human made threat need not be technical: arson can stop a business as completely as an attack. A vulnerability can come from a bug, misconfiguration or outdated protection. Assets are anything of value the organisation relies on, tangible or not.

---

### Q1: What do you call the potential for a loss or an incident that may harm the confidentiality, integrity or availability of an organisation's information assets?

`Risk`

> [!NOTE]
> **Explanation:**  
> Risk is the possibility of loss, not the cause or the weakness.

---

### Q2: What do you call a weakness an attacker could exploit to gain unauthorised access to a system or data?

`Vulnerability`

> [!NOTE]
> **Explanation:**  
> It is the flaw itself.

---

### Q3: What do you consider a business laptop?

`Asset`

> [!NOTE]
> **Explanation:**  
> It has value to the organisation.

---

### Q4: From the perspective of legal business, how do you classify ransomware groups?

`Threat`

> [!NOTE]
> **Explanation:**  
> They are a source of potential harm.

---

### Insight

> [!TIP]
> Risk needs a threat and a weakness meeting an asset

---

### Common Struggles

> [!WARNING]
> - Using the four words interchangeably

---

## Task 3: Risk Assessment Methodologies

**Room Objective:**  
Recognise the common methods.

---

### Key Learning

- NIST SP 800-30, FRAP, OCTAVE, FMEA
- NIST SP 800-30 works from likelihood and impact
- OCTAVE starts from critical assets

---

- **NIST SP 800-30:** likelihood and impact, with a response plan
- **FRAP:** facilitated, group-based analysis
- **OCTAVE:** starts from the assets most critical to the mission
- **FMEA:** failure modes and effects, from engineering

The room follows four NIST steps: frame, assess, respond and monitor.

---

NIST SP 800-30 describes four activities that repeat: **frame, assess, respond, monitor**.

---

### Q1: What is the name of the risk assessment methodology developed by NIST?

`NIST SP 800-30`

> [!NOTE]
> **Explanation:**  
> The NIST publication for risk assessment.

---

### Insight

> [!TIP]
> The method matters less than applying it consistently

---

### Common Struggles

> [!WARNING]
> - Choosing a heavy method for a small question

---

## Task 4: Frame Risk

**Room Objective:**  
Set the context that later decisions work within.

---

### Key Learning

- Framing produces the **risk management strategy**
- It records assumptions, constraints, tolerance and priorities

---

| Element | Question | Accounting firm example (data theft) |
|--------|----------|--------------------------------------|
| Assumptions | Likelihood and impact? | Client data makes it a target; impact on reputation would be disastrous |
| Constraints | What limits the response? | Mainly budget for security, training and staff |
| Tolerance | What is acceptable? | Data theft cannot be tolerated |
| Priorities and trade offs | What matters most? | A trustworthy reputation for confidentiality and integrity |

---

### Insight

> [!TIP]
> Without an agreed tolerance, nobody can say whether a risk is acceptable

---

### Common Struggles

> [!WARNING]
> - Assessing risks before agreeing what the business can live with

---

## Task 5: Assess Risk

**Room Objective:**  
Determine threats, vulnerabilities, impact and likelihood.

---

### Key Learning

- Four things to establish: **threat, vulnerability, impact, likelihood**
- A severe impact with negligible likelihood can matter less than a likely, moderate one

---

| Example | Threat | Vulnerability | Impact | Likelihood |
|--------|--------|--------------|--------|-----------|
| Beachfront office with no recorded tsunami | Tsunami | Office by the sea | Equipment destroyed | Negligible |
| Prestigious university | Ransomware groups | Data held on computer systems | Work disrupted until restored from backup | High |

The university's research has no resale value, but that does not protect it: ransomware only needs the owner to want it back.

---

### Insight

> [!TIP]
> Ask what the data is worth to its owner, not only to a thief

---

### Common Struggles

> [!WARNING]
> - Judging risk by impact alone

---

## Task 6: Risk Analysis

**Room Objective:**  
Rate risks with words or with money.

---

### Key Learning

- **Qualitative:** ratings such as high, medium and low
- **Quantitative:** money values
- `SLE = AssetValue x EF` and `ALE = SLE x ARO`

---

Qualitative analysis matches probability against impact: unlikely and trivial is low, likely and significant is high.

| Term | Meaning | Laptop and ransomware example |
|------|---------|------------------------------|
| Asset value | Money value | $10,000 (laptop $1,000, data $9,000) |
| EF, exposure factor | Share of value lost | 90% |
| SLE, single loss expectancy | Loss from one occurrence | $9,000 |
| ARO, annualised rate of occurrence | Times per year | 0.5 (once every two years) |
| ALE, annualised loss expectancy | Expected loss per year | $4,500 per laptop |

The example assumes there is no backup copy.

---

### Insight

> [!TIP]
> ALE is the number that a safeguard's cost is compared against

---

### Common Struggles

> [!WARNING]
> - Using the laptop's price and forgetting the value of the data

---

## Task 7: Respond to Risk

**Room Objective:**  
Choose a response and justify it.

---

### Key Learning

- Pick a response whose cost is justified by the loss avoided
- Annualised loss expectancy is single loss times yearly rate
- The value of a safeguard is loss avoided minus its cost

---

| Response | Meaning | Example |
|----------|---------|---------|
| Avoid | Stop the risky activity | No internet access on certain machines |
| Transfer | Share it | Insurance |
| Mitigate | Add controls | Antivirus |
| Accept | Keep it, knowingly | Control costs more than the loss |

Accepting is a recorded decision after analysis. Ignoring is not an option.

```text
Value of safeguard = ALE before - ALE after - annual cost
```

Antivirus costing 120 a year that drops ARO from 0.5 to 0.02 gives 4,500 - 180 - 120 = **4,200**, so it is justified. A negative value means it is not.

---

| Response | Meaning | Example |
|---------|---------|---------|
| Avoid | Stop the risky activity | No internet access on a bank's computers |
| Transfer | Share it | Fire insurance |
| Mitigate | Reduce it with controls | Antivirus instead of blocking everything |
| Accept | Keep it knowingly | Countermeasure costs more than the loss |

**Ignoring** a risk is not one of the options: accepting means it was analysed first.

### Is a safeguard worth it?

```text
Value of safeguard = ALE before - ALE after - annual cost of safeguard
```

A positive value justifies it. The room's case prices antivirus at $120 per laptop per year against an ALE of $4,500 before it. The safeguard may change the exposure factor, the rate or both, so ALE is recalculated.

---

### Q1: Click on View Site, decide whether each suggested safeguard is justified and retrieve the flag.

`THM{Excellent_Risk_Management}`

> [!NOTE]
> **Explanation:**  
> Shown after judging each safeguard by its value.

---

### Insight

> [!TIP]
> A safeguard that costs more than the risk is a poor buy

---

### Common Struggles

> [!WARNING]
> - Forgetting ongoing costs of a control

---

## Task 8: Monitor Risk

**Room Objective:**  
Keep checking after responding.

---

### Key Learning

- Check controls still work and still comply
- Monitoring covers effectiveness, change and compliance
- New assets and threats feed back into assessment

---

| Monitoring | Watches |
|------------|---------|
| Effectiveness | Whether the control still works, such as users writing complex passwords on sticky notes |
| Change | New business units or systems that bring new risks |
| Compliance | New laws, requirements and open audit findings |

---

| Monitoring | Watches for | Example |
|-----------|-------------|---------|
| Effectiveness | Controls that stopped working | Complex password rules leading to passwords on sticky notes |
| Change | New business or systems | Acquisitions, new equipment, migrations |
| Compliance | New laws, policies and audit findings | Unaddressed findings can bring fines |

---

### Q1: You want to confirm whether the new policy enforcing laptop disk encryption is helping mitigate data breach risk. What are you monitoring?

`Effectiveness`

> [!NOTE]
> **Explanation:**  
> The question is whether the control does its job.

---

### Q2: You are keeping an eye on new regulations and laws. What are you monitoring?

`Compliance`

> [!NOTE]
> **Explanation:**  
> Legal and regulatory change is compliance monitoring.

---

### Insight

> [!TIP]
> Risks change after the assessment is written

---

### Common Struggles

> [!WARNING]
> - Filing the register and not revisiting it

---

## Task 9: Supply Chain Risk Management

**Room Objective:**  
Count the risk that arrives through suppliers.

---

### Key Learning

- Risk comes with **hardware, software and services**
- Good internal controls do not cover a compromised supplier

---

| Supplier type | Risk | Accounting firm example |
|--------------|------|------------------------|
| Hardware | Hardware Trojan | Computers from a local shop that also maintains them |
| Software | Trojan added, even to source code | Accounting software from a developer |
| Service | Downtime or breach | Email provider |

Check a provider's security programme before relying on it.

---

### Insight

> [!TIP]
> My risk includes the security of people I do not employ

---

### Common Struggles

> [!WARNING]
> - Assessing only systems the organisation owns

---

## Task 10: Putting It All Together

**Room Objective:**  
Apply the formulas to several safeguards.

---

### Key Learning

- Run the whole cycle on one scenario
- Identify, assess, respond and monitor in order
- Justify each response against its cost

---

**Supply chain risk** (the previous task) comes from hardware, software and service suppliers: a hardware Trojan, code planted in accounting software or a breached email provider. Your own controls do not cover a supplier's.

For each safeguard here, work out the ALE before and after, then subtract the annual cost.

---

For each safeguard I calculate ALE twice, before with the current rate and after with the reduced one, then subtract the annual cost. A negative result means the control costs more than it saves.

---

### Q1: Click on View Site and follow the instructions to retrieve the flag.

`THM{OFFICE_RISK_MANAGED}`

> [!NOTE]
> **Explanation:**  
> Shown after choosing safeguards by their value to the organisation.

---

### Insight

> [!TIP]
> The same risk can be accepted by one company and be fatal to another; tolerance depends on the business

---

### Common Struggles

> [!WARNING]
> - Forgetting that ARO is per year, so once in ten years is 0.1
> - Subtracting the safeguard cost before calculating the new ALE
> - Treating acceptance as ignoring

---

# Tools / Technologies Introduced

- NIST SP 800-30, FRAP, OCTAVE, FMEA
- Risk matrix

---

# Risk Cheat Sheet

| Term | Formula or meaning |
|------|--------------------|
| SLE | Asset value x EF |
| ALE | SLE x ARO |
| Safeguard value | ALE before - ALE after - cost |
| Responses | Avoid, transfer, mitigate, accept |

---

# Reflection

Working the numbers turned "should we buy this?" into a question with an answer, even though the inputs are estimates.

> **Frame → Assess → Respond → Monitor**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Asset value and criticality should drive alert priority
> - A control that is not monitored may already have stopped working
> - Supplier access deserves the same scrutiny in logs as internal accounts
