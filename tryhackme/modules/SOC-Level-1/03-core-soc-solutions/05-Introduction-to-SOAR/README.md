# TryHackMe Room: Introduction to SOAR

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (SOC Automation)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room introduces **Security Orchestration, Automation and Response (SOAR)** and how playbooks reduce repetitive SOC work.

It covers:

- Traditional SOC challenges
- Orchestration, Automation, Response
- Playbooks for phishing and CVE patching
- A threat intelligence workflow exercise

> SOAR = **connect the tools, automate the routine, keep the analyst for judgement**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Traditional SOC and Challenges | Problems | ✔ |
| 3 | Overcoming Challenges with SOAR | Capabilities | ✔ |
| 4 | Building SOAR Playbooks | Examples | ✔ |
| 5 | Threat Intel Workflow Practical | Manual vs automated | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Alert fatigue
- Orchestration and playbooks
- Automated response
- Where human decisions remain

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand the problem SOAR is built to solve.

---

### Key Learning

- SOAR = **Security Orchestration, Automation and Response**
- It connects tools and runs playbooks
- It records actions in cases

---

### Insight

> The aim is to remove repetition, not analysts

---

### Common Struggles

- Expecting SOAR to detect threats by itself

---

## Task 2: Traditional SOC and Challenges

**Room Objective:**  
Know what slows a SOC down.

---

### Key Learning

- Alert fatigue, too many tools, manual steps and staff shortage
- Copying between tools wastes time
- Repetition leads to missed alerts

---

### SOC Capabilities

- Monitoring and detection
- Recovery and remediation
- Threat intelligence
- Communication

---

### Challenges

| Challenge | Effect |
|----------|-------|
| Alert fatigue | Too many alerts, many false or incomplete |
| Disconnected tools | Switching between firewall, EDR and others |
| Manual processes | Undocumented knowledge, slow response |
| Talent shortage | Overloaded analysts, longer incidents |

---

An analyst handling one alert may open a SIEM, a threat intelligence site, an email console and a ticketing tool, copying the same indicator into each. Multiplied across a shift, that is where time goes and where mistakes appear.

---

### Q1: What is the overload of security events in a SOC called?

`Alert Fatigue`

**Explanation:**  
Volume wears analysts down and real events get missed.

---

### Insight

> Tired analysts close real alerts

---

### Common Struggles

- Solving noise only by working faster

---

## Task 3: Overcoming SOC Challenges with SOAR

**Room Objective:**  
Learn the three capabilities.

---

### Key Learning

- **Orchestration** connects tools, **automation** runs steps, **response** acts
- A **playbook** defines the steps

---

| Capability | Meaning |
|-----------|--------|
| Orchestration | Connects tools in one interface with defined workflows |
| Automation | Runs those steps without manual clicks |
| Response | Takes action: block an IP, disable a user, open a ticket |

SOAR also gives ticketing and case management.

---

### Example: VPN Brute Force Playbook

1. Receive the alert from SIEM
2. Check whether the user normally uses the IP
3. Check IP reputation
4. Look for successful logins
5. Disable the account, block the IP, open a ticket

Playbooks branch: each result decides the next step.

---

### Do We Still Need Analysts?

Yes. Complex investigations, business context and writing the playbooks all need people.

---

### Q1: Connecting security tools into seamless workflows is known as?

`Orchestration`

**Explanation:**  
It is the coordinating part of SOAR.

---

### Q2: What is a predefined list of actions to handle an incident called?

`Playbook`

**Explanation:**  
It tells the tool and the analyst what to do next.

---

### Insight

> Automate the repeatable, review the risky

---

### Common Struggles

- Mixing up orchestration and automation

---

## Task 4: Building SOAR Playbooks

**Room Objective:**  
Follow two real playbook designs.

---

### Key Learning

- Automate lookups and routine actions
- Keep humans on judgement and risky actions

---

### Phishing Playbook

- Create a ticket
- Check for a URL or attachment
- If neither, notify the user
- If present, analyse and check threat intelligence
- Remediate if confirmed

---

### CVE Patching Playbook

- Collect new CVEs from advisory lists
- Analyse and assess risk
- Create a patching ticket
- Test before production
- If still vulnerable, build a mitigation plan

Analysts still appear at key decision points in both.

---

### Q1: Is manual analysis vital within a SOAR workflow?

`yay`

**Explanation:**  
Some verification and decisions cannot be automated.

---

### Q2: Where does the CVE Patching playbook fetch new CVEs?

`Advisory lists`

**Explanation:**  
They are the input to the playbook.

---

### Q3: If assets are still vulnerable after patching, what is developed next?

`mitigation plan`

**Explanation:**  
It reduces the risk until a fix works.

---

### Insight

> A playbook shows where a human still has to decide

---

### Common Struggles

- Automating a blocking action with no check

---

## Task 5: Threat Intel Workflow Practical

**Room Objective:**  
Decide which steps of a threat intelligence workflow should be manual or automated.

---

### Key Learning

- Collect, enrich and block automatically, review the uncertain ones
- Lookups are safe to automate
- Disruptive actions deserve approval

---

The exercise asks which steps in a threat intelligence workflow a person should keep. My rule of thumb: if the step is a lookup or a copy, automate it; if being wrong would disrupt the business, have a person confirm.

---

### Q1: What is the flag received?

`THM{AUT0M@T1N6_S3CUR1T¥}`

**Explanation:**  
Awarded when every step was set correctly.

---

### Insight

> Automation repeats mistakes as reliably as it repeats good work

---

### Common Struggles

- Treating every step as safe to automate

---

## Task 6: Conclusion

### Key Learning

- Playbooks make response consistent and quicker
- Playbooks encode the process
- Analysts still handle judgement

---

- SOAR addresses fatigue, manual work and disconnected tools
- It supports analysts rather than replacing them

---

### Insight

> SOAR sits on top of the SIEM and EDR and does not replace them

---

### Common Struggles

- Building playbooks before the manual process is clear

---

# Tools / Technologies Introduced

- SOAR platforms
- SIEM, EDR, IAM, ticketing and threat intelligence integrations

---

# Playbook Cheat Sheet

1. Trigger
2. Enrich
3. Decide (branch)
4. Act
5. Ticket and document

---

# Reflection

Knowing the manual process comes before automating it.

> **Process first, automation second**

### From a SOC / DFIR POV

- Playbooks make responses consistent and recorded
- Automated actions should leave a trail for later review
