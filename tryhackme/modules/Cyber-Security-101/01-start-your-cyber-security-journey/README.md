<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-cyber-security-101-01-start-your-cyber-security-journey.svg" alt="Start Your Cyber Security Journey banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Module: Start Your Cyber Security Journey

**Path:** Cyber Security 101  
**Module Type:** Theory + Light Hands-on  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/dsicyber1013n3"><img src="https://cdn-images.tryhackme.com/room-icons/c701983f3abc14e64ebd0c45a3677556ffc4c36ee4ca830987a14330b9c9f5ad.5de96d9ca744773ea7ef8c00-1777535212777" width="56" alt="Defensive Security Intro" title="Defensive Security Intro"></a>
  <a href="https://tryhackme.com/room/searchskills"><img src="https://cdn-images.tryhackme.com/room-icons/searchskills-1785241452249.png" width="56" alt="Search Skills" title="Search Skills"></a>
  <a href="https://tryhackme.com/room/offensivesecurityintrokK"><img src="https://cdn-images.tryhackme.com/room-icons/85c37a8504a5db86f501beb204d2b78e8e7270d05ee0b036a4324cf48e04fecf.66704dd0e54a1f39bff7b1a1-1735573222714" width="56" alt="Offensive Security Intro" title="Offensive Security Intro"></a>
  <a href="https://tryhackme.com/room/passiverecon"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735574284071" width="56" alt="Passive Reconnaissance" title="Passive Reconnaissance"></a>
</p>
<!-- /viz:icons -->

---

## Summary

This module establishes the research discipline and foundational mindset required to progress in cyber security. While the Offensive and Defensive Security rooms reinforce previously covered fundamentals, the Search Skills room expands practical research, OSINT awareness, vulnerability indexing, and documentation navigation.

Although technically simple, this module builds a critical professional skill: structured information retrieval and validation.

---

## Scope Context

**Reinforces:**
- Offensive Security fundamentals (ethical hacking mindset)
- Defensive Security lifecycle (SOC & Incident Response concepts)

**Introduces / Expands:**
- Structured evaluation of online information
- Advanced search engine operators
- Specialized cyber search engines (Shodan, Censys)
- Threat intelligence platforms (VirusTotal, HIBP)
- CVE indexing & exploit sourcing workflow
- Official technical documentation usage
- Social media as OSINT surface

This module primarily strengthens research capability rather than introducing complex technical depth.

---

## Module Overview

This module contains three rooms:

1. Offensive Security Intro  
2. Defensive Security Intro  
3. Search Skills  

The first two act as reinforcement.  
The third builds structured research and information-validation skills.

---

## Rooms in This Module

| Order | Room Name | Primary Focus | Status |
|-------|------------|--------------|--------|
| 1 | Offensive Security Intro | Ethical Hacking Fundamentals | ✔ |
| 2 | Defensive Security Intro | Blue Team Fundamentals | ✔ |
| 3 | Search Skills | Research & Information Evaluation | ✔ |

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Scope and permission")
    n1("Reconnaissance")
    n2("Enumeration")
    n3("Finding")
    n4("Report")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c4
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Start Your Cyber Security Journey))
    Offensive Security Intro
      Ethical Hacking Fundamentals
    Defensive Security Intro
      Blue Team Fundamentals
    Search Skills
      Research & Information Evaluation
