# TryHackMe Room: Unified Kill Chain

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Attack Frameworks)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room covers **Paul Pols' Unified Kill Chain (UKC)**, published in 2017, which describes attacks in 18 phases and complements the Lockheed Martin chain and MITRE ATT&CK.

It covers:

- Kill chains and threat modelling
- Why UKC is more detailed
- Three goals: In, Through, Out

> Real attacks **loop back**; UKC allows for that

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | What is a Kill Chain | Origin | ✔ |
| 3 | Threat Modelling | Reducing risk | ✔ |
| 4 | Introducing UKC | Overview | ✔ |
| 5 | Goal: In | Initial foothold | ✔ |
| 6 | Goal: Through | Network propagation | ✔ |
| 7 | Goal: Out | Actions on objectives | ✔ |
| 8 | Practical | Matching phases | ✔ |
| 9 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Threat modelling and assets
- STRIDE, DREAD, CVSS
- UKC phases and MITRE tactic links
- CIA triad impact

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand why frameworks improve security posture.

---

### Key Learning

- Frameworks help understand, and so defend against, attacker behaviour
- UKC builds on earlier chains

---

Having a framework gives a team a common vocabulary and a way to spot gaps in coverage.

---

### Insight

> A framework is a map, not a defence in itself

---

### Common Struggles

- Learning framework names without using them

---

## Task 2: What is a "Kill Chain"

**Room Objective:**  
Understand the idea.

---

### Key Learning

- A kill chain is the **path of an attack**
- Interrupting it is the defensive aim

---

A kill chain describes the path an attacker takes to approach and intrude a target, so defences can disrupt it.

---

Knowing the path means controls can be placed along it, so one failure does not hand over everything.

---

### Q1: Where does the term "Kill Chain" originate from?

`Military`

**Explanation:**  
It described the stages of an attack.

---

### Insight

> Several places to break the chain beats one strong wall

---

### Common Struggles

- Thinking only about the entry point

---

## Task 3: What is "Threat Modelling"

**Room Objective:**  
Understand how threat modelling reduces risk.

---

### Key Learning

- Threat modelling finds weaknesses **before** an attacker does
- Start from assets and their purpose
- It is repeated as systems change

---

1. Identify systems to secure and their function
2. Assess vulnerabilities and how they could be exploited
3. Plan how to secure them
4. Add policies to prevent recurrence

---

Frameworks such as STRIDE, DREAD and CVSS can support the process. The output is a prioritised list: what matters, how it could be attacked and what will be done.

---

### Q1: What is the technical term for a piece of software or hardware in IT?

`Asset`

**Explanation:**  
Assets are what threat modelling protects.

---

### Insight

> I cannot protect what I have not listed

---

### Common Struggles

- Treating it as a one time document

---

## Task 4: Introducing the Unified Kill Chain

**Room Objective:**  
Compare UKC with other frameworks.

---

### Key Learning

- **18 phases**, released in 2017 by Paul Pols
- Phases can repeat and do not have to be linear
- Covers motivation as well as technique

---

| UKC | Many other frameworks |
|----|----------------------|
| Modern (2017, updated 2022) | Often older |
| 18 phases | A handful of phases |
| Recon through to motivation | Limited coverage |
| Phases can repeat | Mostly linear |

---

Real attackers loop: they discover, escalate, move and discover again on the next host. A model that allows repetition matches incident timelines much better. The phases are grouped into three goals, covered in the next tasks: **In**, **Through** and **Out**.

---

### Q1: In what year was the Unified Kill Chain released?

`2017`

**Explanation:**  
Published by Paul Pols.

---

### Q2: How many phases does the UKC have?

`18`

**Explanation:**  
Grouped into broader goals for study.

---

### Q3: Which phase uses techniques to evade detection?

`Defense Evasion`

**Explanation:**  
Avoiding firewalls, antivirus and IDS.

---

### Q4: Which phase removes data from a network?

`Exfiltration`

**Explanation:**  
Stealing the collected data.

---

### Q5: Which phase is where the attacker achieves their objectives?

`Objectives`

**Explanation:**  
The strategic goal of the attack.

---

### Insight

> Intrusions loop, so my timeline should be allowed to

---

### Common Struggles

- Forcing every event into one forward sequence

---

## Task 5: Goal: In (Initial Foothold)

**Room Objective:**  
Learn the phases that get the attacker inside.

---

### Key Learning

- The **In** goal is getting a foothold
- Preparation, social engineering and exploitation
- Persistence and C2 make the foothold useful

---

| Phase | MITRE | Meaning |
|------|------|--------|
| Reconnaissance | TA0043 | Gather information on systems, people, credentials, topology |
| Weaponization | TA0001 | Set up infrastructure such as a C2 server |
| Social Engineering | TA0001 | Manipulate staff |
| Exploitation | TA0002 | Abuse a vulnerability to execute code |
| Persistence | TA0003 | Keep access: services, backdoors |
| Defence Evasion | TA0005 | Avoid security controls |
| Command & Control | TA0011 | Communicate with the target |
| Pivoting | TA0008 | Reach systems not otherwise accessible |

