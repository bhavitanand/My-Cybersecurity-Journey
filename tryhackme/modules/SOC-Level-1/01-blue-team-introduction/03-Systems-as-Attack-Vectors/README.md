<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-01-blue-team-introduction-03-systems-as-attack-vectors.svg" alt="Systems as Attack Vectors banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Systems as Attack Vectors

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (System Defence)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/systemsattackvectors"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1753706422658" width="110" alt="Systems as Attack Vectors room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/systemsattackvectors"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Unpatched flaw")
    n1("System compromised")
    n2("Misconfiguration")
    n3("Poisoned supplier")
    n4("Patching and hardening")
    n0 --> n1
    n2 --> n1
    n3 --> n1
    n1 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c0
    class n3 c0
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Systems as Attack Vectors))
    Introduction
      Room goals
    Definition of System
      Value of systems
    Attacks on Systems
      Attack paths
    Vulnerabilities
      CVEs and patching
    Misconfigurations
      Setup mistakes
    Practice
      Remediation scenario
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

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

> [!TIP]
> Humans are one door, exposed systems are another

---

### Common Struggles

> [!WARNING]
> - Assuming every breach starts with a click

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

> [!NOTE]
> **Explanation:**  
> Insecure systems can be attacked directly, without users knowing.

---

### Q2: Can a breach of just a single system lead to disastrous consequences (Yea/Nay)?

`Yea`

> [!NOTE]
> **Explanation:**  
> A single critical server can expose a whole organisation.

---

### Insight

> [!TIP]
> The value of a system decides how hard attackers will try

---

### Common Struggles

> [!WARNING]
> - Treating all hosts as equally important
> - Forgetting cloud services are systems too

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

> [!NOTE]
> **Explanation:**  
> A weakness in software that an attacker can use.

---

### Q2: What is the name of the attack when malware comes from a trusted app or library?

`Supply Chain`

> [!NOTE]
> **Explanation:**  
> The compromise arrives through something the victim already trusts.

---

### Insight

> [!TIP]
> You can be breached by software you did everything right with

---

### Common Struggles

> [!WARNING]
> - Not knowing what software runs in the environment
> - Assuming trusted updates are always safe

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

> [!NOTE]
> **Explanation:**  
> The identifier assigned to ToolShell.

---

### Q2: How would you respond to a detected vulnerability on your system?

`Patch`

> [!NOTE]
> **Explanation:**  
> Patching removes the flaw; everything else only reduces exposure.

---

### Insight

> [!TIP]
> Public CVE = the clock has started

---

### Common Struggles

> [!WARNING]
> - Delaying patches on internet-facing systems
> - Thinking there is nothing to do before a patch exists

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

> [!NOTE]
> **Explanation:**  
> The software is not broken; the settings are.

---

### Q2: Which activity involves an authorized cyber attack to detect the misconfigurations?

`Penetration Testing`

> [!NOTE]
> **Explanation:**  
> It tests the system the way an attacker would, with permission.

---

### Insight

> [!TIP]
> Fully patched does not mean secure

---

### Common Struggles

> [!WARNING]
> - Calling every weakness a "vulnerability that needs a patch"
> - Only finding misconfigurations after they are exploited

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

> [!NOTE]
> **Explanation:**  
> Awarded for choosing the right action for each system.

---

### Q2: What flag did you receive after completing the "Remediation Plan" challenge?

`THM{best_systems_defender!}`

> [!NOTE]
> **Explanation:**  
> Awarded for building a sound remediation plan.

---

### Insight

> [!TIP]
> The fix depends on whether the fault is in the code or in the setup

---

### Common Struggles

> [!WARNING]
> - Answering every finding with "patch it"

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

> [!TIP]
> An asset nobody knows about is never patched

---

### Common Struggles

> [!WARNING]
> - Forgetting old or test systems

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

> [!IMPORTANT]
> - Know which systems are critical before an alert arrives
> - Watch for exploitation attempts after a CVE is published
> - Decide early whether the cause is a bug or a setup mistake
