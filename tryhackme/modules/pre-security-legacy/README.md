<!-- viz:banner -->
<p align="center">
  <img src="../../../assets/banners/tryhackme-modules-pre-security-legacy.svg" alt="Pre Security (Legacy) — TryHackMe Journey banner" width="100%">
</p>
<!-- /viz:banner -->

# Pre Security (Legacy) — TryHackMe Journey

This section documents my progression through the **TryHackMe Pre Security (Legacy)** path. The path has since been replaced by the new [Pre Security](../pre-security-new) path, but the legacy rooms are still where my notes for networking, web, Linux and Windows fundamentals live.

**Path:** Pre Security (Legacy)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Overview

The **Pre Security (Legacy)** path establishes foundational knowledge required to understand modern cybersecurity operations. It provides structured exposure to five core domains:

- Cyber security fundamentals
- Networking principles
- Web technologies
- Linux operating system fundamentals
- Windows operating system fundamentals

The module focuses on understanding how systems function before analyzing how they are attacked or defended. It introduces the CIA triad, networking models, DNS resolution, HTTP protocol mechanics, Linux file systems and permissions, Windows NTFS architecture, system utilities, and built-in security mechanisms.

This path builds technical literacy necessary for further progression into SOC operations, DFIR, threat analysis, and incident response workflows.

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Introduction to Cyber Security")
    n1("Network Fundamentals")
    n2("How The Web Works")
    n3("Linux Fundamentals")
    n4("Windows Fundamentals")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c4
    class n4 c5
```

---
<!-- /viz:diagram -->

# Modules Covered

---

### 01 — Introduction to Cyber Security  
[`01-introduction-to-cyber-security`](./01-introduction-to-cyber-security)

- Offensive Security Intro — Red Team Fundamentals
- Defensive Security Intro — Blue Team Fundamentals
- Careers in Cyber — Industry Roles

---

### 02 — Network Fundamentals  
[`02-network-fundamentals`](./02-network-fundamentals)

- What is Networking? — Core Networking Concepts
- Intro to LAN — Local Area Networks
- OSI Model — Layered Network Model
- Packets & Frames — Data Transmission
- Extending Your Network — Internet Connectivity

---

### 03 — How The Web Works  
[`03-how-the-web-works`](./03-how-the-web-works)

- DNS in Detail — Domain Resolution
- HTTP in Detail — Web Protocol
- How Websites Work — Web Architecture
- Putting it all together — Web Communication Flow

---

### 04 — Linux Fundamentals  
[`04-linux-fundamentals`](./04-linux-fundamentals)

- Linux Fundamentals Part 1 — CLI & File System
- Linux Fundamentals Part 2 — Permissions & SSH
- Linux Fundamentals Part 3 — Processes & Logs

---

### 05 — Windows Fundamentals  
[`05-windows-fundamentals`](./05-windows-fundamentals)

- Windows Fundamentals 1 — OS Structure
- Windows Fundamentals 2 — System Utilities
- Windows Fundamentals 3 — Windows Security

---

# Consolidated Command Reference

## Linux

- pwd
- ls -la
- chmod
- chown
- ssh
- ps aux
- top
- systemctl
- cat

## Windows

- taskmgr
- msconfig
- compmgmt.msc
- eventvwr.msc
- resmon.exe
- msinfo32.exe
- control.exe
- ipconfig /all
- netstat -ano
- net user

---

# Technical Takeaways

Pre Security (Legacy) established:

- Networking literacy (OSI, TCP/IP, DNS, HTTP)
- Web request lifecycle understanding
- Linux CLI competence
- Windows system familiarity
- Endpoint security awareness
- Log analysis exposure
- Process monitoring fundamentals

The module focused on understanding how systems function before progressing to exploitation or advanced detection.

This foundational understanding supports further study in:

- SOC analysis
- Threat detection
- Incident response
- Forensics
- Vulnerability research

