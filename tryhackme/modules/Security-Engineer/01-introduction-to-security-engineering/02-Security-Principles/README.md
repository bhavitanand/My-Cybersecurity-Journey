<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-01-introduction-to-security-engineering-02-security-principles.svg" alt="Security Principles banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Security Principles

**Path:** Security Engineer  
**Module Type:** Concept (Foundations)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/securityprinciples"><img src="https://cdn-images.tryhackme.com/room-icons/securityprinciples-1785241452480.png" width="110" alt="Security Principles room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/securityprinciples"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers the principles that security decisions are built on: the **CIA triad**, formal security models, ISO/IEC 19249 and how much to trust anything.

It covers:

- CIA, authenticity, non-repudiation and the Parkerian Hexad
- DAD as the attacker's side
- Bell-LaPadula, Biba and Clark-Wilson
- Defence in depth, ISO/IEC 19249 and Zero Trust
- Vulnerability, threat and risk

> No system is 100% secure; the goal is to make the adversary's job **harder**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Adversaries and key terms | ✔ |
| 2 | CIA | Confidentiality, integrity, availability | ✔ |
| 3 | DAD | Disclosure, alteration, destruction | ✔ |
| 4 | Security Models | Bell-LaPadula, Biba, Clark-Wilson | ✔ |
| 5 | Defence-in-Depth | Layered controls | ✔ |
| 6 | ISO/IEC 19249 | Architectural and design principles | ✔ |
| 7 | Zero Trust vs Trust but Verify | Trust principles | ✔ |
| 8 | Threat vs Risk | Definitions | ✔ |
| 9 | Conclusion | Shared responsibility | ✔ |

---

# Key Concepts Covered

- CIA and its opposite, DAD
- Read and write rules in security models
- Least privilege and fail-safe design
- Never trust, always verify

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Confidentiality")
    n1("Disclosure is the opposite")
    n2("Integrity")
    n3("Alteration is the opposite")
    n4("Availability")
    n5("Denial is the opposite")
    n0 --> n1
    n2 --> n3
    n4 --> n5
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c5
    class n2 c0
    class n3 c5
    class n4 c0
    class n5 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Security Principles))
    Introduction
      Adversaries and key terms
    CIA
      Confidentiality, integrity, availability
    DAD
      Disclosure, alteration, destruction
    Security Models
      Bell-LaPadula, Biba, Clark-Wilson
    Defence-in-Depth
      Layered controls
    ISO/IEC 19249
      Architectural and design principles
    Zero Trust vs Trust but Verify
      Trust principles
    Threat vs Risk
      Definitions
    Conclusion
      Shared responsibility
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: CIA

**Room Objective:**  
Describe what "secure" means in measurable terms.

---

### Key Learning

- **Confidentiality, Integrity, Availability**
- Systems weigh the three differently

---

| Property | Meaning | Online order example |
|----------|---------|----------------------|
| Confidentiality | Only intended parties can read the data | Card number reaches only the payment processor |
| Integrity | Data is not altered, and alteration is detectable | Shipping address cannot be changed by an intruder |
| Availability | The system works when needed | The shop is reachable |

The weighting depends on the data: a university announcement is public, but its integrity matters a lot. Medical records need all three.

Beyond CIA:

- **Authenticity:** the data really comes from the claimed source
- **Non-repudiation:** the source cannot later deny it

The **Parkerian Hexad** (Donn Parker, 1998) has six elements: availability, utility, integrity, authenticity, confidentiality and possession. **Utility** means the data is still usable (an encrypted laptop with a lost key is not), and **possession** means nobody else has taken or controls it (a stolen backup drive, or ransomware).

---

### Know the adversary first

Stopping a toddler reaching a laptop and protecting valuable designs on it need very different controls. No system is perfectly secure, so the aim is to make the adversary's job harder.

| Term | Meaning |
|-----|--------|
| Asset | Anything of value to protect |
| Vulnerability | A weakness |
| Threat | A potential danger that could use it |
| Risk | How likely that is, and how much damage it would do |
| Security control | Anything that reduces risk |

### Patient records as an example

