# TryHackMe Room: Identity and Access Management

**Path:** Security Engineer  
**Module Type:** Concept (IAAA and Access Control)  
**Difficulty:** Beginner  
**Status:** Completed  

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

### Q1: What is the name of the room recommended to finish before this one?

`Security Principles`

**Explanation:**  
Listed under the prerequisites.

---

### Insight

> Identity is the control point once networks are open

---

### Common Struggles

- Treating IAM as only passwords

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

### Q1: You are granted access to read and send an email. What is the name of this process?

`Authorisation`

**Explanation:**  
Granting specific permissions is authorisation.

---

### Q2: Which process would require you to enter your username?

`Identification`

**Explanation:**  
A username states who you claim to be.

---

### Q3: Although you have write access, you should only make changes if necessary for the task. Which process is required to enforce this policy?

`Accountability`

**Explanation:**  
Permission cannot stop an unnecessary change, so logging is what lets it be traced to someone.

---

### Insight

> Each step depends on the one before

---

### Common Struggles

- Mixing authentication with authorisation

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

### Q1: Which of the following cannot be used for identification? (1 Email address, 2 Mobile number with international code, 3 Year of birth, 4 Passport number)

`3`

**Explanation:**  
Many people share a birth year, so it is not unique.

---

### Q2: Which of the following cannot be used for identification? (1 Landline phone number, 2 Street number, 3 Health insurance card number, 4 Student ID number)

`2`

**Explanation:**  
The same street number exists on many streets.

---

### Insight

> A claim proves nothing until it is checked

---

### Common Struggles

- Using shared identifiers that destroy accountability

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

### Q1: When you want to check your email, you enter your username and password. What kind of authentication is your email provider using?

`1`

**Explanation:**  
The password is something you know.

---

### Q2: You log in to your banking app with a username and password and then enter the code received via SMS. What kind of authentication is the banking app using?

`4`

**Explanation:**  
Password (know) plus the phone receiving the code (have).

---

### Q3: You call your home phone and enter a secret number to listen to recorded messages. What kind of authentication is being used?

`1`

**Explanation:**  
Only a memorised number is needed.

---

### Q4: You swipe your card and enter a four-digit PIN to use the elevator. Under which group does this authentication fall?

`4`

**Explanation:**  
Card (have) and PIN (know).

---

### Insight

> Two passwords are still one factor

---

### Common Struggles

- Counting two of the same type as MFA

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

### Q1: The new policy states that the secretary should be able to send an email on the manager's behalf. What is this policy dictating?

`1`

**Explanation:**  
It states what should be allowed.

---

### Q2: You shared a document with your colleague with view permissions. What would ensure that your file won't be modified?

`2`

**Explanation:**  
The mechanism that blocks writes is access control.

---

### Q3: The hotel management decided that the cleaning staff needed access to all the hotel rooms. What phase is this decision part of?

`1`

**Explanation:**  
It is a decision about permissions, not yet their enforcement.

---

### Insight

> Give the least that does the job

---

### Common Struggles

- Letting permissions accumulate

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

### Q1: What does IdM stand for?

`Identity Management`

**Explanation:**  
The narrower of the two terms.

---

### Q2: What does IAM stand for?

`Identity and Access Management`

**Explanation:**  
Adds access decisions and governance to identity management.

---

### Insight

> Removing access matters as much as granting it

---

### Common Struggles

- Leaving accounts of people who have left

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

### Q1: The attacker could authenticate using the user's response when the authentication protocol required a password encrypted with a shared key. What is the name of the attack?

`Replay Attack`

**Explanation:**  
Valid data is captured and replayed without ever learning the password.

---

### Insight

> Fresh values such as nonces and timestamps defeat replay

---

### Common Struggles

- Assuming encrypted credentials cannot be replayed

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

### Q1: You share a document via a network share and give edit permission only to the accounting department. What example of access control is this?

`2`

**Explanation:**  
Access follows the department role.

---

### Q2: You published a social media post visible to only three of your two hundred friends. What kind of access control did you use?

`1`

**Explanation:**  
The owner picked who can see it.

---

### Insight

> Roles scale better than individual grants

---

### Common Struggles

- Confusing role based with rule based access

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

### Q1: What does SSO stand for?

`Single Sign-On`

**Explanation:**  
One sign-in covers many services.

---

### Q2: Does SSO simplify MFA use as it needs to be set up once? (Yea/Nay)

`Yea`

**Explanation:**  
MFA is enforced at the single login point.

---

### Q3: Is it true that SSO can be cumbersome as it requires the user to remember different passwords for the various services? (Yea/Nay)

`Nay`

**Explanation:**  
Removing that burden is the point of SSO.

---

### Q4: Does SSO allow users to access various services after signing in once? (Yea/Nay)

`Yea`

**Explanation:**  
That is the definition.

---

### Q5: Does the user need to create and remember a single password when using SSO? (Yea/Nay)

`Yea`

**Explanation:**  
Only the SSO credential.

---

### Insight

> SSO improves control and also concentrates risk

---

### Common Struggles

- Not protecting the SSO account with MFA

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

### Q1: Click on View Site and follow the exercise to get a flag.

`{THM_ACCESS_CONTROL}`

**Explanation:**  
Awarded for matching the scenarios correctly.

---

### Insight

> SSO makes one login convenient and also makes that one account very valuable

---

### Common Struggles

- Mixing up authorisation and access control
- Counting two passwords as MFA
- Confusing DAC with RBAC when a group is given access by an owner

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

- An SSO account compromise needs its sessions and downstream access reviewed, not only a password reset
- Shared accounts destroy accountability during an investigation
- Keep authentication logs off the host that produced them