The tactic IDs are listed as the room presents them.

---

The aim of this group is a reliable position inside. Pivoting appears here as well, because the first system gained is often only a way to reach the ones that matter.

---

### Q1: What email tactic gains a foothold?

`Phishing`

**Explanation:**  
A common delivery route for initial access.

---

### Q2: Impersonating an employee to request a password reset is a form of what?

`Social Engineering`

**Explanation:**  
It manipulates a person.

---

### Q3: Setting up the C2 server belongs to which phase?

`Weaponization`

**Explanation:**  
Preparing infrastructure.

---

### Q4: Exploiting a vulnerability is which phase?

`Exploitation`

**Explanation:**  
Code execution through a weakness.

---

### Q5: Moving from one system to another is an example of?

`Pivoting`

**Explanation:**  
One host is used to reach another.

---

### Q6: Leaving a malicious service to log back in is what?

`Persistence`

**Explanation:**  
It keeps access over time.

---

### Insight

> The first host is rarely the target

---

### Common Struggles

- Closing an incident after cleaning the entry host

---

## Task 6: Goal: Through (Network Propagation)

**Room Objective:**  
Learn what happens after the foothold.

---

### Key Learning

- The **Through** goal is widening control inside the network
- Discovery, escalation, credentials and lateral movement
- This is where most of the dwell time can be seen

---

| Phase | Meaning |
|------|--------|
| Pivoting | Use the host as a staging point and tunnel |
| Discovery | Accounts, permissions, software, shares, configuration |
| Privilege Escalation | Reach SYSTEM/root or admin level |
| Execution | Run trojans, scripts, scheduled tasks |
| Credential Access | Keylogging, credential dumping |
| Lateral Movement | Move to target systems |

---

Each step feeds the next: discovery shows what exists, credentials open it and lateral movement gets there. Internal telemetry such as logons and process creation is what exposes this, since perimeter tools see little of it.

---

### Q1: Failed logins from an administrator account suggest which phase is the goal?

`Privilege Escalation`

**Explanation:**  
The attacker wants higher permissions.

---

### Q2: Mimikatz dumping secrets corresponds to which phase?

`Credential Access`

**Explanation:**  
It steals passwords and hashes.

---

### Insight

> Valid stolen credentials make an attacker harder to spot

---

### Common Struggles

- Monitoring only the perimeter

---

## Task 7: Goal: Out (Action on Objectives)

**Room Objective:**  
Understand the final phases.

---

### Key Learning

- The **Out** goal is acting on the objective
- Collection and exfiltration hit confidentiality
- Impact hits integrity and availability

---

| Phase | Effect |
|------|-------|
| Collection | Gather valuable data (confidentiality) |
| Exfiltration | Steal it, often compressed and encrypted |
| Impact | Disrupt or destroy (integrity, availability) |
| Objectives | The strategic goal, such as ransom or reputation damage |

---

Mapping the final phase to the CIA triad helps describe business damage to people who do not follow the technical detail.

---

### Q1: A large traffic spike to an unknown IP could be which phase?

`Exfiltration`

**Explanation:**  
A lot of data is leaving.

---

### Q2: Public release of personal data affects which part of the CIA triad?

`Confidentiality`

**Explanation:**  
Data was disclosed without authorisation.

---

### Insight

> Say which part of CIA was affected and the impact becomes clear

---

### Common Struggles

- Mixing up Collection with Exfiltration

---

## Task 8: Practical

**Room Objective:**  
Match attacker actions to phases.

---

### Key Learning

- Match each action to the goal it serves
- Decide In, Through or Out first
- Then pick the phase within it

---

I grouped first by In, Through or Out and then chose the phase, which narrows the options.

---

### Q1: What flag do you get after matching the scenarios?

`THM{UKC_SCENARIO}`

**Explanation:**  
Awarded when each action was in the right phase.

---

### Insight

> Choose the goal first, then the phase

---

### Common Struggles

- Confusing Pivoting with Lateral Movement

---

## Task 9: Conclusion

### Key Learning

- UKC helps reconstruct a full attack
- It complements ATT&CK and does not replace it

---

- UKC extends earlier kill chains and helps reconstruct attacks

---

UKC gives the order and purpose of an intrusion, and ATT&CK gives detailed techniques within each part.

---

### Insight

> One framework for the story, another for the detail

---

### Common Struggles

- Looking for a single framework that does everything

---

# Tools / Technologies Introduced

- Mimikatz (as a detection example)
- MITRE ATT&CK tactic references

---

# UKC Cheat Sheet

```text
In      : Recon -> Weaponize -> Social Eng -> Exploit -> Persist -> Evade -> C2 -> Pivot
Through : Pivot -> Discovery -> PrivEsc -> Execution -> Credentials -> Lateral Movement
Out     : Collection -> Exfiltration -> Impact -> Objectives
```

---

# Reflection

This fits incident reconstruction better than a strictly linear model.

> **In → Through → Out**

### From a SOC / DFIR POV

- Place each finding in a phase to see gaps in the timeline
- Expect discovery and lateral movement to repeat
