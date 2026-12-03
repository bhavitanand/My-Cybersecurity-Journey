# TryHackMe Room: Security Awareness

**Path:** Stand-alone room (Security awareness)  
**Module Type:** Theory  
**Difficulty:** Info  
**Status:** Completed  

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

Passwords can be changed; birth dates cannot.

---

## Task 4: Check if you've been part of a breach

### Key Learning

Breach consequences: legal penalties including GDPR, reputation damage, trading disruption, financial loss and data loss. Leaked details fuel targeted phishing. Have I Been Pwned shows whether an address appears in known breaches.

### Q1: Check your own details and change breached passwords

No answer needed.

### Insight

Unique passwords from a manager stop one breach becoming many.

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

- Assuming small targets are of no interest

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

- Make reporting easy and respond to reporters
- Monitor for leaked company addresses
