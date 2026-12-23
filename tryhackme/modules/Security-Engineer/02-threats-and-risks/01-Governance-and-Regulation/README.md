<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-02-threats-and-risks-01-governance-and-regulation.svg" alt="Governance &amp; Regulation banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Governance & Regulation

**Path:** Security Engineer  
**Module Type:** Concept (GRC and Compliance)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/cybergovernanceregulation"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735573241625" width="110" alt="Governance &amp; Regulation room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/cybergovernanceregulation"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room explains how organisations direct security and prove they meet their obligations: **governance**, **regulation** and **compliance**.

It covers:

- Key laws: GDPR, HIPAA, PCI DSS, GLBA
- Policies, standards, guidelines, procedures and baselines
- The GRC framework
- NIST SP 800-53 and 800-63B, ISO/IEC 27001 and SOC 2

> Governance sets direction, regulation is imposed, compliance is the **evidence**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Why is it important? | Terms and laws | ✔ |
| 3 | Information Security Frameworks | Document types and lifecycle | ✔ |
| 4 | Governance Risk and Compliance | GRC programme | ✔ |
| 5 | Privacy and Data Protection | GDPR and PCI DSS | ✔ |
| 6 | NIST Special Publications | 800-53 and 800-63B | ✔ |
| 7 | Information Security Management and Compliance | ISO 27001 and SOC 2 | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Governance, regulation and compliance
- Five kinds of governance document
- The three parts of GRC
- Mandatory law against voluntary standard

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Governance: direction")
    n1("Regulation: external rules")
    n2("Compliance: proof of following")
    n0 --> n1
    n1 --> n2
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Governance & Regulation))
    Introduction
      Objectives
    Why is it important?
      Terms and laws
    Information Security Frameworks
      Document types and lifecycle
    Governance Risk and Compliance
      GRC programme
    Privacy and Data Protection
      GDPR and PCI DSS
    NIST Special Publications
      800-53 and 800-63B
    Information Security Management and
      ISO 27001 and SOC 2
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Why is it important?

**Room Objective:**  
Learn the core terms and the main laws.

---

### Key Learning

- Governance sets direction, regulation is enforced by law
- Regulations carry penalties for failure
- Sectors such as healthcare and finance have their own rules

---

- **Governance:** directing an organisation so it meets its objectives and obligations
- **Regulation:** a rule enforced by a governing body
- **Compliance:** actually adhering to the laws, regulations and standards that apply

Security governance belongs to senior management and covers strategy, policies, risk management, performance measures and compliance.

| Law / standard | Domain | Protects |
|----------------|--------|----------|
| GDPR | Data privacy (EU) | Personal data of people in the EU |
| HIPAA | Healthcare (US) | Health information |
| PCI DSS | Payment cards | Cardholder data |
| GLBA | Finance (US) | Customers' non-public personal information |

PCI DSS is an industry standard rather than a law, though it is enforced on anyone handling cards.

---

### Three words that are easy to blur

| Term | Meaning |
|-----|--------|
| Governance | Directing the organisation so it meets objectives and obligations |
| Regulation | A rule or law enforced by a governing body |
| Compliance | The state of meeting the rules that apply |

Information security governance belongs to **top management** and covers strategy aligned with business goals, policies and procedures, risk management, performance measurement with KPIs and compliance. Regulations such as GDPR and PCI DSS (the room also names PIPEDA) are usually mandatory.

The benefits listed are a stronger posture, stakeholder confidence, avoiding penalties and reputational harm, alignment with business goals, better informed decisions and competitive advantage.

---

### Q1: A rule or law enforced by a governing body to ensure compliance and protect against harm is called?

`Regulation`

> [!NOTE]
> **Explanation:**  
> The enforcing body is what separates it from guidance.

---

### Q2: Health Insurance Portability and Accountability Act (HIPAA) targets which domain for data protection?

`Healthcare`

> [!NOTE]
> **Explanation:**  
> It covers the sensitivity of health-related information.

---

### Insight

> [!TIP]
> Compliance is a floor, not the ceiling

---

### Common Struggles

> [!WARNING]
> - Treating compliant as the same as secure

---

## Task 3: Information Security Frameworks

**Room Objective:**  
Tell the governance documents apart.

---

### Key Learning

- Policies, standards, guidelines and procedures form a framework
- Policies say what, procedures say how
- Frameworks are reviewed and updated as risks change

---

| Document | Purpose | Mandatory? |
|----------|---------|------------|
| Policy | Goals and principles | Yes |
| Standard | Specific requirements | Yes |
| Baseline | Minimum security level | Yes |
| Procedure | Step-by-step instructions | Yes |
| Guideline | Recommended practice | No |

Writing one follows a cycle: define scope and purpose, research and review, draft, get review and approval, implement and communicate, then review and update. A password policy, for example, sets length, complexity, usage, storage and reset rules, and is then monitored.

---

| Document | What it is | Mandatory? |
|---------|-----------|------------|
| Policy | Formal statement of goals and principles | Yes |
| Standard | Specific requirements | Yes |
| Guideline | Recommendations and good practice | No |
| Procedure | Exact steps for a task | Yes |
| Baseline | Minimum security a system must meet | Yes |

