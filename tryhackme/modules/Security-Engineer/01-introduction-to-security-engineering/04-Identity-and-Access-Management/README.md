<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-01-introduction-to-security-engineering-04-identity-and-access-management.svg" alt="Identity and Access Management banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Identity and Access Management

**Path:** Security Engineer  
**Module Type:** Concept (IAAA and Access Control)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/iaaaidm"><img src="https://cdn-images.tryhackme.com/room-icons/81b9e0e4d6507342d44ef87af5e3d480.png" width="110" alt="Identity and Access Management room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/iaaaidm"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers how systems decide **who you are, what you may do and what you did**.

It covers:

- Identification, authentication, authorisation and accountability
- Authentication factors and MFA
- Logging and SIEM
- IdM and IAM, replay attacks, access control models and SSO

> A username is a **claim**; authentication is the proof

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | IAAA Model | Four pillars | ✔ |
| 3 | Identification | Claiming an identity | ✔ |
| 4 | Authentication | Factors and MFA | ✔ |
| 5 | Authorisation and Access Control | Deciding and enforcing | ✔ |
| 6 | Accountability and Logging | Audit trails and SIEM | ✔ |
| 7 | Identity Management | IdM and IAM | ✔ |
| 8 | Attacks Against Authentication | Replay | ✔ |
| 9 | Access Control Models | DAC, RBAC, MAC | ✔ |
| 10 | Single Sign-On | One set of credentials | ✔ |
| 11 | Scenarios | Exercise | ✔ |
| 12 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- IAAA
- Factors: know, have, are, plus location and behaviour
- Authorisation is the decision, access control enforces it
- Log forwarding and SIEM

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Identification")
    n1("Authentication")
    n2("Authorisation")
    n3("Accountability")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Identity and Access Management))
    Introduction
      Objectives
    IAAA Model
      Four pillars
    Identification
      Claiming an identity
    Authentication
      Factors and MFA
    Authorisation and Access Control
      Deciding and enforcing
    Accountability and Logging
      Audit trails and SIEM
    Identity Management
      IdM and IAM
    Attacks Against Authentication
      Replay
    Access Control Models
      DAC, RBAC, MAC
    Single Sign-On
      One set of credentials
    Scenarios
      Exercise
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Know the questions the room answers.

---

### Key Learning

- IAM controls who can do what
- Covers identifying, authenticating, authorising and recording users
- Good IAM supports both security and audit

---

How are users told apart, how do they prove it, what may they access, and how are they held to account afterwards? Security Principles is the suggested room to finish first.

---

The room answers five questions: how users are told apart, how they prove who they are, how impostors are kept out, how access is decided and enforced, and how actions are traced afterwards.

---

### Q1: What is the name of the room recommended to finish before this one?

`Security Principles`

> [!NOTE]
> **Explanation:**  
> Listed under the prerequisites.

---

### Insight

> [!TIP]
> Identity is the control point once networks are open

---

### Common Struggles

> [!WARNING]
> - Treating IAM as only passwords

---

## Task 2: IAAA Model

**Room Objective:**  
Separate the four stages.

---

### Key Learning

- Identification, Authentication, Authorisation, Accountability
- Identification is a claim, authentication is the proof
- Accountability needs logs tied to unique identities

---

| Stage | Question it answers |
|-------|---------------------|
| Identification | Who do you claim to be? (email, username, ID number) |
| Authentication | Can you prove it? |
| Authorisation | What are you allowed to do? |
| Accountability | What did you actually do? (logged centrally) |

---

| Stage | Question it answers | Typical mechanism |
|------|--------------------|-------------------|
| Identification | Who do you claim to be? | Username, email, ID number |
| Authentication | Can you prove it? | Password, code, key, biometric |
| Authorisation | What may you do? | Roles and permissions |
| Accountability | What did you do? | Logging and audit |

All four support confidentiality, integrity and availability, and each depends on the ones before it.

---

### Q1: You are granted access to read and send an email. What is the name of this process?

`Authorisation`

> [!NOTE]
> **Explanation:**  
> Granting specific permissions is authorisation.

---

### Q2: Which process would require you to enter your username?

`Identification`

> [!NOTE]
> **Explanation:**  
> A username states who you claim to be.

---

### Q3: Although you have write access, you should only make changes if necessary for the task. Which process is required to enforce this policy?

`Accountability`

> [!NOTE]
> **Explanation:**  
> Permission cannot stop an unnecessary change, so logging is what lets it be traced to someone.

---

### Insight

> [!TIP]
> Each step depends on the one before

---

### Common Struggles

> [!WARNING]
> - Mixing authentication with authorisation

---

## Task 3: Identification

**Room Objective:**  
Recognise what can serve as an identifier.

---

### Key Learning

