# TryHackMe Room: Risk Management

**Path:** Security Engineer  
**Module Type:** Concept + Calculation (SLE, ALE)  
**Difficulty:** Beginner  
**Status:** Completed  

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

### Q1: You decide to carry an extra laptop to a workshop in case your main laptop fails. What would you call this response to risk?

`Risk Reduction`

**Explanation:**  
The failure can still happen, but its effect is reduced.

---

### Q2: You think your laptop has never failed before and decide not to take any extra actions. What do you call this response to risk?

`Risk Acceptance`

**Explanation:**  
The risk is known and nothing more is done.

---

### Insight

> Doing nothing should be a decision, not an oversight

---

### Common Struggles

- Confusing ignoring a risk with accepting it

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

### Q1: What do you call the potential for a loss or an incident that may harm the confidentiality, integrity or availability of an organisation's information assets?

`Risk`

**Explanation:**  
Risk is the possibility of loss, not the cause or the weakness.

---

### Q2: What do you call a weakness an attacker could exploit to gain unauthorised access to a system or data?

`Vulnerability`

**Explanation:**  
It is the flaw itself.

---

### Q3: What do you consider a business laptop?

`Asset`

**Explanation:**  
It has value to the organisation.

---

### Q4: From the perspective of legal business, how do you classify ransomware groups?

`Threat`

**Explanation:**  
They are a source of potential harm.

---

### Insight

> Risk needs a threat and a weakness meeting an asset

---

### Common Struggles

- Using the four words interchangeably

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

### Q1: What is the name of the risk assessment methodology developed by NIST?

`NIST SP 800-30`

**Explanation:**  
The NIST publication for risk assessment.

---

### Insight

> The method matters less than applying it consistently

---

### Common Struggles

- Choosing a heavy method for a small question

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

### Q1: Click on View Site, decide whether each suggested safeguard is justified and retrieve the flag.

`THM{Excellent_Risk_Management}`

**Explanation:**  
Shown after judging each safeguard by its value.

---

### Insight

> A safeguard that costs more than the risk is a poor buy

---

### Common Struggles

- Forgetting ongoing costs of a control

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

### Q1: You want to confirm whether the new policy enforcing laptop disk encryption is helping mitigate data breach risk. What are you monitoring?

`Effectiveness`

**Explanation:**  
The question is whether the control does its job.

---

### Q2: You are keeping an eye on new regulations and laws. What are you monitoring?

`Compliance`

**Explanation:**  
Legal and regulatory change is compliance monitoring.

---

### Insight

> Risks change after the assessment is written

---

### Common Struggles

- Filing the register and not revisiting it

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

### Q1: Click on View Site and follow the instructions to retrieve the flag.

`THM{OFFICE_RISK_MANAGED}`

**Explanation:**  
Shown after choosing safeguards by their value to the organisation.

---

### Insight

> The same risk can be accepted by one company and be fatal to another; tolerance depends on the business

---

### Common Struggles

- Forgetting that ARO is per year, so once in ten years is 0.1
- Subtracting the safeguard cost before calculating the new ALE
- Treating acceptance as ignoring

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

- Asset value and criticality should drive alert priority
- A control that is not monitored may already have stopped working
- Supplier access deserves the same scrutiny in logs as internal accounts
