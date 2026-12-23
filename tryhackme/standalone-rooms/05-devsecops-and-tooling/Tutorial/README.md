<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-05-devsecops-and-tooling-tutorial.svg" alt="Tutorial banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Tutorial

**Path:** Stand-alone room (Platform onboarding)  
**Module Type:** Setup  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/tutorial"><img src="https://cdn-images.tryhackme.com/room-icons/c916cc3206c2199f9b5e9db43d5a15e9.png" width="110" alt="Tutorial room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/tutorial"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

The first-machine walkthrough: start an AttackBox, start a lab machine, browse to it and collect a flag.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Starting your first machine | Lab workflow | ✔ |

---

# Key Concepts Covered (Module-Level)

- AttackBox versus lab (target) machine
- Machine IP address
- OpenVPN alternative
- Flags

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Start machine")
    n1("Get its IP")
    n2("Connect from AttackBox")
    n3("Find the flag")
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

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Starting your first machine

**Room Objective:** Confirm the lab connection works.

### Key Learning

The AttackBox is the machine you work from; the lab machine is the one you interact with. Copy the target IP from the deployment panel and open it in the AttackBox browser, or use your own computer over OpenVPN. Terminate machines when done. A flag is a piece of text proving an action was performed.

### Q1: Flag shown on the machine's website?

flag{connection_verified}

### Insight

> [!TIP]
> Checking connectivity first separates lab network problems from mistakes in the task.

### Common Struggles

> [!WARNING]
> - Browsing before the machine has finished booting
> - Using your normal browser without the VPN

---

# Tools / Technologies Introduced

- AttackBox, OpenVPN

---

# Cheat Sheet

Start AttackBox, start lab machine, wait, browse to its IP, terminate.

---

# Reflection

Short onboarding that every later practical depends on.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Keep lab VPN connections off sensitive work devices
