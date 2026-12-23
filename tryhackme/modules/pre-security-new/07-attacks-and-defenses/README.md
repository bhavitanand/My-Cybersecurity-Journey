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