```

---
<!-- /viz:diagram -->

# Room Notes & Key Learnings

---

# Room: Offensive Security Intro

**Room Objective:**  
Reinforce how ethical hackers simulate attacks to identify vulnerabilities.

## Key Concepts Reinforced

- Ethical hacking boundaries
- Authorization requirements
- Vulnerability identification
- Enumeration importance

## Security Relevance

Revisiting this content reinforces:
- How exposed endpoints are discovered
- Why enumeration precedes exploitation
- The offensive mindset required to anticipate attacker behavior

This serves as conceptual reinforcement rather than new technical depth.

---

# Room: Defensive Security Intro

**Room Objective:**  
Reinforce defensive security roles and structured incident response methodology.

## Core Concepts Reinforced

- Blue Team responsibilities
- SOC monitoring
- Digital Forensics
- Incident Response lifecycle:
  - Preparation
  - Detection & Analysis
  - Containment
  - Recovery
  - Post-Incident Review

## Security Relevance

This aligns directly with SOC and DFIR progression.

Reinforces:
- Log monitoring discipline
- Detection vs prevention distinction
- Structured incident handling processes

---

# Room: Search Skills

**Room Objective:**  
Develop structured research techniques and specialized cyber-security search workflows.

---

## What This Room Covered

---

### 1️⃣ Evaluation of Search Results

Not all online content is authoritative.

Evaluation framework:
- Source credibility
- Evidence & logical reasoning
- Bias detection
- Corroboration across independent sources

Key terminology:
- **Snake Oil** → Fraudulent or bogus cryptographic/security product

### Security Relevance

Critical for:
- Avoiding misinformation
- Validating exploit reliability
- Evaluating tool legitimacy

---

### 2️⃣ Advanced Search Operators

## Google Search Operators

| Operator | Function | Example |
|----------|----------|----------|
| `"exact phrase"` | Exact phrase match | `"passive reconnaissance"` |
| `site:` | Restrict to domain | `site:tryhackme.com writeups` |
| `-` | Exclude term | `pyramids -tourism` |
| `filetype:` | Restrict file format | `filetype:pdf cyber warfare report` |

Example from lab:
```
filetype:pdf cyber warfare report
```

### Security Relevance

Used for:
- Discovering exposed documents
- Finding technical reports
- Targeted reconnaissance
- OSINT document hunting

---

### 3️⃣ Specialized Search Engines

---

## Shodan

Search engine for internet-connected devices.

Example query:
```
apache 2.4.1
```

Used to:
- Identify exposed services
- Detect outdated software
- Map global exposure

---

## Censys

Focuses on:
- Hosts
- Certificates
- Domains
- Internet assets

Used for:
- Port auditing
- Certificate enumeration
- Infrastructure mapping

---

## VirusTotal

Capabilities:
- File hash lookup
- Multi-engine malware scanning
- Community threat insight

Security Use Case:
- IOC validation
- Malware triage
- Threat enrichment

---

## Have I Been Pwned (HIBP)

Purpose:
- Check email exposure in breaches

Security relevance:
- Credential exposure tracking
- Password reuse risk awareness

---

### 4️⃣ Vulnerabilities & Exploit Research

---

## CVE (Common Vulnerabilities and Exposures)

Standardized format:
```
CVE-YYYY-XXXX
```

Maintained by:
- MITRE

Used for:
- Vulnerability tracking
- Cross-team communication
- Alert correlation

Example:
- CVE-2024-3094 (xz backdoor)

---

## Exploit Database

Provides:
- Public exploit code
- Verified PoCs

Security importance:
- Red team research
- Blue team threat modeling

---

## GitHub

Contains:
- Proof-of-concept scripts
- CVE exploit implementations
- Security tooling

Security implication:
Attack techniques are publicly accessible.

---

### 5️⃣ Technical Documentation

---

## Linux Manual Pages

Command:
```
man <command>
```

Exit manual:
```
q
```

Example:
```
man ip
```

Learned:
- Official documentation is authoritative
- Commands often have overlooked flags

---

## Windows Technical Documentation

Example:
```
netstat -b
```

Displays:
- Executable associated with active connections

---

### 6️⃣ Social Media & News as OSINT

Platforms:
- LinkedIn
- Facebook
- Security news outlets

Security relevance:
- Employee OSINT
- Oversharing risk
- Threat intelligence monitoring
- Credential recovery question exposure

---

# Additional Room Questions

> [!NOTE]
> I completed these rooms a long time ago and no longer have my answers to these questions, so these particular answers are taken from the sources referenced here, with credit to their authors. All other answers in this writeup are my own.

## Offensive Security Intro

References: [REMMY2027 on GitHub](https://github.com/REMMY2027/cybersecurity-portfolio/blob/main/TryHackMe/intro-to-cyber-security/offensive-security-intro.md), [THM Flags](https://thmflags.gitbook.io/thm-walkthroughs/difficulty-info/intro-to-offensive-security)

### Task 1

#### Q1: Term for simulating an attacker to find weaknesses?

`Offensive Security`

> [!NOTE]
> **Explanation:**  
> Testing with permission.

### Task 2

#### Q1: Bank account number in FakeBank?

`8881`

> [!NOTE]
> **Explanation:**  
> Shown on the account page.

### Task 3

#### Q1: The other hidden URL?

`http://fakebank.thm/bank-transfer`

