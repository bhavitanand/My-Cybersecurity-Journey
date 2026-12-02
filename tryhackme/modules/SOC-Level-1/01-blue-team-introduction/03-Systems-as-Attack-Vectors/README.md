# TryHackMe Room: Systems as Attack Vectors

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (System Defence)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room looks at how attackers go after **systems** directly, with or without a user's help.

It covers:

- What counts as a system
- Ways systems are attacked
- Software vulnerabilities and CVEs
- Misconfigurations
- Mitigation measures

> A trained gatekeeper does not help if **the lock on the gate is broken**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Definition of System | Value of systems | ✔ |
| 3 | Attacks on Systems | Attack paths | ✔ |
| 4 | Vulnerabilities | CVEs and patching | ✔ |
| 5 | Misconfigurations | Setup mistakes | ✔ |
| 6 | Practice | Remediation scenario | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Systems and their attack value
- Human-led, vulnerability and supply chain attacks
- Zero-day and CVE
- Vulnerability vs misconfiguration
- Patch management and hardening

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand systems as an attack vector, following on from humans.

---

### Key Learning

- Systems can be attacked with or without a person's help
- Software flaws, configuration and supply chain are separate routes
- One exposed system can open the rest

---

### Insight

> Humans are one door, exposed systems are another

---

### Common Struggles

- Assuming every breach starts with a click

---

## Task 2: Definition of System

**Room Objective:**  
Understand what a system is and why it is worth attacking.

---

### Key Learning

- A system is any machine or service that stores or processes data
- One compromised system can lead to many

---

### What is a System?

A physical server, a lab machine, or a cloud platform such as Microsoft 365: wherever the data lives.

Phishing one user compromises **one mailbox**. Breaching the mail server gives control of **thousands**.

---

### Attack Value

| Breached system | What the attacker gains |
|----------------|------------------------|
| Student's laptop | Game account theft, botnet member |
| Senior IT admin's laptop at a bank | Route into internal banking systems |
| Law firm's mail server | All mailboxes, then blackmail |
| Server in an industrial network | Ransomware across the network |
| Government website panel | Defacement or activism |

---

### Q1: Can cyber attacks happen without victim intervention (Yea/Nay)?

`Yea`

**Explanation:**  
Insecure systems can be attacked directly, without users knowing.

---

### Q2: Can a breach of just a single system lead to disastrous consequences (Yea/Nay)?

`Yea`

**Explanation:**  
A single critical server can expose a whole organisation.

---

### Insight

> The value of a system decides how hard attackers will try

---

### Common Struggles

- Treating all hosts as equally important
- Forgetting cloud services are systems too

---

## Task 3: Attacks on Systems

**Room Objective:**  
Understand the main ways initial access to a system happens.

---

### Key Learning

- Routes in: **vulnerabilities, misconfigurations, supply chain** and stolen access
- Supply chain attacks arrive through software already trusted

---

In most serious attacks the first goal is **access**. What follows depends on motive: data theft, ransomware or destruction.

| Path | How it happens |
|------|---------------|
| Human-led | Malicious USB, pirated software, reused passwords |
| Vulnerabilities | Software flaws, weak passwords, unrestricted access |
| Supply chain | A trusted app or library pushes a malicious update |

---

### Numbers from the Room

- 81% of breaches involve stolen or breached passwords
- Over 40,000 vulnerabilities were published in 2024
- More than 300 were actively exploited in major attacks

---

### Supply Chain Examples

- SolarWinds
- 3CX
- Lottie Player, an animation library that also affected TryHackMe

---

### Q1: What is the term for a security flaw that can be exploited to breach a system?

`Vulnerability`

**Explanation:**  
A weakness in software that an attacker can use.

---

### Q2: What is the name of the attack when malware comes from a trusted app or library?

`Supply Chain`

**Explanation:**  
The compromise arrives through something the victim already trusts.

---

### Insight

> You can be breached by software you did everything right with

---

### Common Struggles

- Not knowing what software runs in the environment
- Assuming trusted updates are always safe

---

## Task 4: Vulnerabilities

**Room Objective:**  
Understand how vulnerabilities are tracked and handled.

---

### Key Learning

- A **CVE** identifies a known vulnerability
- Patch where a fix exists, mitigate where it does not

---

### Key Terms

| Term | Meaning |
|------|--------|
| Zero-day | Attackers find the flaw before defenders do |
| CVE | Public identifier for a vulnerability |
| Patch | The vendor's fix |