Confidentiality is a legal duty for healthcare providers. A wrong integrity can lead to the wrong treatment. If the system is unavailable, the doctor cannot see the history. The three do not always matter equally: a public university announcement is not confidential, but its integrity matters a great deal.

### Beyond CIA

**Authenticity** means the data really comes from the claimed source. **Nonrepudiation** means that source cannot later deny it. A fake order for one T-shirt is tolerable, a fake order for 1000 cars is not.

The **Parkerian Hexad** (Donn Parker, 1998) has six elements: availability, utility, integrity, authenticity, confidentiality and possession. *Utility* covers information that exists but cannot be used, such as an encrypted disk with a lost key. *Possession* covers unauthorised taking or control, such as a stolen backup drive or ransomware.

---

### Q1: Click on "View Site" and answer the five questions. What is the flag that you obtained at the end?

`THM{CIA_TRIAD}`

> [!NOTE]
> **Explanation:**  
> Awarded for the timed CIA exercise.

---

### Insight

> [!TIP]
> Ask which of the three matters most before choosing controls

---

### Common Struggles

> [!WARNING]
> - Mixing up integrity and confidentiality

---

## Task 3: DAD

**Room Objective:**  
Look at the same three properties from the attacker's side.

---

### Key Learning

- **Disclosure, Alteration, Destruction/Denial** oppose CIA
- Each DAD term is the failure of one CIA property
- Security means balancing the three, not maximising one

---

| Attack | Opposes | Medical example |
|--------|---------|-----------------|
| Disclosure | Confidentiality | Records stolen and published |
| Alteration | Integrity | Records changed, leading to wrong treatment |
| Destruction / Denial | Availability | Database taken offline in a paperless clinic |

Pushing confidentiality and integrity to extremes can hurt availability, and the reverse is also true, so good design balances them.

---

| CIA property | Attack on it | Patient record example |
|-------------|-------------|------------------------|
| Confidentiality | Disclosure | Records stolen and published |
| Integrity | Alteration | Records changed, leading to wrong treatment |
| Availability | Destruction or denial | Paperless facility cannot reach its database |

Pushing confidentiality and integrity to the extreme restricts availability, and the reverse is also true. Good design balances all three.

---

### Q1: The attacker managed to gain access to customer records and dumped them online. What is this attack?

`Disclosure`

> [!NOTE]
> **Explanation:**  
> Secret data became public, which attacks confidentiality.

---

### Q2: A group of attackers were able to locate both the main and the backup power supply systems and switch them off. As a result, the whole network was shut down. What is this attack?

`Destruction/Denial`

> [!NOTE]
> **Explanation:**  
> Nothing was read or changed; the service was made unavailable.

---

### Insight

> [!TIP]
> Naming the harm tells me which property failed

---

### Common Struggles

> [!WARNING]
> - Forgetting that over protecting one property can hurt another

---

## Task 4: Fundamental Concepts of Security Models

**Room Objective:**  
Compare three models for enforcing confidentiality or integrity.

---

### Key Learning

- Models give formal rules for who may read and write what
- Bell-LaPadula: no read up, no write down
- Biba: no read down, no write up

---

| Model | Protects | Rules | Short form |
|-------|----------|-------|------------|
| Bell-LaPadula | Confidentiality | No read up, no write down | Write up, read down |
| Biba | Integrity | No read down, no write up | Read up, write down |
| Clark-Wilson | Integrity | Protected data changes only through approved procedures | Controlled transactions |

- **Bell-LaPadula** also has a discretionary property that uses an access matrix. It was not designed for file sharing.
- **Biba** is the mirror image of Bell-LaPadula. It does not address insider threats.
- **Clark-Wilson** uses Constrained Data Items (data to protect), Unconstrained Data Items (everything else, such as user input), Transformation Procedures (the allowed operations) and Integrity Verification Procedures (checks that the protected data is still valid). A bank teller changing balances only through the banking software is the example.

---

