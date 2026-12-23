<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-14-owasp-top-10-2025-03-insecure-data-handling.svg" alt="OWASP Top 10 (2025) — Insecure Data Handling banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: OWASP Top 10 (2025) — Insecure Data Handling

**Path:** Web Security Fundamentals
**Module Type:** Concept + Practical (Input Handling & Exploitation)
**Difficulty:** Beginner–Intermediate
**Status:** Completed

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/owasptopten2025three"><img src="https://cdn-images.tryhackme.com/room-icons/owasptopten2025three-1785241451582.png" width="110" alt="OWASP Top 10 2025: Insecure Data Handling room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/owasptopten2025three"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room focuses on vulnerabilities caused by **unsafe handling of user input and data**.

Covered categories:

* A04: Cryptographic Failures
* A05: Injection
* A08: Software or Data Integrity Failures

---

# Rooms in This Module

| Order | Section      | Primary Focus          | Status |
| ----- | ------------ | ---------------------- | ------ |
| 1     | Introduction | Overview               | ✔      |
| 2     | A04          | Cryptographic Failures | ✔      |
| 3     | A05          | Injection              | ✔      |
| 4     | A08          | Integrity Failures     | ✔      |

---

# Key Concepts Covered

* Weak cryptographic implementations
* Injection vulnerabilities (SSTI focus)
* Insecure deserialization
* Unsafe trust in user-controlled data
* Exploitation and detection workflows

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Sensitive data")
    n1("Weak or missing crypto")
    n2("Injection into interpreter")
    n3("Integrity not verified")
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
  root((OWASP Top 10 2025 — Insecure Data))
    Introduction
      Overview
    A04
      Cryptographic Failures
    A05
      Injection
    A08
      Integrity Failures
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**
Understand how improper data handling leads to exploitable vulnerabilities.

---

### Key Learning

* Data is the core attack surface in web applications
* Improper validation or trust leads to compromise

---

### Insight

> [!TIP]
> Never trust user input — always validate and sanitize

---

## Task 2: A04 — Cryptographic Failures

**Room Objective:**
Identify weaknesses in encryption and data protection.

---

### Vulnerability Concept

* Weak or improper use of cryptography

---

### Common Issues

* Weak hashing (MD5, SHA1)
* Hardcoded or reused keys
* No encryption for sensitive data

---

### Q1: Decrypt the notes. What is the flag?

`THM{WEAK_CRYPTO_FLAG}`

---

### Explanation

* Application used a **shared weak key** for encryption
* Allowed predictable decryption of stored notes

---

### Key Learning

* Encryption is ineffective if keys are weak or reused
* Implementation matters more than presence of encryption

---

### SOC / DFIR Relevance

* Look for:

  * Exposed secrets
  * Weak encryption patterns
  * Sensitive data leaks

---

## Task 3: A05 — Injection (SSTI)

**Room Objective:**
Understand how improper input handling leads to code execution.

---

### Vulnerability Concept

* Application processes user input as executable code

---

### Attack Type

* Server-Side Template Injection (SSTI)

---

### Q1: Retrieve the contents of flag.txt

`THM{SSTI_FLAG_OBTAINED}`

---

### Explanation

* Input passed into template engine without sanitization
* Malicious payload executed on server
* Allowed reading of local files

---

### Key Learning

* Injection vulnerabilities can lead to full system compromise
* Input must always be treated as untrusted

---

### SOC / DFIR Relevance

* Indicators:

  * Template payload patterns (`{{ }}`, `${}`)
  * Unexpected file access
  * Server-side execution traces

---

## Task 4: A08 — Software or Data Integrity Failures

**Room Objective:**
Understand risks of trusting unverified data and code.

---

### Vulnerability Concept

* Application trusts serialized or external data without validation

---

### Attack Type

* Insecure Deserialization (Python Pickle)

---

### Q1: Contents of flag.txt?

`THM{INSECURE_DESERIALIZATION}`

---

### Explanation

* Malicious serialized payload executed during deserialization
* Allowed arbitrary code execution
* Used to read sensitive file

---

### Key Learning

* Deserialization can directly lead to RCE
* Never trust serialized input

---

### SOC / DFIR Relevance

* Look for:

  * Suspicious serialized payloads
  * Unexpected execution behavior
  * Indicators of remote code execution

---

# Real-World Mapping

| Vulnerability          | Real Scenario                    |
| ---------------------- | -------------------------------- |
| Cryptographic Failures | Weak password storage → breaches |
| Injection              | SQLi / SSTI → data exfiltration  |
| Integrity Failures     | Deserialization → RCE            |

---

# Key Takeaways

* A04: Weak cryptography exposes sensitive data
* A05: Injection enables execution of malicious input
* A08: Trusting data leads to code execution

---

# Reflection

This room reinforces that:

* Most critical vulnerabilities arise from **trusting unsafe data**
* Input validation and secure handling are essential
* Many attacks originate from simple logic flaws

It directly supports progression toward:

**SOC Analyst → DFIR → Threat Intelligence**
