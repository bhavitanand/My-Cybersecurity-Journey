<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-14-owasp-top-10-2025-02-application-design-flaws.svg" alt="OWASP Top 10 (2025) — Application Design Flaws banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: OWASP Top 10 (2025) — Application Design Flaws

**Path:** Web Security Fundamentals
**Module Type:** Concept + Practical (Design-Level Vulnerabilities)
**Difficulty:** Beginner–Intermediate
**Status:** Completed

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/owasptopten2025two"><img src="https://cdn-images.tryhackme.com/room-icons/owasptopten2025two-1785241451787.png" width="110" alt="OWASP Top 10 2025: Application Design Flaws room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/owasptopten2025two"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room explores OWASP Top 10 (2025) vulnerabilities caused by **poor system design, unsafe configurations, and weak dependencies**.

Covered categories:

* AS02: Security Misconfigurations
* AS03: Software Supply Chain Failures
* AS04: Cryptographic Failures
* AS06: Insecure Design

---

# Rooms in This Module

| Order | Section      | Primary Focus              | Status |
| ----- | ------------ | -------------------------- | ------ |
| 1     | Introduction | Setup & overview           | ✔      |
| 2     | AS02         | Security Misconfigurations | ✔      |
| 3     | AS03         | Supply Chain Failures      | ✔      |
| 4     | AS04         | Cryptographic Failures     | ✔      |
| 5     | AS06         | Insecure Design            | ✔      |
| 6     | Conclusion   | Key takeaways              | ✔      |

---

# Key Concepts Covered

* Configuration-based vulnerabilities
* Dependency and supply chain risks
* Cryptographic misimplementation
* Design-level security flaws
* Real-world exploitation scenarios

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Weak design")
    n1("Missing control")
    n2("Misconfiguration or supply chain")
    n3("Exploitable application")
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
  root((OWASP Top 10 2025 — Application))
    Introduction
      Setup & overview
    AS02
      Security Misconfigurations
    AS03
      Supply Chain Failures
    AS04
      Cryptographic Failures
    AS06
      Insecure Design
    Conclusion
      Key takeaways
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**
Understand how poor design and configuration lead to exploitable vulnerabilities.

---

### Key Learning

* Not all vulnerabilities are coding bugs
* Many originate from:

  * Misconfiguration
  * Poor architecture
  * Weak assumptions

---

### Insight

> [!TIP]
> Security must be built into design, not added later

---

## Task 2: AS02 — Security Misconfigurations

**Room Objective:**
Identify risks caused by unsafe system configurations.

---

### Vulnerability Concept

* Systems deployed with:

  * Default settings
  * Exposed services
  * Misconfigured permissions

---

### Common Issues

* Default credentials
* Public cloud storage
* Verbose error messages
* Exposed APIs/admin panels

---

### Q1: What's the flag?

`THM{V3RB0S3_3RR0R_L34K}`

---

### Explanation

* Application leaked **internal details via verbose error messages**
* Indicates improper production configuration

---

### Key Learning

* Misconfigurations are often the **easiest attack vector**
* No exploit needed — just observation

---

### SOC / DFIR Relevance

* Repeated error-triggering requests
* API probing activity
  → Indicators of reconnaissance

---

## Task 3: AS03 — Software Supply Chain Failures

**Room Objective:**
Understand risks from third-party dependencies.

---

### Vulnerability Concept

* Application relies on:

  * Outdated
  * Unverified
  * Compromised components

---

### Attack Scenario

* Found vulnerable dependency:

  * `vulnerable_utils.py`

---

### Q1: What's the flag?

`THM{SUPPLY_CH41N_VULN3R4B1L1TY}`

---

### Explanation

* Vulnerability existed in **dependency, not main code**
* Exploiting supply chain bypasses traditional defenses

---

### Key Learning

* Dependencies expand attack surface significantly
* Trusting third-party code blindly is dangerous

---

### SOC / DFIR Relevance

* Indicators:

  * Suspicious behavior from trusted apps
  * Unexpected outbound connections
  * Malicious updates

---

## Task 4: AS04 — Cryptographic Failures

**Room Objective:**
Identify improper use of encryption mechanisms.

---

### Vulnerability Concept

* Weak or incorrect cryptographic implementation

---

### Common Issues

* Hardcoded keys
* Weak algorithms
* No encryption
* Poor key management

---

### Q1: What's the flag?

`THM{CRYPTO_FAILURE_H4RDCOD3D_K3Y}`

---

### Explanation

* Encryption key was **hardcoded in application**
* Allowed easy decryption of sensitive data

---

### Key Learning

* Encryption is useless if keys are exposed
* Key management is as important as encryption itself

---

### SOC / DFIR Relevance

* Look for:

  * Exposed secrets
  * Plaintext sensitive data
  * Abnormal decryption activity

---

## Task 5: AS06 — Insecure Design

**Room Objective:**
Understand vulnerabilities caused by flawed architecture.

---

### Vulnerability Concept

* Security flaws built into system logic

---

### Attack Scenario

* Application assumed:

  * Only mobile clients would access API

* Bypassed restriction via direct requests

---

### Q1: What's the flag?

`THM{1NS3CUR3_D35IGN_4SSUMPT10N}`

---

### Explanation

* Security relied on **assumption instead of enforcement**
* No proper validation or access control

---

### Key Learning

* Design flaws cannot be patched easily
* Require rethinking system architecture

---

### SOC / DFIR Relevance

* Requires behavioral detection
* Indicators:

  * Unexpected access patterns
  * Abuse of backend APIs

---

## Task 6: Conclusion

---

### Key Takeaways

* **AS02:** Secure configurations are critical
* **AS03:** Dependencies must be verified
* **AS04:** Cryptography must be implemented correctly
* **AS06:** Secure design is foundational

---

# Real-World Mapping

| Vulnerability          | Real Scenario                |
| ---------------------- | ---------------------------- |
| Misconfiguration       | Public cloud data leaks      |
| Supply Chain           | Compromised software updates |
| Cryptographic Failures | Hardcoded API keys           |
| Insecure Design        | Logic-based API bypass       |

---

# Reflection

This room highlights that:

* Many vulnerabilities originate from **design and deployment mistakes**
* Attackers often exploit **simple misconfigurations and assumptions**
* Secure architecture is essential for long-term defense

It directly supports progression toward:

**SOC Analyst → DFIR → Threat Intelligence**