- Identification is claiming who you are
- Usernames, email addresses and ID numbers are common identifiers
- Identifiers should be unique to one person or service

---

An identifier must be unique in its environment: a username, email address, passport, student or national ID number, or a mobile number. Websites often use email because it is already unique. Identification alone proves nothing, which is why a gym can ask for your card after you give your name.

---

Any value unique in that environment can identify someone: a username, national or student ID, passport or phone number, or an email address, which many sites use because it is already unique. At a party, giving a name is identification that nobody checks. At a gym desk, being asked for ID turns it into authentication.

---

### Q1: Which of the following cannot be used for identification? (1 Email address, 2 Mobile number with international code, 3 Year of birth, 4 Passport number)

`3`

> [!NOTE]
> **Explanation:**  
> Many people share a birth year, so it is not unique.

---

### Q2: Which of the following cannot be used for identification? (1 Landline phone number, 2 Street number, 3 Health insurance card number, 4 Student ID number)

`2`

> [!NOTE]
> **Explanation:**  
> The same street number exists on many streets.

---

### Insight

> [!TIP]
> A claim proves nothing until it is checked

---

### Common Struggles

> [!WARNING]
> - Using shared identifiers that destroy accountability

---

## Task 4: Authentication

**Room Objective:**  
Match factors to examples.

---

### Key Learning

- Factors: something you know, have or are
- MFA combines different types

---

| Factor | Examples |
|--------|----------|
| Something you know | Password, passphrase, PIN, unlock pattern |
| Something you have | Phone receiving a code, hardware security key such as a YubiKey |
| Something you are | Fingerprint, face, retina, voice |
| Somewhere you are / something you do | Location, behaviour |

Biometrics are convenient but cannot be changed if leaked, and readers can sometimes be fooled, so they are best paired with another factor. **MFA** needs two or more *different* factors, and **2FA** is the two-factor case, like an ATM card plus PIN.

Answer options: 1 Something you know, 2 Something you have, 3 Something you are, 4 2FA.

---

### The factors

| Factor | Examples |
|-------|----------|
| Something you know | Password, passphrase, PIN, drawn pattern |
| Something you have | Phone receiving a code, hardware security key (YubiKey, Titan, Nitrokey) |
| Something you are | Fingerprint, face, retina, voice |
| Somewhere you are | Physical or logical location |
| Something you do | Behaviour |

A drawn phone pattern is still something you know. Biometrics are convenient and carry trade-offs, since a fingerprint cannot be changed like a password.

---

### Q1: When you want to check your email, you enter your username and password. What kind of authentication is your email provider using?

`1`

> [!NOTE]
> **Explanation:**  
> The password is something you know.

---

### Q2: You log in to your banking app with a username and password and then enter the code received via SMS. What kind of authentication is the banking app using?

`4`

> [!NOTE]
> **Explanation:**  
> Password (know) plus the phone receiving the code (have).

---

### Q3: You call your home phone and enter a secret number to listen to recorded messages. What kind of authentication is being used?

`1`

> [!NOTE]
> **Explanation:**  
> Only a memorised number is needed.

---

### Q4: You swipe your card and enter a four-digit PIN to use the elevator. Under which group does this authentication fall?

`4`

> [!NOTE]
> **Explanation:**  
> Card (have) and PIN (know).

---

### Insight

> [!TIP]
> Two passwords are still one factor

---

### Common Struggles

> [!WARNING]
> - Counting two of the same type as MFA

---

## Task 5: Authorisation and Access Control

**Room Objective:**  
Tell the policy apart from its enforcement.

---

### Key Learning

- Authorisation decides what an authenticated identity may do
- Access control enforces what authorisation decides
- Deny by default and grant what the role needs

---

**Authorisation** decides what someone should be able to access. **Access control** is the mechanism that enforces that decision, such as a hotel key card or file permissions. A sales employee should reach sales files but not HR or accounting data.

Answer options: 1 Authorisation, 2 Access control.

---

**Authorisation** is the decision about what should be allowed. **Access control** is the mechanism that enforces it. A hotel reservation authorises Linda to use one room; the key card enforces it. A salesperson is authorised for sales files; file permissions enforce it. A mail server must let a user read their own mailbox and refuse them a colleague's.

---

### Q1: The new policy states that the secretary should be able to send an email on the manager's behalf. What is this policy dictating?

`1`

> [!NOTE]
> **Explanation:**  
> It states what should be allowed.

---

### Q2: You shared a document with your colleague with view permissions. What would ensure that your file won't be modified?

`2`

> [!NOTE]
> **Explanation:**  
> The mechanism that blocks writes is access control.

---

### Q3: The hotel management decided that the cleaning staff needed access to all the hotel rooms. What phase is this decision part of?

`1`

