<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-02-soc-detection-and-intel-security-awareness.svg" alt="Security Awareness banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Security Awareness

**Path:** Stand-alone room (Security awareness)  
**Module Type:** Theory  
**Difficulty:** Info  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/securityawarenessintro"><img src="https://cdn-images.tryhackme.com/room-icons/d3d7881518d71dc929b4e84c2b47ed55.png" width="110" alt="Security Awareness room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/securityawarenessintro"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Info-3b82f6?style=for-the-badge" alt="Difficulty: Info">
</p>
<!-- /viz:icons -->

---

# Summary

Why people are part of the defence: the cost of breaches, protecting sensitive data, checking whether your own accounts have leaked, and the kinds of threat actor and their motives.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Who needs awareness | ✔ |
| 2 | Why it is essential | Cost and benefit | ✔ |
| 3 | Data and account security | Sensitive data | ✔ |
| 4 | Breach check | Have I Been Pwned | ✔ |
| 5 | Threat actors | Motivation | ✔ |
| 6 | Conclusion | Next room | ✔ |

---

# Key Concepts Covered (Module-Level)

- Human error as a leading cause
- Training benefits
- Types of sensitive data
- Consequences of breaches
- Threat actor categories

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Training")
    n1("People spot lures")
    n2("Report early")
    n3("Less damage")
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
  root((Security Awareness))
    Introduction
      Who needs awareness
    Why it is essential
      Cost and benefit
    Data and account security
      Sensitive data
    Breach check
      Have I Been Pwned
    Threat actors
      Motivation
    Conclusion
      Next room
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction to Security Awareness

### Key Learning

Security is everyone's responsibility because every role has access that is worth stealing. The room cites an IBM figure that human error contributed to 95% of successful attacks.

### Q1: Read why awareness matters

No answer needed.

---

## Task 2: Why Security Awareness is essential

### Key Learning

Remote work and personal devices widen exposure. The room cites an average breach cost of $3.86 million, plus damage to trust. Training helps prevent breaches, reduce risk, strengthen defences and keep customer confidence; Proofpoint figures show large reductions in malware, phishing and fraud after training.

---

### What Training Changes

Awareness reduces the chance that a routine action opens the door: an unexpected attachment opened, a password reused, a caller believed. It cannot remove risk, so it works alongside technical controls, and its other benefit is that people report things sooner.

---

### Q1: Read the above

No answer needed.

---

## Task 3: Data and account security

**Room Objective:**  
Know what attackers want.

### Key Learning

Obtaining data, or holding it to ransom, is a main criminal goal. HR holds employee records; finance holds payment details. Know what data you hold, why it matters and how to protect it.

---

### Departments Hold Different Data

HR holds identity details, finance holds payment information, and others hold customer or business data. Knowing what your own role can reach tells you what an attacker would want from your account.

---

### Q1: How many people were affected by the eBay breach?

145 million

### Q2: What data leaked in the PlayStation breach?

Names, addresses, e-mail addresses, birth dates

### Insight

> [!TIP]
> Passwords can be changed; birth dates cannot.

---

## Task 4: Check if you've been part of a breach

### Key Learning

Breach consequences: legal penalties including GDPR, reputation damage, trading disruption, financial loss and data loss. Leaked details fuel targeted phishing. Have I Been Pwned shows whether an address appears in known breaches.

### Q1: Check your own details and change breached passwords

No answer needed.

### Insight

> [!TIP]
> Unique passwords from a manager stop one breach becoming many.

---

## Task 5: Cyber threat actors

**Room Objective:**  
Match actors to motives.

### Key Learning

| Actor | Motivation |
|-------|------------|
| Nation state | Geopolitics |
| Cybercriminal | Money |
| Hacktivist | Ideology |
| Terrorist group | Ideological violence |
| Thrill seeker | Satisfaction |
| Insider | Discontent |

---

### Why Motive Matters

Motive predicts behaviour. A criminal wants payment and may move quickly to ransom or fraud; a state actor may stay quiet for a long time; a hacktivist wants the act seen; an insider already has access and knows where things are.

---

### Q1: Who would most likely exploit a business?

Cybercriminals

### Q2: Who would exploit a personal computer for fun?

Thrill-seekers

### Q3: Who would exploit a website to deliver a message?

Hacktivists

### Common Struggles

> [!WARNING]
> - Assuming small targets are of no interest

---

## Task 6: Conclusion

### Q1: Continue to the common attacks room

No answer needed.

---

# Tools / Technologies Introduced

- Have I Been Pwned

---

# Cheat Sheet

| Habit | Why |
|-------|-----|
| Unique passwords | Limits credential reuse |
| Check breach exposure | Know what is already public |
| Report oddities | Early detection |

---

# Reflection

User reports are a detection source, so awareness is also a SOC concern.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Make reporting easy and respond to reporters
> - Monitor for leaked company addresses
