<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-pre-security-new-07-attacks-and-defenses.svg" alt="Attacks and Defenses banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Module: Attacks and Defenses

**Path:** Pre Security (New)  
**Module Type:** Theory + Hands-on  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/theciatriad"><img src="https://cdn-images.tryhackme.com/room-icons/1773400312904-Room_Image-15.png" width="56" alt="The CIA Triad" title="The CIA Triad"></a>
  <a href="https://tryhackme.com/room/cryptographyconcepts"><img src="https://cdn-images.tryhackme.com/room-icons/1773400321470-Room_Image-17.png" width="56" alt="Cryptography Concepts" title="Cryptography Concepts"></a>
  <a href="https://tryhackme.com/room/becomeahacker"><img src="https://cdn-images.tryhackme.com/room-icons/5f04259cf9bf5b57aed2c476-1779874288391" width="56" alt="Become a Hacker" title="Become a Hacker"></a>
  <a href="https://tryhackme.com/room/becomeadefender"><img src="https://cdn-images.tryhackme.com/room-icons/5f04259cf9bf5b57aed2c476-1779874303188" width="56" alt="Become a Defender" title="Become a Defender"></a>
</p>
<!-- /viz:icons -->

---

## Summary

Major upgrade over the Legacy path. Moves from theory to applied security thinking: the CIA triad, cryptography models, and a first hands-on look at offensive enumeration and defensive layering.

---

## Rooms in This Module

| Order | Room Name | Primary Focus | Status |
|-------|-----------|---------------|--------|
| 1 | The CIA Triad | Security Pillars | ✔ |
| 2 | Cryptography Concepts | Encryption Models | ✔ |
| 3 | Become a Hacker | Offensive Basics | ✔ |
| 4 | Become a Defender | Defensive Basics | ✔ |

---

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Attacks and Defenses))
    The CIA Triad
      Security Pillars
    Cryptography Concepts
      Encryption Models
    Become a Hacker
      Offensive Basics
    Become a Defender
      Defensive Basics
```

---
<!-- /viz:diagram -->

# Room Notes & Key Learnings

### Rooms Covered:
- The CIA Triad
- Cryptography Concepts
- Become a Hacker
- Become a Defender

---

## Section Overview

This section marked the transition from theory to applied security thinking.

---

## What I Learned from Each Room

### The CIA Triad

**Focus:**
- Confidentiality
- Integrity
- Availability

**Key Learning:**
Every security incident impacts one of these pillars.

**Security Relevance:**
Forms the foundation of incident classification.

---

### Cryptography Concepts

**Focus:**
- Symmetric encryption
- Asymmetric encryption
- HTTPS handshake
- Key distribution problem

**Key Learning:**
- Public vs private keys
- Hybrid encryption model
- Certificates and trust chains

**Security Relevance:**
- TLS inspection
- Certificate validation
- MITM awareness

---

### Become a Hacker

**Focus:**
- Enumeration
- Directory discovery
- Dictionary attacks

**Tools Used:**
```bash
gobuster dir --url http://target -w wordlist.txt
hydra -l admin -P passlist.txt target http-post-form
```

**Key Learning:**
- Automation speed advantage
- Weak password risks
- Endpoint exposure

---

### Become a Defender

**Focus:**
- Infrastructure mapping
- Prevention vs detection
- Layered security

**Key Learning:**
- Identify assets
- Apply security controls
- Monitor and respond

**SOC Alignment:**
Mirrors real-world blue team workflows.

---

# Room Questions and Answers

## Become a Hacker (earlier version)

### Task 1

#### Q1: Simulating a hacker to find weaknesses is called?

`Offensive Security`

> [!NOTE]
> **Explanation:**  
> Offensive security tests a system the way an attacker would, with permission.

### Task 2

#### Q1: Hidden page discovered?

`login`

> [!NOTE]
> **Explanation:**  
> Found by enumerating paths on the practice site.

### Task 3

#### Q1: Secret message discovered?

`born_to_be_a_hacker`

> [!NOTE]
> **Explanation:**  
> Shown once the hidden page is reached.

---

## Become a Defender

### Task 2

#### Q2: Reviewing logs to learn what happened is called?

`Analysis`

> [!NOTE]
> **Explanation:**  
> Analysis.

#### Q3: Flag for mapping the city infrastructure?

`THM{mapping_infrastructure!}`

> [!NOTE]
> **Explanation:**  
> Awarded on completing the map.

### Task 3

#### Q1: Principle of guarding the most critical systems first?

`Risk Prioritization`

> [!NOTE]
> **Explanation:**  
> Prioritise by risk.

#### Q2: Flag for defending the city?

`THM{defensive_techniques!}`

> [!NOTE]
> **Explanation:**  
> Awarded on completing the defence.

---

## Become a Hacker

### Task 2

#### Q1: Hidden page found?

`/login`

> [!NOTE]
> **Explanation:**  
> Found by directory enumeration.

#### Q2: Status code for the hidden page?

`200`

> [!NOTE]
> **Explanation:**  
> 200 means it exists.

### Task 3

#### Q1: Admin password discovered?

`qwerty`

> [!NOTE]
> **Explanation:**  
> A very common password, found by a dictionary attack.

#### Q2: Secret message after logging in?

`THM{born_to_hack!}`

> [!NOTE]
> **Explanation:**  
> Shown on the admin page.

#### Q3: Failed attempts before success?

`17`

> [!NOTE]
> **Explanation:**  
> Counted from the Hydra output.

---

## Cryptography Concepts

### Task 2

#### Q1: Flag from the Secret Message Rescue game?

`THM{CAESAR_CIPHER_MASTER_2026}`

> [!NOTE]
> **Explanation:**  
> Awarded after all levels.

#### Q2: CYBER with a Caesar key of 5?

`HDGJW`

> [!NOTE]
> **Explanation:**  
> Each letter moves five places.

#### Q3: Decode the secret message?

`SIMPLE CAESAR CIPHER`

> [!NOTE]
> **Explanation:**  
> Try shifts until the text reads.

### Task 3

#### Q2: Public key encrypts and only the private key decrypts? (Yay/Nay)

`Yay`

> [!NOTE]
> **Explanation:**  
> That is how asymmetric encryption works.

---

## The CIA Triad

### Task 3

#### Q1: Flag from the exercise?

`THM{CIA_IS_ABOUT_BALANCE}`

> [!NOTE]
> **Explanation:**  
> Awarded on solving it.

#### Q2: Type of mindset the CIA triad is?

`Security mindset`

> [!NOTE]
> **Explanation:**  
> It is a way of thinking about every system.
