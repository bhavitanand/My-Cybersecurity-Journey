<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-cyber-security-101-13-build-your-cyber-security-career.svg" alt="Build Your Cyber Security Career — Module Writeup banner" width="100%">
</p>
<!-- /viz:banner -->

# Build Your Cyber Security Career — Module Writeup

This module establishes the **theoretical foundation of cybersecurity** and connects it to **real-world SOC, DFIR, and organizational security practices**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/careersincybersnwtz"><img src="https://cdn-images.tryhackme.com/room-icons/8e875a7b45d0b70c5f7f6f8adbbf2794c0bfcd4858fa3bf4481dfffe4da7b56e.5de96d9ca744773ea7ef8c00-1782818141370" width="56" alt="Careers in Cyber" title="Careers in Cyber"></a>
  <a href="https://tryhackme.com/room/securityprinciples"><img src="https://cdn-images.tryhackme.com/room-icons/securityprinciples-1785241452480.png" width="56" alt="Security Principles" title="Security Principles"></a>
  <a href="https://tryhackme.com/room/training"><img src="https://cdn-images.tryhackme.com/room-icons/training-1785241453838.png" width="56" alt="Training Impact on Teams" title="Training Impact on Teams"></a>
</p>
<!-- /viz:icons -->

---

## Module Overview

| Room | Focus |
|------|------|
| Security Principles | Core security models & concepts |
| Careers in Cyber | Industry roles & responsibilities |
| Training Impact on Teams | Organizational security maturity |

---

# Security Principles

## Why This Matters (SOC/DFIR Context)

Every alert, incident, or investigation maps back to:
- **Confidentiality breach → Data leak**
- **Integrity breach → Tampering / malware**
- **Availability breach → DoS / ransomware**

---

## CIA Triad (Operational View)

| Component | Real SOC Example |
|----------|----------------|
| Confidentiality | Credential dumping (LSASS access) |
| Integrity | Log tampering / file modification |
| Availability | Service outage / ransomware |

**Flag:** `THM{CIA_TRIAD}`

---

## DAD Triad (Attacker Perspective)

| Attack Type | Example |
|------------|--------|
| Disclosure | Database breach |
| Alteration | Config/log modification |
| Destruction | System shutdown / encryption |

---

## Security Models (Why You Should Care)

| Model | Use in Real World |
|------|-----------------|
| Bell-LaPadula | Access control systems (clearance levels) |
| Biba | Data integrity pipelines |
| Clark-Wilson | Financial systems / transaction validation |

**Flag:** `THM{SECURITY_MODELS}`

---

## Core Principles in Practice

### Defence-in-Depth
- Firewall → EDR → SIEM → IAM  
- **Failure of one ≠ total compromise**

### Zero Trust
- Every request = verified  
- Common in:
  - Cloud environments
  - Enterprise networks  

### Trust but Verify
- Logging + monitoring  
- Example: SIEM alert validation  

---

## ISO/IEC 19249 (Real Mapping)

| Principle | SOC Example |
|----------|------------|
| Least Privilege | RBAC in SIEM |
| Attack Surface Reduction | Disable unused ports/services |
| Fail-Safe | Block traffic on failure |
| Centralized Security | Active Directory / IAM |

---

## Threat Modeling (Critical for DFIR)

| Term | Meaning | Example |
|------|--------|--------|
| Vulnerability | Weakness | Unpatched system |
| Threat | Possible attack | Public exploit released |
| Risk | Impact + likelihood | Active exploitation in wild |

---

## Key Insight

> [!TIP]
> Security concepts are **not theory** — they are:
> - Detection logic
> - Incident classification
> - Investigation mindset

---

# Careers in Cyber

## Role Mapping (Important for YOU)

You are not “learning cyber” — you are positioning for:

**SOC Analyst → Incident Responder → DFIR**

---

## Blue Team Roles (Your Path)

### Security Analyst (Entry Point)
- Alert triage
- Log analysis
- SIEM usage  

