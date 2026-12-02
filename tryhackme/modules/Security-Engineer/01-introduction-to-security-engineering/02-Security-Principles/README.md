# TryHackMe Room: Security Principles

**Path:** Security Engineer  
**Module Type:** Concept (Foundations)  
**Difficulty:** Beginner  
**Status:** Completed  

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

### Q1: Click on "View Site" and answer the five questions. What is the flag that you obtained at the end?

`THM{CIA_TRIAD}`

**Explanation:**  
Awarded for the timed CIA exercise.

---

### Insight

> Ask which of the three matters most before choosing controls

---

### Common Struggles

- Mixing up integrity and confidentiality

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

### Q1: The attacker managed to gain access to customer records and dumped them online. What is this attack?

`Disclosure`

**Explanation:**  
Secret data became public, which attacks confidentiality.

---

### Q2: A group of attackers were able to locate both the main and the backup power supply systems and switch them off. As a result, the whole network was shut down. What is this attack?

`Destruction/Denial`

**Explanation:**  
Nothing was read or changed; the service was made unavailable.

---

### Insight

> Naming the harm tells me which property failed

---

### Common Struggles

- Forgetting that over protecting one property can hurt another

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

### Q1: Click on "View Site" and answer the four questions. What is the flag that you obtained at the end?

`THM{SECURITY_MODELS}`

**Explanation:**  
Awarded for the timed security models exercise.

---

### Insight

> Bell-LaPadula protects secrecy, Biba protects integrity

---

### Common Struggles

- Swapping the read and write rules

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

### Q1: Which principle are you applying when you turn off an insecure server that is not critical to the business?

`2`

**Explanation:**  
Attack surface minimisation: an unneeded system is one less thing to attack.

---

### Q2: Your company hired a new sales representative. Which principle are they applying when they tell you to give them access only to the company products and prices?

`1`

**Explanation:**  
Least privilege limits access to what the job needs.

---

### Q3: While reading the code of an ATM, you noticed a huge chunk of code to handle unexpected situations such as network disconnection and power failure. Which principle are they applying?

`5`

**Explanation:**  
The code prepares for errors so the machine fails safely.

---

### Insight

> Least privilege and layering appear in almost every good design

---

### Common Struggles

- Memorising numbers without understanding the principle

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

- Classify an incident by which CIA property was hit, since it changes the response and who must be told
- Trust but Verify only works if the logs exist and someone reads them
- Ransomware affects availability and possession, and confidentiality too if data was taken