The "Mandatory?" column reflects the usual convention; the room states it for guidelines.

**Writing one:** identify scope and purpose, research and review existing documents, draft it, have stakeholders review and approve it, communicate and train, then review and update it. The room's password policy example sets requirements, usage rules, storage and transmission rules, change and reset rules, communication and compliance monitoring.

---

### Q1: The step that involves monitoring compliance and adjusting the document based on feedback and changes in the threat landscape or regulatory environment is called?

`Review and update`

> [!NOTE]
> **Explanation:**  
> It is the last step, which keeps the document relevant.

---

### Q2: A set of specific steps for undertaking a particular task or process is called?

`Procedure`

> [!NOTE]
> **Explanation:**  
> Policies say what, procedures say exactly how.

---

### Insight

> [!TIP]
> Documents need review or they stop describing reality

---

### Common Struggles

> [!WARNING]
> - Mixing up a policy with a procedure

---

## Task 4: Governance Risk and Compliance (GRC)

**Room Objective:**  
See how the three areas work together.

---

### Key Learning

- GRC ties governance, risk and compliance together
- Governance sets rules, risk management prioritises, compliance verifies
- A shared programme avoids three disconnected efforts

---

| Component | Covers | Financial sector example |
|-----------|--------|--------------------------|
| Governance | Direction, policies, monitoring | Anti-money-laundering and bank secrecy policies |
| Risk management | Identify, assess, prioritise, treat | Fraud, phished credentials, fake cards |
| Compliance | Meet legal and policy obligations | PCI DSS, GLBA, TLS, patching, awareness |

Building a programme: define scope and objectives, assess risk, write policies, set up governance processes (such as a security steering committee), implement controls (firewall, IDS/IPS, SIEM, training), measure performance and keep improving, including after incidents.

---

GRC runs three things together so they do not contradict or duplicate each other: **governance** (direction and measurement), **risk management** (identify, assess, prioritise, treat, monitor) and **compliance** (meet obligations, audit and report).

Developing a programme, following the room's customer data example:

| Step | Example |
|-----|---------|
| Define scope and objectives | Customer data system, cut cyber risk by 50% in 12 months |
| Assess risk | Weak access control, outdated software |
| Write policies and procedures | Password policy, access logging and monitoring |
| Set governance processes | Security steering committee with defined roles |
| Implement controls | Technical and non technical measures against the risks found |

---

### Q1: What is the component in the GRC framework involved in identifying, assessing, and prioritising risks to the organisation?

`Risk Management`

> [!NOTE]
> **Explanation:**  
> This is the part of GRC that works on threats and controls.

---

### Q2: Is it important to monitor and measure the performance of a developed policy? (yea/nay)

`yea`

> [!NOTE]
> **Explanation:**  
> Without measurement there is no way to know the policy works.

---

### Insight

> [!TIP]
> The three overlap, so running them apart duplicates work

---

### Common Struggles

> [!WARNING]
> - Seeing GRC as paperwork only

---

## Task 5: Privacy and Data Protection

**Room Objective:**  
Know the headline GDPR and PCI DSS points.

---

### Key Learning

- Laws and standards such as GDPR and PCI DSS protect specific data
- Personal and cardholder data have specific protection duties
- Collect only what is needed and keep it only as long as needed

---

**GDPR** (in force May 2018) applies to organisations that handle the data of EU residents. Personal data is anything that identifies a person directly or indirectly. Consent or a legitimate reason is needed, collection is minimised and the data must be protected.

| Room's tier | Example violations | Maximum fine (whichever is higher) |
|-------------|--------------------|------------------------------------|
| Tier 1 (severe) | Unlawful collection, sharing without consent | 4% of revenue or 20 million euros |
| Tier 2 (less severe) | Breach notification and policy failures | 2% of revenue or 10 million euros |

**PCI DSS** was set up by the major card brands and requires strict access control over cardholder data, monitoring and measures such as encryption and web application firewalls.

---

**GDPR** (EU, in force May 2018) protects personal data, meaning anything that can identify a person directly or indirectly. It applies to organisations handling EU residents' data, requires a lawful reason, data minimisation, protection and informing the person.

| Tier | Violations | Maximum fine (whichever is higher) |
|-----|-----------|-----------------------------------|
| 1, more severe | Collecting or sharing without consent | 4% of revenue or 20 million euros |
| 2, less severe | Breach notification and policy failures | 2% of revenue or 10 million euros |

**PCI DSS** protects card transactions. It was established by major card brands and expects tight access control to cardholder data, monitoring, encryption and measures such as web application firewalls.

---

### Q1: What is the maximum fine for Tier 1 users as per GDPR (in terms of percentage)?

`4`

> [!NOTE]
> **Explanation:**  
> The more serious tier is capped at 4% of revenue or 20 million euros.

---

### Q2: In terms of PCI DSS, what does CHD stand for?

`cardholder data`

> [!NOTE]
> **Explanation:**  
> It is the data the standard exists to protect.

---

### Insight

> [!TIP]
> Know what data you hold before knowing which rules apply

---

### Common Struggles

