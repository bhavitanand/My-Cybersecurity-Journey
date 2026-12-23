<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-04-offensive-and-web-password-cracking.svg" alt="Password Cracking banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Password Cracking

**Path:** Stand-alone room (Offensive security)  
**Module Type:** Hands-on  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/passwordcracking"><img src="https://cdn-images.tryhackme.com/room-icons/6808d44047ac5684351c94da-1779195328261" width="110" alt="Password Cracking room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/passwordcracking"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Offline password recovery from start to finish: how passwords are stored, identifying the algorithm, choosing an attack, running John the Ripper and Hashcat, and four practical hashes.

> **The algorithm and the password both decide how long a hash survives.**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Storage | Hashing and salting | ✔ |
| 3 | Identification | Formats and modes | ✔ |
| 4 | Strategies | Dictionary, rules, mask | ✔ |
| 5 | Tools | John and Hashcat | ✔ |
| 6 | Practical | Four hashes | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- One-way, deterministic, fixed length, collision resistance
- Salts and rainbow tables
- Fast versus slow hashes
- Attack selection

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Get hash")
    n1("Identify type")
    n2("Pick wordlist, rules or mask")
    n3("Crack offline")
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
  root((Password Cracking))
    Introduction
      Objectives
    Storage
      Hashing and salting
    Identification
      Formats and modes
    Strategies
      Dictionary, rules, mask
    Tools
      John and Hashcat
    Practical
      Four hashes
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### Where Hashes Come From

A leaked database, a captured network handshake or a compromised machine can all yield hashes. In each case the attacker works offline, so account lockout and rate limits on the real service give no protection at all.

---

### Q1: Ready

No answer needed.

---

## Task 2: How Passwords Are Stored

### Key Learning

| Algorithm | Length | For passwords? |
|-----------|--------|----------------|
| MD5 | 32 hex | No |
| SHA-1 | 40 hex | No |
| SHA-256 | 64 hex | Too fast on its own |
| NTLM | 32 hex | Legacy Windows |
| bcrypt | about 60, `$2` prefix | Yes, slow by design |
| Argon2 | variable | Yes, memory-hard |

A per-user **salt** makes equal passwords hash differently and defeats precomputed tables. RockYou (2009) leaked about 32 million plaintext passwords; Aptoide (2020) used unsalted SHA-1.

---

### Speed Is the Point

General-purpose hashes were designed to be fast for integrity and signatures, which suits an attacker with a GPU. Password algorithms are deliberately costly, and the cost factor can be raised as hardware improves. The same slowdown applies to the defender once per login, which is affordable; the attacker pays it for every guess. Modern bcrypt and Argon2 libraries create and store the salt automatically.

---

### Q1: Property meaning a hash cannot be reversed?

One-way

### Q2: Random string added to prevent rainbow tables?

Salt

### Q3: Algorithm designed for passwords and deliberately slow?

bcrypt

---

## Task 3: Identifying Hash Types

### Key Learning

Check length and prefix, then use `hashid` or `hashcat --identify`. MD5 and NTLM look identical; source decides. Never submit client hashes to online services.

| Algorithm | Hashcat `-m` | John format |
|-----------|--------------|-------------|
| MD5 | 0 | raw-md5 |
| SHA-1 | 100 | raw-sha1 |
| SHA-256 | 1400 | raw-sha256 |
| SHA-512 | 1700 | raw-sha512 |
| NTLM | 1000 | nt |
| bcrypt | 3200 | bcrypt |

---

### Using Context

A 32-character value from a Windows account store is almost certainly NTLM; one from a web database is more likely MD5. When an identification tool lists several candidates, try the likeliest first and switch if a full run finds nothing. A wrong mode is a common reason for no results.

---

### Q1: Length of a SHA-256 hash?

64

### Q2: John format for SHA-256?

raw-sha256

---

## Task 4: Wordlists and Strategies

### Key Learning

| Situation | Attack |
|-----------|--------|
| Nothing known | Dictionary (rockyou) |
| Likely mutated | Dictionary with rules (best64) |
| Known policy or shape | Mask |
| Tiny search space | Brute force |

Mask placeholders: `?l` lower, `?u` upper, `?d` digit, `?s` symbol, `?a` all. Policies produce predictable patterns, which rules exploit.

---

### Search Space

Six lowercase letters give about 309 million combinations; eight mixed-case letters and digits give about 218 trillion. This is why brute force is kept for very small spaces, and why lists of real leaked passwords are so effective: they follow human choices.

---

### Rules in Practice

Policies create predictable habits: a capital first letter, a trailing digit or exclamation mark, simple letter substitutions. Rule files apply thousands of such edits to each word. Start with a small high-yield rule set and move to larger ones only if needed. Very large compiled breach lists show that attackers are drawing on real choices rather than guessing.

---

### Q1: Full path of rockyou on the AttackBox?

/usr/share/wordlists/rockyou.txt

### Q2: Attack applying capitalisation and suffix transforms?

Rule-based

### Q3: Capital, six lowercase, two digits: which attack?

Mask

---

## Task 5: John the Ripper and Hashcat

### Key Learning

John is CPU-based with broad format support; auto-detect can pick wrongly, so set `--format`. Hashcat is GPU-accelerated and needs the mode. Both keep a potfile.

```bash
john --format=raw-md5 --wordlist=rockyou.txt hash.txt
john --show --format=raw-md5 hash.txt
hashcat -m 0 -a 0 hash.txt rockyou.txt
hashcat -m 0 -a 3 hash.txt '?u?l?l?l?d?d'
```

---

### Practical Behaviour

Both tools remember cracked hashes and skip them next time, and Hashcat sessions can be named and resumed. On a lab machine without a GPU, Hashcat runs on the CPU.

---

### Choosing the Tool

John suits quick attempts, unusual formats and Unix shadow entries. Hashcat suits long, high-throughput runs. For bcrypt the hardware advantage shrinks because the cost factor limits both.

---

### Q1: Better for many SHA-256 hashes quickly?

Hashcat

### Q2: Mode number for a mask attack?

3

### Q3: John flag showing cracked passwords?

--show

---

## Task 6: Practical

---

### Reading the Results

Two of the supplied hashes share one plaintext yet look nothing alike, which shows that the algorithm, not only the password, shapes the stored value.

---

### Q1: Algorithm in hash1.txt?

MD5

### Q2: Hashcat mode for hash2.txt?

1400

### Q3: Plaintext of hash1?

123456

### Q4: Shared plaintext of hash2 and hash3?

password

### Q5: Plaintext of hash4?

hayden07

> [!NOTE]
> **Explanation:** All came from dictionary attacks; the bcrypt hash was noticeably slower.

---

## Task 7: Conclusion

### Q1: Completed

No answer needed.

---

# Tools / Technologies Introduced

- hashid, John the Ripper, Hashcat, rockyou, SecLists

---

# Cheat Sheet

Identify, then dictionary, then rules, then mask.

---

# Reflection

Every cracked value here was weak; a slow hash only buys time for a poor password.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - After any hash exposure, assume weak passwords are known and force resets
> - Treat credential database or SAM access as a critical alert
