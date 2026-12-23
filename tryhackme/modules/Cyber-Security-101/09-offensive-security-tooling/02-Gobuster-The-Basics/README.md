<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-09-offensive-security-tooling-02-gobuster-the-basics.svg" alt="Gobuster: The Basics banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Gobuster: The Basics

**Path:** Offensive Security Tooling  
**Module Type:** Hands-on (Enumeration / Recon)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/gobusterthebasics"><img src="https://cdn-images.tryhackme.com/room-icons/1773339394962-gobusterthebasics.png" width="110" alt="Gobuster: The Basics room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/gobusterthebasics"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **Gobuster**, a fast enumeration tool used to discover:

- Hidden directories & files  
- Subdomains  
- Virtual hosts  

It focuses on:
- Brute-force based enumeration  
- Wordlist-driven discovery  
- Understanding web infrastructure  

> Gobuster sits between **Reconnaissance → Scanning phase** in pentesting :contentReference[oaicite:0]{index=0}  

---

# Rooms in This Module

| Order | Section | Focus | Status |
|------|--------|------|--------|
| 1 | Introduction | Enumeration basics | ✔ |
| 2 | Setup | Environment config | ✔ |
| 3 | Gobuster Intro | Tool + syntax | ✔ |
| 4 | Dir Mode | Directories & files | ✔ |
| 5 | DNS Mode | Subdomains | ✔ |
| 6 | VHost Mode | Virtual hosts | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Enumeration vs Brute Force  
- Wordlists & attack surface discovery  
- Directory discovery  
- DNS subdomain enumeration  
- Virtual host discovery  
- HTTP response analysis  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Wordlist")
    n1("Directory mode")
    n2("Hidden paths")
    n3("DNS mode")
    n4("Subdomains")
    n5("VHost mode")
    n6("Virtual hosts")
    n0 --> n1
    n1 --> n2
    n0 --> n3
    n3 --> n4
    n0 --> n5
    n5 --> n6
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c5
    class n3 c2
    class n4 c5
    class n5 c2
    class n6 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Gobuster The Basics))
    Introduction
      Enumeration basics
    Setup
      Environment config
    Gobuster Intro
      Tool + syntax
    Dir Mode
      Directories & files
    DNS Mode
      Subdomains
    VHost Mode
      Virtual hosts
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Objective:**  
Understand what Gobuster is used for.

---

### Key Learning

- Gobuster = **enumeration tool using brute force**
- Used in:
  - Pentesting  
  - Bug bounty  
  - Recon  

---

### Insight

> [!TIP]
> You don’t hack what you don’t know exists

---

### Common Struggles

> [!WARNING]
> - Underestimating enumeration  
> - Jumping straight to exploitation  
> - Ignoring hidden endpoints  

---

## Task 2: Environment Setup

**Objective:**  
Prepare environment for enumeration.

---

### Key Learning

- DNS resolution required for subdomains  
- Configured via `/etc/resolv-dnsmasq`  

---

### Insight

> [!TIP]
> Enumeration fails silently if DNS is broken

---

### Common Struggles

> [!WARNING]
> - Forgetting DNS setup  
> - Misconfigured resolver  
> - Assuming tool is broken  

---

## Task 3: Gobuster Introduction

**Objective:**  
Understand Gobuster commands and modes.

---

### Key Learning

Gobuster modes:
- `dir` → directories/files  
- `dns` → subdomains  
- `vhost` → virtual hosts  

---

### Important Flags

| Flag | Purpose |
|------|--------|
| -u | Target URL |
| -w | Wordlist |
| -t | Threads |
| -o | Output file |

---

### Q1: Target URL flag?

`-u`  

> [!NOTE]
> **Explanation:**  
> Specifies the base URL for enumeration.

---

### Q2: Subdomain mode command?

`dns`  

> [!NOTE]
> **Explanation:**  
> Used for DNS-based enumeration.

---

### Insight

> [!TIP]
> Wordlist quality > tool power

---

### Common Struggles

> [!WARNING]
> - Using wrong mode  
> - Bad wordlists  
> - Not tuning threads  

---

## Task 4: Directory & File Enumeration

**Objective:**  
Discover hidden directories and files.

---

### Command

gobuster dir -u http://target -w wordlist.txt

---

### Key Flags

| Flag | Purpose |
|------|--------|
| -x | File extensions |
| -r | Follow redirects |
| --no-tls-validation | Skip TLS check |

---

### Q1: Skip TLS verification flag?

`--no-tls-validation`  

> [!NOTE]
> **Explanation:**  
> Used when HTTPS cert is invalid/self-signed.

---

### Q2: Interesting directory?

`secret`  

> [!NOTE]
> **Explanation:**  
> Found via directory brute-force.

---

### Q3: Flag in JS file?

`THM{ReconWasASuccess}`  

> [!NOTE]
> **Explanation:**  
> Hidden file discovered inside enumerated directory.

---

### Insight

> [!TIP]
> Hidden directories = biggest attack surface

---

### Common Struggles

> [!WARNING]
> - Not checking discovered directories recursively  
> - Ignoring status codes  
> - Missing file extensions  

---

## Task 5: Subdomain Enumeration

**Objective:**  
Discover subdomains via DNS brute force.

---

### Command

gobuster dns -d domain.thm -w wordlist.txt

---

### Key Flags

| Flag | Purpose |
|------|--------|
| -d | Domain |
| -i | Show IPs |
| -r | Custom resolver |

---

### Q1: Required shorthand flag?

`-d`  

> [!NOTE]
> **Explanation:**  
> Defines target domain.

---

### Q2: Number of subdomains?

`4`  

> [!NOTE]
> **Explanation:**  
> Found via DNS enumeration.

---

### Insight

> [!TIP]
> Subdomains often have weaker security than main domain

---

### Common Struggles

> [!WARNING]
> - DNS misconfiguration  
> - Using wrong wordlists  
> - Not verifying results  

---

## Task 6: VHost Enumeration

**Objective:**  
Discover virtual hosts on same server.

---

### Command

gobuster vhost -u http://IP -w wordlist.txt --domain domain.thm --append-domain

---

### Key Concept

- **VHosts ≠ Subdomains**
  - VHosts → server-side  
  - Subdomains → DNS  

---

### Q1: Number of valid vhosts (200 OK)?

`4`  

> [!NOTE]
> **Explanation:**  
> Filtered valid responses using status codes.

---

### Insight

> [!TIP]
> Same IP ≠ Same application

---

### Common Struggles

> [!WARNING]
> - Confusing vhost vs subdomain  
> - Not filtering false positives  
> - Ignoring response size filtering  

---

## Task 7: Conclusion

- Learned all 3 modes:
  - dir  
  - dns  
  - vhost  
- Applied real enumeration techniques  

---

# Tools Used

- Gobuster  
- Wordlists (SecLists, dirbuster)  
- HTTP/DNS  

---

# Commands Cheat Sheet

Directory

gobuster dir -u http://target -w wordlist.txt

With extensions

gobuster dir -u http://target -w wordlist.txt -x php,js

Subdomains

gobuster dns -d domain.thm -w wordlist.txt

VHosts

gobuster vhost -u http://IP -w wordlist.txt --domain domain.thm --append-domain

---

# Reflection

This module builds:

> **Discovery before exploitation mindset**

Key takeaways:

- Enumeration = most important phase  
- Hidden endpoints = real vulnerabilities  
- Wordlists drive success  
- Automation scales recon  

From a **Blue Team / SOC POV**:

- High request spikes → detection signal  
- Enumeration patterns → alert indicators  
- Directory brute-force → log anomalies  
