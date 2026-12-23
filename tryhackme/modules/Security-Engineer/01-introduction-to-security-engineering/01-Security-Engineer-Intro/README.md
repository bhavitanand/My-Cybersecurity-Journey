<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-01-introduction-to-security-engineering-01-security-engineer-intro.svg" alt="Security Engineer Intro banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Security Engineer Intro

**Path:** Security Engineer  
**Module Type:** Concept (Role Overview)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/securityengineerintro"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735574726440" width="110" alt="Security Engineer Intro room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/securityengineerintro"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces the **security engineer** role: why organisations hire for it, what it owns day to day and how it keeps a security posture from decaying.

It covers:

- Why the role exists and what is expected of an applicant
- Asset inventory, policies and secure by design
- Awareness, risk, change and vulnerability management
- Tooling, tabletop exercises and crisis planning

> A security engineer **owns the risk**, not just the tools

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Learning objectives | ✔ |
| 2 | What is a Security Engineer? | Need, role and qualifications | ✔ |
| 3 | Core Responsibilities | Assets, policies, design, assurance | ✔ |
| 4 | Continuous Improvement | Awareness, risk, change, compliance | ✔ |
| 5 | Additional Roles | Tooling, exercises, crisis planning | ✔ |
| 6 | Walking in Their Shoes | Decision exercise | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Asset inventory as the starting point of security
- Policies, and exceptions to them
- Secure by design
- Risk acceptance and mitigation
- Business objectives against security

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Asset inventory")
    n1("Policies")
    n2("Secure by design")
    n3("Risk decision")
    n4("Business goals")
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
  root((Security Engineer Intro))
    Introduction
      Learning objectives
    What is a Security Engineer?
      Need, role and qualifications
    Core Responsibilities
      Assets, policies, design, assurance
    Continuous Improvement
      Awareness, risk, change, compliance
    Additional Roles
      Tooling, exercises, crisis planning
    Walking in Their Shoes
      Decision exercise
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: What is a Security Engineer?

**Room Objective:**  
Understand why the role exists and what it owns.

---

### Key Learning

- A security engineer **designs, builds and maintains** an organisation's defences
- The job is about keeping risk at an acceptable level

---

Organisations cannot give up technology to avoid attacks, so their digital assets need protecting the same way physical ones do. The aim is still the same: let the business reach its goals without disruption.

A security engineer is typically expected to:

- Own the organisation's overall security and keep cyber risk as low as possible
- Design strategies and systems that reduce that risk
- Test the security posture regularly, find weak points and plan mitigations
- Build secure networks and systems
- Coordinate with other teams on security procedures

The role is broad and defined differently in each company. The usual entry requirements are 0-2 years in IT administration, helpdesk, networking or security operations, a basic grasp of networks, operating systems and programming, and familiarity with Governance, Risk and Compliance (GRC).

---

### Why the role exists

Organisations cannot protect their digital side by giving up technology, so they protect it the way they protect physical assets: with people whose job it is. The goal is never security for its own sake, it is letting the business reach its objective without being stopped.

The security engineer is the person who **owns the overall security posture**. In practice that means keeping risk low, designing and building secure networks and systems, testing them periodically, planning fixes for the weak points and agreeing security procedures with other teams.

The job is loosely defined and differs between companies. What stays the same is the method: take a large problem, break it into smaller ones and solve them.

| Typically asked for |
|--------------------|
| 0 to 2 years in IT administration, helpdesk, networking or security operations |
| Basic networking, operating systems and programming |
| Basic security concepts, including Governance, Risk and Compliance (GRC) |

---

### Q1: Who ensures that an organization's cyber security risk is minimized at all times?

`Security engineer`

> [!NOTE]
> **Explanation:**  
> Keeping risk to a minimum is listed as a core duty of the role.

---

### Insight

> [!TIP]
> The role reduces risk, it cannot remove it

---

### Common Struggles

> [!WARNING]
> - Confusing engineering work with day to day alert triage

---

## Task 3: Core Responsibilities of a Security Engineer

**Room Objective:**  
Learn the four areas the role is usually responsible for.

---

### Key Learning

- Asset inventory, policies, exceptions and secure design
- Fixing at design time is cheapest