### Incident Responder
- Active attack handling  
- Root cause analysis  
- Containment  

### Digital Forensics Examiner
- Evidence collection  
- Timeline reconstruction  
- Disk/memory forensics  

### Malware Analyst
- Reverse engineering  
- Behavior analysis  
- IOC extraction  

---

## Offensive Roles (Context Only)

- Penetration Tester → Finds vulnerabilities  
- Red Teamer → Simulates real attackers  

Useful to understand attacker mindset, not your core path.

---

## Key Insight

> [!TIP]
> - Blue Team roles are **investigation-heavy**
> - Strong overlap with:
>   - Logs
>   - Memory
>   - Network traffic
> - This directly aligns with your **CTF + FlareVM work**

---

# Training Impact on Teams

## Why This Actually Matters

This is not HR theory — this is:
**Why companies hire trained candidates over raw beginners**

---

## Real Impact

- Faster detection (MTTD ↓)
- Faster response (MTTR ↓)
- Fewer successful attacks  

---

## ROI Example (Important for Interviews)

- Training → 4% productivity increase  
- Leads to **massive ROI (400–600%)**

Translation:
> Skilled analysts = cheaper than breaches

---

## Enterprise Perspective

### Large Teams Need:
- Standardized training  
- Skill tracking  
- Custom modules  

### Tools:
- TryHackMe (Content Studio)
- Internal labs  

---

## Key Insight

> [!TIP]
> Training =  
> - Better detection  
> - Better response  
> - Better hiring decisions  

---

# Real-World Mapping (THIS is the important section)

| Concept | Where You Used It |
|--------|------------------|
| CIA | First Shift CTF (data access, logs) |
| Integrity | Log analysis / tampering detection |
| Process Monitoring | FlareVM (Procmon, Procexp) |
| Network Analysis | Wireshark investigations |
| Malware Behavior | PEStudio + FLOSS |

---

# Final Takeaways

- Security = **principles applied to real systems**
- Blue Team = **analysis + investigation + context**
- Training = **career acceleration multiplier**

---

# Personal Reflection

This module strengthened my understanding of:
- Core security principles (CIA, models, risk)
- Real-world Blue Team roles and workflows
- Importance of structured training in cybersecurity

It directly supports my progression toward:
**SOC Analyst → DFIR → Threat Intelligence**

---

# Room Questions and Answers

## Training Impact on Teams

### Task 3

#### Q1: Value asked for in the training cost scenario?

`40000`

> [!NOTE]
> **Explanation:**  
> Worked from the team figures given.

#### Q2: Return on investment?

`400%`

> [!NOTE]
> **Explanation:**  
> Gain compared with the cost of training.

---

# Additional Room Questions

> [!NOTE]
> I completed this room a long time ago and no longer have my answers to these questions, so these particular answers are taken from the sources referenced here, with credit to their authors. All other answers in this writeup are my own.

## Careers in Cyber

References: the answer options shown in the room

### Task 1

#### Q1: Which statement about demand is true?

`Millions of roles are unfilled, and people from all backgrounds can fill them`

> [!NOTE]
> **Explanation:**  
> The field has a large skills gap.

### Task 2

#### Q1: Which statement about getting started is true?

`Certifications alone can get you to a well-paying role, faster than most people expect`

> [!NOTE]
> **Explanation:**  
> A degree is not the only route.

### Task 3

#### Q1: Which statement about the impact of the work is true?

`Cyber professionals protect hospitals, power grids, factories, and much more`

> [!NOTE]
> **Explanation:**  
> The work protects physical services too.

### Task 4

#### Q1: Which statement about choosing a role is true?

`There are many roles in cyber security, and the right one depends on how your mind works`

> [!NOTE]
> **Explanation:**  
> Different roles suit different strengths.

### Task 5

#### Q1: Which statement about growth is true?

`Cyber security is one of the fastest growing fields, and every new technology expands it further`

> [!NOTE]
> **Explanation:**  
> New technology brings new things to defend.