> [!WARNING]
> - Assuming rules only apply where the company is based

---

## Task 6: NIST Special Publications

**Room Objective:**  
Understand what 800-53 and 800-63B provide.

---

### Key Learning

- NIST publications give control catalogues and risk guidance
- SP 800-53 is a catalogue of security and privacy controls
- Controls are selected and tailored to the system's risk

---

**NIST SP 800-53** is a catalogue of security and privacy controls, grouped into twenty families in Revision 5 and aimed at protecting confidentiality, integrity and availability. Program Management is the family that sets up the organisation-wide programme. The room's compliance steps are to discover assets and data flows, map control families to them, set up governance with clear duties and then monitor and audit.

**NIST SP 800-63B** covers digital identity: authentication assurance levels, use of passwords, biometrics and tokens, and safe storage of credentials.

---

**NIST SP 800-53** is a catalogue of security and privacy controls; revision 5 groups them into **twenty families**. It covers threats from deliberate attacks and mistakes to natural disasters and infrastructure failure. The *Program Management* family sets up the organisation wide programme.

Good practice for adopting it: catalogue data and systems, map control families to those assets and threats, set up governance and responsibilities, then monitor and audit.

**NIST SP 800-63B** is narrower: digital identity, authentication assurance levels, authenticator types and credential storage.

---

### Q1: Per NIST 800-53, in which control category does the media protection lie?

`Physical`

> [!NOTE]
> **Explanation:**  
> Media protection concerns the physical handling of storage media.

---

### Q2: Per NIST 800-53, in which control category does the incident response lie?

`Administrative`

> [!NOTE]
> **Explanation:**  
> Incident response is driven by plans, roles and process.

---

### Q3: Which phase (name) of NIST 800-53 compliance best practices results in correlating identified assets and permissions?

`Map`

> [!NOTE]
> **Explanation:**  
> Mapping matches control families to the assets and hazards found.

---

### Insight

> [!TIP]
> Controls can be physical, administrative or technical

---

### Common Struggles

> [!WARNING]
> - Applying every control without selecting by risk

---

## Task 7: Information Security Management and Compliance

**Room Objective:**  
Compare ISO/IEC 27001 and SOC 2.

---

### Key Learning

- An ISMS manages security as a continuing process
- ISO 27001 sets requirements for an ISMS
- Risks are assessed, treated and reviewed in a cycle

---

**ISO/IEC 27001** sets requirements for an **Information Security Management System (ISMS)**: scope, security policy, risk assessment, risk treatment, Statement of Applicability, internal audit and management review.

**SOC 2**, from the AICPA, is an auditing framework in which independent auditors assess a service provider's controls. Customers ask for the report as assurance. The stages are scoping, choosing an auditor, planning, preparing and closing gaps, the audit itself and the report.

---

**ISO/IEC 27001** sets requirements for an Information Security Management System (ISMS):

| Component | Purpose |
|----------|---------|
| Scope | Which assets and processes are covered |
| Security policy | The overall approach |
| Risk assessment | Find and evaluate risks |
| Risk treatment | Choose controls to bring risk to an acceptable level |
| Statement of Applicability | Which controls apply and which do not |
| Internal audit | Periodic check that it works |
| Management review | Leadership reviews performance |

**SOC 2**, from the American Institute of Certified Public Accountants, is an auditing framework carried out by independent auditors. Service providers handling client data use its reports to show customers their controls work.

---

### Q1: Which ISO/IEC 27001 component involves selecting and implementing controls to reduce the identified risks to an acceptable level?

`Risk treatment`

> [!NOTE]
> **Explanation:**  
> Assessment finds the risks; treatment acts on them.

---

### Q2: In SOC 2 generic controls, which control shows that the system remains available?

`Availability`

> [!NOTE]
> **Explanation:**  
> It is the criterion about the system staying usable.

---

### Q3: Click the View Site button. What is the flag after completing the exercise?

`THM{SECURE_1001}`

> [!NOTE]
> **Explanation:**  
> Shown after finishing the static site exercise.

---

### Insight

> [!TIP]
> Passing an audit shows controls existed and worked when checked, not that the organisation cannot be breached

---

### Common Struggles

> [!WARNING]
> - Mixing up standards, guidelines and baselines
> - Treating compliance and security as the same thing
> - Remembering which framework certifies and which attests

---

# Tools / Technologies Introduced

- GDPR, HIPAA, PCI DSS, GLBA
- NIST SP 800-53 and 800-63B
- ISO/IEC 27001, SOC 2

---

# Governance Cheat Sheet

| Need | Look at |
|------|---------|
| EU personal data | GDPR |
| Card payments | PCI DSS |
| US health data | HIPAA |
| Control catalogue | NIST SP 800-53 |
| Certifiable ISMS | ISO/IEC 27001 |
| Assurance report for customers | SOC 2 |

---

# Reflection

The room made the paperwork make sense: each document answers a different question, and GRC connects them to real risk.

> **Direct → Assess → Comply → Review**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Breach notification duties start a clock, so the time of discovery must be recorded accurately
> - Logging requirements from standards often decide what evidence exists later
> - Escalation paths should follow the written incident response procedure
