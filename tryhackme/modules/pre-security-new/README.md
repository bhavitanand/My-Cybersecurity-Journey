<!-- viz:banner -->
<p align="center">
  <img src="../../../assets/banners/tryhackme-modules-pre-security-new.svg" alt="Pre Security (New) — TryHackMe Journey banner" width="100%">
</p>
<!-- /viz:banner -->

# Pre Security (New) — TryHackMe Journey

This section documents my progression through the new **TryHackMe Pre Security** path, which replaced the [Legacy path](../pre-security-legacy). Sections 1–3 are carried over unchanged from Legacy, so their notes are linked rather than duplicated. Sections 4–7 are new or restructured and are documented here.

**Path:** Pre Security (New)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Overview

The Pre Security (New) path expands upon the Legacy path by integrating computer fundamentals, cloud exposure, cryptography mechanics, software logic, and practical offensive and defensive exercises.

While the Legacy version focused on understanding systems (networking, Linux, Windows, web protocols), the updated version transitions into:

- Applied security mindset (CIA triad as analytical framework)
- Cryptography foundations (symmetric, asymmetric, HTTPS hybrid model)
- Basic automation and scripting exposure
- Offensive enumeration and password attack tooling
- Defensive infrastructure mapping and layered security

This path marks the shift from “how systems work” to “how systems are attacked and protected.”

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Introduction to Cyber Security")
        n1("Network Fundamentals")
        n2("How The Web Works")
        n3("Computer Fundamentals")
        n0 --> n1
        n1 --> n2
        n2 --> n3
    end
    subgraph r1[" "]
        direction LR
        n4("Operating Systems Basics")
        n5("Software Basics")
        n6("Attacks and Defenses")
        n4 --> n5
        n5 --> n6
    end
    r0 --> r1
    style r0 fill:transparent,stroke:transparent
    style r1 fill:transparent,stroke:transparent
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c2
    class n4 c3
    class n5 c4
    class n6 c5
```

---
<!-- /viz:diagram -->

# Modules Covered

---

### 01 — Introduction to Cyber Security  
[`01-introduction-to-cyber-security`](./01-introduction-to-cyber-security)

- Offensive Security Intro — Red Team Fundamentals
- Defensive Security Intro — Blue Team Fundamentals
- Careers in Cyber — Industry Overview

---

### 02 — Network Fundamentals  
[`02-network-fundamentals`](./02-network-fundamentals)

- What is Networking? — Network Basics
- Intro to LAN — Local Networks
- OSI Model — Layered Model
- Packets & Frames — Data Transmission
- Extending Your Network — NAT & Internet

---

### 03 — How The Web Works  
[`03-how-the-web-works`](./03-how-the-web-works)

- DNS in Detail — Domain Resolution
- HTTP in Detail — Web Protocol
- How Websites Work — Web Architecture
- Putting it all together — Request Lifecycle

---

### 04 — Computer Fundamentals  
[`04-computer-fundamentals`](./04-computer-fundamentals)

- Inside a Computer System — Hardware Basics
- Computer Types — System Classifications
- Client-Server Basics — Infrastructure Model
- Virtualisation Basics — Hypervisors & VMs
- Cloud Computing Fundamentals — Cloud Models

---

### 05 — Operating Systems Basics  
[`05-operating-systems-basics`](./05-operating-systems-basics)

- Operating Systems: Introduction — OS Concepts
- Windows Basics — Windows Overview
- Linux CLI Basics — Linux Command Line
- Windows CLI Basics — Windows Command Line
- Operating System Security — OS Security Controls

---

### 06 — Software Basics  
[`06-software-basics`](./06-software-basics)

- Data Representation — Binary & Hex
- Data Encoding — ASCII & Unicode
- Python: Simple Demo — Programming Logic
- JavaScript: Simple Demo — Input Handling
- Database SQL Basics — Query Fundamentals

---

### 07 — Attacks and Defenses  
[`07-attacks-and-defenses`](./07-attacks-and-defenses)

- The CIA Triad — Security Pillars
- Cryptography Concepts — Encryption Models
- Become a Hacker — Offensive Basics
- Become a Defender — Defensive Basics

---

# Tools / Technologies Used

- Gobuster — Directory enumeration  
- Hydra — Password dictionary attacks  
- Linux CLI utilities  
- Windows CMD utilities  
- Basic Python scripting  
- SQL query logic  
- HTTPS certificate inspection  

---

# Cross-Platform Command Comparison

| Function | Linux | Windows CMD / PowerShell |
|----------|--------|--------------------------|
| Show current directory | `pwd` | `cd` |
| List files | `ls` | `dir` |
| Show hidden files | `ls -la` | `dir /a` |
| Change directory | `cd` | `cd` |
| View file contents | `cat file.txt` | `type file.txt` |
| Current user | `whoami` | `whoami` |
| Hostname | `hostname` | `hostname` |
| Network config | `ip a` | `ipconfig /all` |
| Active connections | `netstat -tulnp` | `netstat -ano` |
| Running processes | `ps aux` | `tasklist` |
| Kill process | `kill PID` | `taskkill /PID` |
| Manage services | `systemctl status` | `sc query` |
| Clear screen | `clear` | `cls` |

---

# Upgrade from Legacy – Summary

| Area | Legacy | New Path Upgrade |
|------|--------|-----------------|
| System Basics | Networking + OS | Added computer architecture |
| Programming | Minimal | Python, JS, SQL |
| Crypto | Surface | Practical models |
| Offensive | Conceptual | Tool-based exposure |
| Defensive | Introductory | Layered defense model |
| Cloud | Not covered | Virtualisation + cloud models |

---

# Final Technical Takeaways

Pre Security (New) establishes:

- Infrastructure awareness
- Cross-platform literacy
- Basic scripting logic
- Encoding clarity
- Cryptographic fundamentals
- Offensive enumeration exposure
- Authentication attack understanding
- Defensive layered thinking

Most importantly, it builds the foundation for:

- SOC analysis
- Threat detection
- Incident classification
- Log reasoning
- Blue Team progression
- Future DFIR skill development