> [!NOTE]
> **Explanation:**  
> It is a decision about permissions, not yet their enforcement.

---

### Insight

> [!TIP]
> Give the least that does the job

---

### Common Struggles

> [!WARNING]
> - Letting permissions accumulate

---

## Task 6: Accountability and Logging

**Room Objective:**  
Make actions traceable to a person.

---

### Key Learning

- Accountability needs **auditing**, and auditing needs **logging**
- Logs record user actions, system events and errors
- Used for compliance, incident response and forensics

---

A bank teller can view and change customer accounts, so the bank needs a record of every transaction that can be audited. Without it there is no way to tell proper use from abuse, and the system cannot be trusted.

| A useful log entry records | Why |
|---------------------------|-----|
| Who | Ties the action to one identity |
| What | The operation performed |
| When | Order of events |
| Where | Which system or source |

Logs are best stored centrally, where the person being logged cannot quietly edit them. The table is my own summary.

---

### Insight

> [!TIP]
> Shared accounts remove accountability even when logging is perfect

---

### Common Struggles

> [!WARNING]
> - Collecting logs that nobody can search or protect

---

## Task 7: Identity Management

**Room Objective:**  
Understand IdM and IAM.

---

### Key Learning

- Identity management covers the account lifecycle
- Accounts are created, changed and removed over their lifetime
- Regular access reviews catch permissions that should have gone

---

**Accountability and logging** (the previous task) depend on recording user actions, system events and errors. Logs should be tamper-resistant, so they are forwarded to a separate server and fed into a **SIEM**, which aggregates sources, raises alerts and supports compliance and forensics.

- **IdM** manages digital identities: provisioning accounts, authentication, authorisation, from a central database
- **IAM** is broader, adding identity governance, compliance, auditing and the full lifecycle including offboarding and revocation

The two terms are often used interchangeably.

---

**Identity Management (IdM)** covers the policies and technology that give every user and device a digital identity and keep a central record of identities and rights. A key function is **provisioning**: creating and managing accounts.

**Identity and Access Management (IAM)** is the broader idea, adding access control, identity governance and compliance, with access monitored as well as granted. Some sources use the two terms interchangeably; the room treats them as different while admitting the line is vague.

---

### Q1: What does IdM stand for?

`Identity Management`

> [!NOTE]
> **Explanation:**  
> The narrower of the two terms.

---

### Q2: What does IAM stand for?

`Identity and Access Management`

> [!NOTE]
> **Explanation:**  
> Adds access decisions and governance to identity management.

---

### Insight

> [!TIP]
> Removing access matters as much as granting it

---

### Common Struggles

> [!WARNING]
> - Leaving accounts of people who have left

---

## Task 8: Attacks Against Authentication

**Room Objective:**  
See why home-made protocols fail.

---

### Key Learning

- Replay and similar attacks reuse captured authentication
- Captured messages can be resent if nothing makes them unique
- Encryption alone does not stop replay

---

- Sending a password in cleartext lets anyone capturing traffic learn it.
- Encrypting it with a shared key hides it, but the encrypted value is always the same, so it can be captured and sent again.
- Including the current time in the response limits how long a captured value works, at the cost of synchronised clocks.

The lesson is to use established, tested protocols.

---

### Why home made authentication fails

A riding club asks for a secret phrase at the door. It works until someone overhears it. The network version goes the same way:

| Attempt | What goes wrong |
|--------|-----------------|
| Send username and password in cleartext | Anyone capturing traffic reads them |
| Send the password encrypted with a shared key | The attacker cannot read it but can **replay** it and get in |
| Encrypt the current time with the password | Response is only valid briefly, but clocks must be synchronised |

The lesson is to use established, peer reviewed protocols.

---

### Q1: The attacker could authenticate using the user's response when the authentication protocol required a password encrypted with a shared key. What is the name of the attack?

`Replay Attack`

> [!NOTE]
> **Explanation:**  
> Valid data is captured and replayed without ever learning the password.

---

### Insight

> [!TIP]
> Fresh values such as nonces and timestamps defeat replay

---

### Common Struggles

> [!WARNING]
> - Assuming encrypted credentials cannot be replayed

---

## Task 9: Access Control Models

**Room Objective:**  
Choose between DAC, RBAC and MAC.

---

### Key Learning

- DAC, MAC, RBAC and ABAC decide access differently
- DAC lets owners decide, MAC enforces labels centrally
- RBAC grants by role, ABAC by attributes and context

---

| Model | Who decides | Notes |
|-------|------------|-------|
| DAC (1) | The resource owner | Easy for small sharing, hard to scale |
| RBAC (2) | Role or group membership | Change the role, change the access |
| MAC (3) | The system's policy | Users cannot change permissions; AppArmor and SELinux on Linux |

