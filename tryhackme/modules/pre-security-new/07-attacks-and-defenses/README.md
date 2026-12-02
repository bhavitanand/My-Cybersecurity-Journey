# TryHackMe Module: Attacks and Defenses

**Path:** Pre Security (New)  
**Module Type:** Theory + Hands-on  
**Difficulty:** Beginner  
**Status:** Completed  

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
