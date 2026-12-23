<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-09-offensive-security-tooling-01-hydra.svg" alt="Hydra banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Hydra

**Path:** Offensive Security Tooling  
**Module Type:** Hands-on (Password Attacks / Brute Force)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/hydra"><img src="https://cdn-images.tryhackme.com/room-icons/69208399c3fe8b0416103c51e291e117.png" width="110" alt="Hydra room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/hydra"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **Hydra**, a fast and flexible brute-force tool used to crack login credentials across multiple protocols.

It focuses on:
- Password brute-forcing concepts  
- Hydra command syntax  
- Attacking SSH and web login forms  
- Understanding authentication weaknesses  

Hydra enables:
> **Automated credential attacks against exposed services**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | What Hydra is | ✔ |
| 2 | Using Hydra | Practical attacks | ✔ |

---

# Key Concepts Covered (Module-Level)

- Brute-force attacks  
- Credential stuffing basics  
- Authentication protocols (SSH, HTTP)  
- Wordlists and password security  
- Parallel execution (threads)  
- Web form attack structure  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Username list")
    n1("Parallel login attempts")
    n2("Password wordlist")
    n3("Valid credentials")
    n0 --> n1
    n2 --> n1
    n1 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c0
    class n3 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Hydra))
    Introduction
      What Hydra is
    Using Hydra
      Practical attacks
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Hydra Introduction

**Room Objective:**  
Understand Hydra and its capabilities.

---

### Key Learning

- Hydra = **online password cracking tool**  
- Automates login attempts across:
  - SSH  
  - FTP  
  - HTTP  
  - SMB  
  - Many more protocols  

---

### Supported Protocols

Examples:
- SSH  
- FTP  
- HTTP/HTTPS  
- SMB  
- RDP  
- MySQL  

---

### Key Insight

> [!TIP]
> Weak passwords = trivial to brute-force

---

### Security Implication

- Default creds (admin:admin) → high risk  
- Short/simple passwords → easily cracked  
- No rate limiting → critical vulnerability  

---

### Common Struggles

> [!WARNING]
> - Thinking brute-force = outdated (it’s not)  
> - Ignoring password policy importance  
> - Not understanding protocol differences  

---

## Task 2: Using Hydra

**Room Objective:**  
Perform brute-force attacks using Hydra.

---

### Key Learning

Hydra syntax depends on:
- Target protocol  
- Username(s)  
- Password list  
- Service configuration  

---

### Basic Command Structure

hydra -l <username> -P <wordlist> <target> <protocol>

---

### Example: FTP Attack

hydra -l user -P passlist.txt ftp://MACHINE_IP

---

### SSH Brute Force

hydra -l <username> -P <wordlist> MACHINE_IP -t 4 ssh

---

### Important Options

| Option | Purpose |
|--------|--------|
| -l | Username |
| -P | Password list |
| -t | Threads (parallel attempts) |

---

### Insight

> [!TIP]
> - More threads = faster attack  
> - But too many → detection risk  

---

### Web Form Brute Force (POST)

hydra -l <username> -P <wordlist> MACHINE_IP http-post-form "/:username=^USER^&password=^PASS^:F=incorrect" -V

---

### Breakdown

| Component | Meaning |
|----------|--------|
| ^USER^ | Replaced with username |
| ^PASS^ | Replaced with password |
| F=incorrect | Failure response indicator |

---

### Key Insight

> [!TIP]
> Hydra needs **failure condition**, not success

---

### Q1: Molly web password flag?

THM{2673a7dd116de68e85c48ec0b1f2612e}  

> [!NOTE]
> **Explanation:**  
> Brute-forced web login using `http-post-form`.

---

### Q2: Molly SSH password flag?

THM{c8eeb0468febbadea859baeb33b2541b}  

> [!NOTE]
> **Explanation:**  
> Used Hydra with SSH protocol and password list.

---

### Common Struggles

> [!WARNING]
> - Incorrect form parameters (very common)  
> - Not identifying failure message  
> - Wrong endpoint path  
> - Using wrong protocol (HTTP vs HTTPS)  
> - Too many threads → blocked  

---

# Tools / Technologies Used in This Module

- Hydra  
- SSH  
- HTTP POST forms  
- Wordlists (password lists)  

---

# Commands, Syntax & Patterns to Remember

Basic

hydra -l user -P pass.txt <target> <protocol>

SSH

hydra -l user -P pass.txt MACHINE_IP ssh

Web POST

hydra -l user -P pass.txt MACHINE_IP http-post-form "/:username=^USER^&password=^PASS^:F=incorrect"

Threads

-t 4

Verbose

-V

---

# Reflection

This module introduces:

> **credential attacks as a real-world threat**

Key takeaways:

- Authentication = weakest link  
- Brute-force still works on misconfigured systems  
- Web forms require **structure understanding**  
- Automation massively scales attacks  

This directly connects to:

- Password spraying  
- Credential stuffing  
- SOC detection (login anomalies)  
- DFIR analysis (failed login spikes)  