---

| Model | Who decides | Good for | Limit |
|------|------------|----------|-------|
| DAC | The resource owner | Sharing a photo album with family | Hard to manage at scale and as roles change |
| RBAC | Roles or groups | Organisations: add to or remove from a group | Roles need to be kept accurate |
| MAC | The system's policy | Classified or high security use | Users cannot change permissions or install software |

On Linux, **AppArmor** (shipped with Debian and Ubuntu) and **SELinux** (standard on Red Hat and Fedora) provide mandatory access control.

---

### Q1: You share a document via a network share and give edit permission only to the accounting department. What example of access control is this?

`2`

> [!NOTE]
> **Explanation:**  
> Access follows the department role.

---

### Q2: You published a social media post visible to only three of your two hundred friends. What kind of access control did you use?

`1`

> [!NOTE]
> **Explanation:**  
> The owner picked who can see it.

---

### Insight

> [!TIP]
> Roles scale better than individual grants

---

### Common Struggles

> [!WARNING]
> - Confusing role based with rule based access

---

## Task 10: Single Sign-On

**Room Objective:**  
Weigh up what SSO gives.

---

### Key Learning

- One login for many services
- One strong authentication replaces many passwords
- A compromised SSO account opens every connected service

---

With **SSO** a user authenticates once and then reaches the services they need. Benefits: one strong password instead of many, MFA configured once, simpler password support and less repeated logging in.

---

SSO means one login that opens the services needed for work, in place of separate passwords for the computer, email and file shares.

| Benefit | Why |
|--------|-----|
| One strong password | Easier to remember than ten |
| Easier MFA | Configured once, not per service |
| Simpler support | Resets concern one account |
| Efficiency | No repeated logins |

The same point cuts the other way: that one account is worth much more to an attacker, so it needs MFA and monitoring.

---

### Q1: What does SSO stand for?

`Single Sign-On`

> [!NOTE]
> **Explanation:**  
> One sign-in covers many services.

---

### Q2: Does SSO simplify MFA use as it needs to be set up once? (Yea/Nay)

`Yea`

> [!NOTE]
> **Explanation:**  
> MFA is enforced at the single login point.

---

### Q3: Is it true that SSO can be cumbersome as it requires the user to remember different passwords for the various services? (Yea/Nay)

`Nay`

> [!NOTE]
> **Explanation:**  
> Removing that burden is the point of SSO.

---

### Q4: Does SSO allow users to access various services after signing in once? (Yea/Nay)

`Yea`

> [!NOTE]
> **Explanation:**  
> That is the definition.

---

### Q5: Does the user need to create and remember a single password when using SSO? (Yea/Nay)

`Yea`

> [!NOTE]
> **Explanation:**  
> Only the SSO credential.

---

### Insight

> [!TIP]
> SSO improves control and also concentrates risk

---

### Common Struggles

> [!WARNING]
> - Not protecting the SSO account with MFA

---

## Task 11: Scenarios

**Room Objective:**  
Apply the five steps to real situations.

---

### Key Learning

- Choose the model that fits the situation
- Match owner choice, labels or roles to the situation described
- The requirement, not the technology, picks the model

---

Identification is the claim, authentication the proof, authorisation the decision, access control the enforcement and accountability the record.

---

| Concept | The test I apply to a scenario |
|--------|-------------------------------|
| Identification | Is someone claiming to be a person? |
| Authentication | Is the claim being proved? |
| Authorisation | Is it deciding what is allowed? |
| Access control | Is the decision being enforced? |
| Accountability | Is the action being recorded? |

---

### Q1: Click on View Site and follow the exercise to get a flag.

`{THM_ACCESS_CONTROL}`

> [!NOTE]
> **Explanation:**  
> Awarded for matching the scenarios correctly.

---

### Insight

> [!TIP]
> SSO makes one login convenient and also makes that one account very valuable

---

### Common Struggles

> [!WARNING]
> - Mixing up authorisation and access control
> - Counting two passwords as MFA
> - Confusing DAC with RBAC when a group is given access by an owner

---

# Tools / Technologies Introduced

- SIEM and log forwarding
- AppArmor, SELinux
- Hardware security keys

---

# IAM Cheat Sheet

| Term | One line |
|------|----------|
| Identification | Claim |
| Authentication | Proof |
| Authorisation | Permission decision |
| Accountability | Record of actions |
| DAC / RBAC / MAC | Owner / role / system policy |

---

# Reflection

The useful habit is to ask which of the stages failed, because each has a different fix.

> **Claim → Prove → Permit → Record**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - An SSO account compromise needs its sessions and downstream access reviewed, not only a password reset
> - Shared accounts destroy accountability during an investigation
> - Keep authentication logs off the host that produced them