---

| Area | What it involves |
|------|------------------|
| Asset management | Keeping an up-to-date inventory: name, type, IP address, location, network placement, applications, exposure and owner |
| Security policies | Writing policies from security principles, enforcing them and judging exception requests |
| Secure by design | Secure network architecture, hardened Windows, Linux and Active Directory, and a secure development lifecycle |
| Assessment and assurance | Scheduling assessments, audits, red and purple teaming, then prioritising the findings |

You cannot protect what you do not know you have, which is why the inventory comes first. Assessments matter because defenders have to get everything right while an attacker only needs one gap. The engineer may not run those tests personally, but often arranges them, for example by writing a Request for Quotation (RFQ) for an external firm.

---

### What a useful inventory records

An engineer cannot own the security of assets nobody has listed. Each entry should carry the name, type, IP address, physical location, place in the network, applications running on it, whether it is internal or public facing, and its **owner**.

### Policies and exceptions

Policies are written from established security principles and applied across the organisation, in both letter and spirit. Business needs sometimes require an exception. The engineer weighs it against the same principles, allows or refuses it and suggests mitigations for the risk it leaves.

### Assessment and assurance

A secure design is the start. An attacker needs only one gap, so assessments, audits, red team and purple team exercises are scheduled regularly. The engineer may not run them personally but helps arrange them, writes requests for quotation for outside providers and prioritises the findings.

---

### Q1: Where are details about an organization's digital assets, such as name, IP address, and owner, stored?

`Asset inventory`

> [!NOTE]
> **Explanation:**  
> The inventory is the record of what exists and who is responsible for it.

---

### Q2: Sometimes security policies can't be followed because of business needs. What avenue does a security engineer have to fulfil business needs in these cases?

`Exceptions`

> [!NOTE]
> **Explanation:**  
> An exception is a deliberate, reviewed departure from policy, ideally paired with steps that reduce the added risk.

---

### Q3: What philosophy, if followed, provides the most Return on Investment (ROI)?

`Secure by design`

> [!NOTE]
> **Explanation:**  
> Building security in from the start is cheaper than retrofitting it after problems appear.

---

### Insight

> [!TIP]
> An exception is a recorded decision, not a quiet workaround

---

### Common Struggles

> [!WARNING]
> - Securing systems that are not in any inventory

---

## Task 4: Continuous Improvement

**Room Objective:**  
See how posture is maintained after the first design is done.

---

### Key Learning

- Awareness, change management and ongoing assessment
- Staff awareness lowers the chance a person becomes the way in
- Controlled changes are reviewed, tested and can be rolled back

---

- **Awareness:** regular sessions, mainly against social engineering, plus targeted ones for developers or network teams
- **Risk management:** identify risks, estimate likelihood and impact, and advise management whether to mitigate or accept
- **Change management:** assess changes to systems before they go in, so they do not introduce weaknesses
- **Vulnerability management:** track new vulnerabilities and patch by severity
- **Compliance and audits:** meet standards such as PCI DSS, HIPAA, SOC 2, ISO 27001 and NIST 800-53 with internal and external auditors

The room's risk example is a business-critical application stuck on a vulnerable Linux version, where upgrading would take more than a year with the vendor. The practical answer is to harden the host and put a reverse proxy in front so it is not exposed directly. The risk is reduced, not removed, and operations continue.

---

### Managing risk, with the room's example

A supply chain system depends on database software that only runs on a vulnerable Linux version. Moving it would take over a year, needs the vendor and could break operations. The engineer does not force the upgrade. Instead they **mitigate**: harden the operating system and put a reverse proxy in front so the vulnerable system is not exposed to the internet. Risk is reduced, not removed, and the decision to accept what remains belongs to the business.

### Change management

New things change the posture. For a new e-commerce module, a risk assessment, vulnerability assessment and penetration test come **before** it is joined to the website, and it has to follow existing policy.

### Compliance

Depending on industry, clients and location an organisation may fall under PCI DSS, HIPAA, SOC 2, ISO 27001 or NIST 800-53. The engineer works with internal and external auditors to find and close gaps and keep certifications.

---