> [!NOTE]
> **Explanation:**  
> Found by directory enumeration.

### Task 4

#### Q1: Green words after the balance turns positive?

`BANK-HACKED`

> [!NOTE]
> **Explanation:**  
> The room's confirmation message.

## Defensive Security Intro

References: the room's [Security Hub lab](https://static-labs.tryhackme.cloud/apps/dsi-explorer/) and answer options

### Task 1

#### Q1: What does a defender do when a hack is detected?

`Investigate and stop the hackers`

> [!NOTE]
> **Explanation:**  
> Understand the attack, then contain it.

### Task 2

#### Q1: Address the attack is coming from?

`32.122.195.63`

> [!NOTE]
> **Explanation:**  
> Read from the dashboard alerts.

### Task 3

#### Q1: Latest URL the attacker found?

`https://fakebank.thm/admin`

> [!NOTE]
> **Explanation:**  
> An admin page should not be exposed.

### Task 4

#### Q1: Flag shown when the attacker is stopped?

`THM{threat_stopped}`

> [!NOTE]
> **Explanation:**  
> Shown once the attacker is blocked.

## Search Skills

References: [Alexandroskw on GitHub](https://github.com/Alexandroskw/soc-analyst-writeups/blob/HEAD/TryHackMe/Cybersecurity%20101/01_Start%20your%20cybersecurity%20journey/TryHackMe%20%E2%80%94%20Search%20skills.md)

### Task 2

#### Q1: Domain tied to 185.243.115.47?

`tryhackme.thm`

> [!NOTE]
> **Explanation:**  
> Found by searching the address.

### Task 3

#### Q1: Vendors that flagged the file?

`52`

> [!NOTE]
> **Explanation:**  
> Counts change as vendors update.

### Task 4

#### Q1: CVSS rating of the vulnerability?

`10`

> [!NOTE]
> **Explanation:**  
> The top of the scale.

### Task 5

#### Q1: Example command from the manual page?

`nc host.example.com 42`

> [!NOTE]
> **Explanation:**  
> Manual pages include usage examples.

### Task 6

#### Q1: Script in the repository that demonstrates the vulnerability?

`exploit.py`

> [!NOTE]
> **Explanation:**  
> Public repositories often hold proof of concept scripts.

---

# Tools & Resources Introduced

- Google Advanced Search Operators
- Shodan
- Censys
- VirusTotal
- Have I Been Pwned
- CVE Database (MITRE)
- Exploit Database
- GitHub (PoCs)
- Linux `man` pages
- Microsoft Technical Docs

---

# Commands & Key Terms to Remember

```text
man <command>        # View Linux manual
q                    # Exit manual
netstat -b           # Windows: show executable tied to connections
ss                   # Linux replacement for netstat
cat                  # Stands for "concatenate"
filetype:pdf         # Google file search
site:domain.com      # Restrict search
"exact phrase"       # Exact match search
CVE-YYYY-XXXX        # Vulnerability identifier format
```

---

# Overall Module Reflection

Difficulty: Very Easy  
Conceptual Weight: Foundational Reinforcement  

The majority of the module reinforced previously understood offensive and defensive principles. The primary value lies in formalizing search discipline and introducing specialized cyber security information sources.

Key outcome:

Cyber security professionals must master not only tools and exploits but also structured research, validation, and documentation navigation.

This module strengthens:
- Information validation discipline
- Vulnerability tracking workflow
- Threat intelligence sourcing
- OSINT awareness
- Research efficiency

---