| Model | Protects | Rules | Short form |
|------|---------|------|-----------|
| Bell-LaPadula | Confidentiality | No read up, no write down | Write up, read down |
| Biba | Integrity | No read down, no write up | Read up, write down |
| Clark-Wilson | Integrity | Protected data changes only through approved procedures | Well formed transactions |

Bell-LaPadula also has a discretionary property that uses an access matrix. It was not designed for file sharing. Biba does not handle insider threats.

Clark-Wilson uses four ideas: **CDI** (data whose integrity must be kept), **UDI** (everything else, such as user input), **TP** (the procedures allowed to change CDIs) and **IVP** (checks that CDIs are still valid). A bank teller changing balances only through the bank's transaction software is the everyday example.

Other models the room names include Brewer and Nash, Goguen-Meseguer, Sutherland, Graham-Denning and Harrison-Ruzzo-Ullman.

---

### Q1: Click on "View Site" and answer the four questions. What is the flag that you obtained at the end?

`THM{SECURITY_MODELS}`

> [!NOTE]
> **Explanation:**  
> Awarded for the timed security models exercise.

---

### Insight

> [!TIP]
> Bell-LaPadula protects secrecy, Biba protects integrity

---

### Common Struggles

> [!WARNING]
> - Swapping the read and write rules

---

## Task 5: Defence-in-Depth

**Room Objective:**  
See why one control is never enough.

---

### Key Learning

- Security built in **several layers**, also called multi level security
- No layer stops everyone, together they block most and slow the rest

---

The room's picture is a locked drawer holding important things. On its own the drawer lock is a single point of failure. Add a locked room, a locked front door, a gate and cameras, and a thief has to beat each one.

| Layer | Example control |
|------|-----------------|
| Perimeter | Firewall |
| Network | Segmentation |
| Host | Hardening and EDR |
| Application | Input validation |
| Data | Encryption and access control |

The table is my own mapping of the idea to a network.

---

### Insight

> [!TIP]
> The question is not whether a layer can be beaten, but what is behind it

---

### Common Struggles

> [!WARNING]
> - Counting two similar controls as two independent layers

---

## Task 6: ISO/IEC 19249

**Room Objective:**  
Learn the architectural and design principles the standard lists.

---

### Key Learning

- ISO/IEC 19249 lists architecture and design principles
- Architectural ideas include layering, encapsulation and redundancy
- Design principles include least privilege and minimising attack surface

---

**Defence in depth** (the previous task) means several layers of control, such as a locked drawer inside a locked room inside a locked building, so one failure is not enough.

ISO/IEC 19249:2017 lists five **architectural** principles: domain separation (for example CPU ring 0 and ring 3), layering (like the OSI model), encapsulation (access through methods or an API), redundancy (dual power supplies, RAID 5) and virtualisation (shared hardware with sandboxing).

It also lists five **design** principles, which the questions number:

1. **Least privilege:** only the access needed for the task
2. **Attack surface minimisation:** remove or disable what is not needed
3. **Centralised parameter validation:** validate input in one shared place
4. **Centralised general security services:** for example one authentication server, without creating a single point of failure
5. **Preparing for error and exception handling:** fail safe, and do not leak information in errors

---

### Architectural principles

| Principle | Meaning | Example |
|----------|---------|---------|
| Domain separation | Group related components with shared security attributes | Processor ring 0 and ring 3 |
| Layering | Structure in levels so policy can be applied at each | The OSI model |
| Encapsulation | Hide internals behind defined methods | An API in front of a database |
| Redundancy | Spare capacity for availability and integrity | Two power supplies, RAID 5 |
| Virtualisation | Share hardware between systems with sandboxed boundaries | Detonating malware in a VM |

### Design principles

| Principle | Meaning |
|----------|---------|
| Least privilege | Only the access needed for the task |
| Attack surface minimisation | Disable what is not needed |
| Centralised parameter validation | One shared place checks input, so one fix protects every form |
| Centralised general security services | For example domain controllers handling every login, without becoming a single point of failure |
| Preparing for error and exception handling | Expect failure and fail safely |

---

### Q1: Which principle are you applying when you turn off an insecure server that is not critical to the business?

`2`

> [!NOTE]
> **Explanation:**  
> Attack surface minimisation: an unneeded system is one less thing to attack.