Some flaws hide for years: **Shellshock** existed from 1992 but was found in 2014.

Once a CVE is public it becomes a race between attackers writing exploits and defenders patching.

---

### While Waiting for a Patch

- Restrict access to trusted IPs
- Apply the vendor's temporary measures
- Block known attack patterns on IPS or WAF
- Monitor closely for signs of exploitation

---

### Q1: What is the CVE for the critical SharePoint vulnerability dubbed "ToolShell"?

`CVE-2025-53770`

**Explanation:**  
The identifier assigned to ToolShell.

---

### Q2: How would you respond to a detected vulnerability on your system?

`Patch`

**Explanation:**  
Patching removes the flaw; everything else only reduces exposure.

---

### Insight

> Public CVE = the clock has started

---

### Common Struggles

- Delaying patches on internet-facing systems
- Thinking there is nothing to do before a patch exists

---

## Task 5: Misconfigurations

**Room Objective:**  
Separate configuration mistakes from software bugs.

---

### Key Learning

- A misconfiguration is a **choice**, so no vendor patch fixes it
- Penetration tests and audits find them

---

A **misconfiguration** is a mistake in how a system was set up, often made to keep things convenient.

### Real-World Examples

- A "123456" password exposing millions of job application chats
- A misconfigured cloud setup leading to a breach of 106 million bank customers
- Badly configured smart fridges used in botnet attacks

---

### Finding Them

| Method | Description |
|--------|------------|
| Penetration testing | Ethical hackers simulate an attack and report flaws |
| Vulnerability scans | Tools find default passwords and outdated software |
| Configuration audits | Manual review against benchmarks such as CIS |

---

### Q1: Can a system patch or software update fix the misconfigurations (Yea/Nay)?

`Nay`

**Explanation:**  
The software is not broken; the settings are.

---

### Q2: Which activity involves an authorized cyber attack to detect the misconfigurations?

`Penetration Testing`

**Explanation:**  
It tests the system the way an attacker would, with permission.

---

### Insight

> Fully patched does not mean secure

---

### Common Struggles

- Calling every weakness a "vulnerability that needs a patch"
- Only finding misconfigurations after they are exploited

---

## Task 6: Practice

**Room Objective:**  
Decide what to do with at-risk systems and plan remediation.

---

### Key Learning

- Decide per system: patch, reconfigure or restrict
- Patch software flaws, reconfigure weak settings
- Restrict exposure while waiting for a fix

---

### Mitigation Measures

| Measure | Purpose |
|---------|--------|
| Patch management | Track and patch vulnerable systems |
| Training for IT | Avoid risky configurations |
| Network protection | Limit access to trusted people or IPs |
| Antivirus | Stop or detect many attacks |

Systems cannot be trained to spot attacks, but the people configuring them can.

---

### Q1: What flag did you receive after completing the "Systems at Risk" challenge?

`THM{patch_or_reconfigure?}`

**Explanation:**  
Awarded for choosing the right action for each system.

---

### Q2: What flag did you receive after completing the "Remediation Plan" challenge?

`THM{best_systems_defender!}`

**Explanation:**  
Awarded for building a sound remediation plan.

---

### Insight

> The fix depends on whether the fault is in the code or in the setup

---

### Common Struggles

- Answering every finding with "patch it"

---

## Task 7: Conclusion

### Key Learning

- Know what you run, then keep it patched and configured
- Keep an asset list with owners
- Test for weaknesses before attackers do

---

- SOC analysts rarely manage systems, but need to understand attacks on them
- Share what you learn with IT
- Useful reading: The DFIR Report, CISA's Known Exploited Vulnerabilities catalogue

---

### Insight

> An asset nobody knows about is never patched

---

### Common Struggles

- Forgetting old or test systems

---

# Tools / Technologies Introduced

- Vulnerability scanners
- IPS / WAF
- Antivirus

---

# Remediation Cheat Sheet

| Problem | Response |
|--------|---------|
| Vulnerability | Patch (restrict access meanwhile) |
| Zero-day | Apply workarounds and monitor |
| Misconfiguration | Reconfigure and audit |
| Supply chain | Find affected hosts, isolate, update |

---

# Reflection

Attackers do not separate "hacking people" from "hacking systems"; they take whichever path is easier.

> **Humans + Systems = the attack surface I will be monitoring**

### From a SOC / DFIR POV

- Know which systems are critical before an alert arrives
- Watch for exploitation attempts after a CVE is published
- Decide early whether the cause is a bug or a setup mistake