### Q1: What is considered the weakest link in an organization's security?

`humans`

> [!NOTE]
> **Explanation:**  
> People can be tricked or make mistakes, which is why awareness work is ongoing.

---

### Q2: An organization's security evolves with the organization. What helps a security engineer keep the organization secure through these changes?

`Change management`

> [!NOTE]
> **Explanation:**  
> Reviewing changes before release, such as a new e-commerce module, keeps new weaknesses out.

---

### Insight

> [!TIP]
> Security decays unless changes are controlled

---

### Common Struggles

> [!WARNING]
> - Treating hardening as a one time task

---

## Task 5: Additional Roles and Responsibilities

**Room Objective:**  
Know the extra work the role may pick up.

---

### Key Learning

- Tabletop exercises and continuity planning extend the role
- A tabletop exercise walks through an incident without touching systems
- Continuity planning keeps critical services running during disruption

---

- **Security tooling:** configuring and tuning SIEM, firewalls, WAF and EDR, and advising on purchases
- **Tabletop exercises:** talking through a scenario, such as a phishing-led endpoint compromise, with each member explaining their part according to the playbook
- **Disaster recovery and crisis management:** helping plan for incidents so the business can keep running

---

| Extra duty | What it involves |
|-----------|------------------|
| Managing security tooling | Configuring and tuning SIEM, firewalls, WAF and EDR, and advising on purchases |
| Tabletop exercises | Walking a scenario, such as a phished endpoint, with each person explaining their step in the playbook |
| Disaster recovery and crisis management | Planning so the business continues through a serious incident |

A tabletop exercise changes nothing on any system. Its value is finding the step nobody owns before a real incident does.

---

### Q1: What is a theoretical exercise carried out to gauge the operational readiness of an organization from a security point of view?

`Tabletop exercise`

> [!NOTE]
> **Explanation:**  
> It is a discussion-based rehearsal, so gaps in roles and playbooks show up without touching live systems.

---

### Q2: What is the priority of the management in case of a disaster or crisis?

`Business Continuity`

> [!NOTE]
> **Explanation:**  
> Management's first concern is keeping the business operating.

---

### Insight

> [!TIP]
> A plan that was never rehearsed is a guess

---

### Common Struggles

> [!WARNING]
> - Mixing up business continuity with incident response

---

## Task 6: Walking in Their Shoes

**Room Objective:**  
Make decisions that balance security against the business.

---

### Key Learning

- Apply the responsibilities to decisions in a scenario
- Several answers can look reasonable, so risk decides between them
- A good choice protects the business without stopping it working

---

The safest system is one that is switched off, but it achieves nothing. Every decision weighs security against operations, cost, ease of implementation and ease of use. The task is a static site where those choices are made.

---

The room's point is that the most secure computer is one that is switched off and disconnected, and it achieves nothing for the business. Every decision in the exercise weighs security against operations, cost, effort and ease of use.

---

### Q1: What is the flag shown on the completion of the static site?

`THM{S3CUR1TY_3NG1N33R5_R0CK}`

> [!NOTE]
> **Explanation:**  
> Shown after completing the decision exercise.

---

### Insight

> [!TIP]
> Security that stops the business working is not a successful design

---

### Common Struggles

> [!WARNING]
> - Treating the role as only managing tools
> - Expecting every risk to be removed rather than mitigated or accepted
> - Writing policy exceptions with no compensating controls

---

# Tools / Technologies Introduced

- SIEM, firewall, WAF, EDR
- Asset inventory

---

# Security Engineer Cheat Sheet

| Need | Practice |
|------|----------|
| Know what to protect | Asset inventory |
| Business cannot follow a policy | Exception with mitigation |
| Cheapest time to add security | Design |
| Rehearse a response | Tabletop exercise |
| Survive a disaster | Business continuity planning |

---

# Reflection

This room framed the rest of the path: the job is deciding which risks matter and reducing them without stopping the work.

> **Know the asset → Judge the risk → Reduce it → Keep checking**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - An accurate asset inventory is what turns an unknown IP in an alert into an owner and a priority
> - Approved exceptions should be visible to analysts, or they look like violations
> - Tabletop exercises expose missing playbooks before a real incident does