---

### Q2: Your company hired a new sales representative. Which principle are they applying when they tell you to give them access only to the company products and prices?

`1`

> [!NOTE]
> **Explanation:**  
> Least privilege limits access to what the job needs.

---

### Q3: While reading the code of an ATM, you noticed a huge chunk of code to handle unexpected situations such as network disconnection and power failure. Which principle are they applying?

`5`

> [!NOTE]
> **Explanation:**  
> The code prepares for errors so the machine fails safely.

---

### Insight

> [!TIP]
> Least privilege and layering appear in almost every good design

---

### Common Struggles

> [!WARNING]
> - Memorising numbers without understanding the principle

---

## Task 7: Zero Trust versus Trust but Verify

**Room Objective:**  
Compare two ways of treating trust.

---

### Key Learning

- **Trust but verify:** allow, then check through logs
- **Zero trust:** never trust, always verify
- Microsegmentation is one way to implement zero trust

---

Business cannot run with no trust at all, so the question is how it is controlled.

*Trust but verify* means logging what trusted users and systems do and reviewing it. There is too much to read by hand, so proxies and intrusion detection or prevention systems do much of the checking.

*Zero trust* treats trust itself as a weakness, which helps against insiders. Location or company ownership earns a device nothing: it authenticates and is authorised before reaching any resource, so a breach is contained. **Microsegmentation** can shrink a segment to a single host.

The room's example is a contractor laptop downloading a lot of data overnight:

| Response | Principle |
|---------|----------|
| Review the proxy logs next morning | Trust but verify |
| Require authentication before any file server | Zero trust |
| Segment so it reaches only the one host it needs | Zero trust |

Zero trust has limits where it would get in the way of the business.

---

### Insight

> [!TIP]
> Being inside the network should earn nothing by itself

---

### Common Struggles

> [!WARNING]
> - Treating zero trust as a product that can be bought

---

## Task 8: Threat versus Risk

**Room Objective:**  
Separate vulnerability, threat and risk.

---

### Key Learning

- **Vulnerability:** the weakness
- **Threat:** the danger connected to it
- **Risk:** likelihood of exploitation and the impact on the business

---

A showroom has standard glass windows. The weakness of glass is the vulnerability, someone breaking it is the threat, and the risk is how likely that is and what it would cost.

For information systems: a hospital's database is vulnerable and working proof of concept code has been released, so the threat is now real and the next step is to assess the risk.

| Element | Web server example from the room |
|--------|----------------------------------|
| Vulnerability | Unpatched software |
| Threat | Attackers scanning for that flaw |
| Why risk is high | Exploitation is likely and the server holds the customer database |

### Shared Responsibility

| Model | Provider secures | I still secure |
|------|------------------|----------------|
| IaaS | Facilities, hardware, virtualisation | Operating system, applications, data |
| PaaS | Also the OS and runtime | Code, settings, data |
| SaaS | The whole application | Accounts, access settings, data |

---

### Insight

> [!TIP]
> A vulnerability with no likely threat and little impact is a low priority

---

### Common Struggles

> [!WARNING]
> - Calling a vulnerability a risk without saying how likely or how costly

---

# Tools / Technologies Introduced

- Access matrix
- Proxy, IDS and IPS (for verification)

---

# Security Principles Cheat Sheet

| Term | Remember |
|------|----------|
| CIA / DAD | Confidentiality, integrity, availability / disclosure, alteration, destruction |
| Bell-LaPadula | Confidentiality: write up, read down |
| Biba | Integrity: read up, write down |
| Zero Trust | Never trust, always verify |
| Risk | Likelihood and impact of a threat using a vulnerability |

---

# Reflection

The easiest way to keep Bell-LaPadula and Biba apart was to ask what each protects: secrets should not flow down, and untrusted data should not flow up.

> **Protect → Limit → Layer → Verify**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Classify an incident by which CIA property was hit, since it changes the response and who must be told
> - Trust but Verify only works if the logs exist and someone reads them
> - Ransomware affects availability and possession, and confidentiality too if data was taken
