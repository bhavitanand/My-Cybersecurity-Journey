<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-03-recon-osint-networking-network-security.svg" alt="Network Security banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Network Security

**Path:** Stand-alone room (Networking)  
**Module Type:** Concept + Practical  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/intronetworksecurity"><img src="https://cdn-images.tryhackme.com/room-icons/01d0111f4aa4a8dce8143903e99eefd4.png" width="110" alt="Network Security room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/intronetworksecurity"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

A beginner's view of protecting networks: the hardware and software that do it, the attacker's steps as the **Cyber Kill Chain**, and a lab that turns one exposed file on an FTP server into full control of a Linux machine.

It covers:

- Firewalls, IDS, IPS and VPN appliances
- Antivirus and host firewalls
- The seven kill chain stages
- Scanning with Nmap, anonymous FTP and password reuse

> One file in the wrong folder can undo every control in front of it

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Controls and data breach cost | ✔ |
| 2 | Methodology | Cyber Kill Chain | ✔ |
| 3 | Practical Example of Network Security | Recon to root | ✔ |

---

# Key Concepts Covered (Module-Level)

- Confidentiality, integrity and availability of a network
- Hardware and software defences
- Attack stages
- Exposed services and leaked credentials

---

# The Attack in the Lab

```mermaid
flowchart LR
    N["Nmap scan<br/>FTP, SSH, HTTP"] --> F["Anonymous FTP login"]
    F --> S["Script file contains<br/>a password"]
    S --> R["Same password<br/>works for root"]
    R --> A["Every user's files"]
    classDef recon fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef weak fill:#bf8700,stroke:#7d5800,color:#ffffff
    classDef bad fill:#d1242f,stroke:#82071e,color:#ffffff
    class N recon
    class F,S weak
    class R,A bad
```

---

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Network Security))
    Introduction
      Controls and data breach cost
    Methodology
      Cyber Kill Chain
    Practical Example of Network Security
      Recon to root
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Define network security and name the common controls.

---

### Key Learning

Network security is the devices, technologies and processes that protect the confidentiality, integrity and availability of a network and its data.

| Control | Form | Job |
|---------|------|-----|
| Firewall appliance | Hardware | Allows and blocks connections by rules |
| IDS | Hardware appliance | Detects intrusions and attempts |
| IPS | Hardware appliance | Blocks them |
| VPN concentrator | Hardware | Protects confidentiality and integrity in transit |
| Antivirus | Software | Detects and blocks malicious files |
| Host firewall | Software | Filters traffic on one machine |

The room cites IBM's 2021 figures: an average breach cost of 4.24 million dollars, rising to 9.23 million in healthcare.

---

### Q1: What type of firewall is Windows Defender Firewall?

Host Firewall

---

### Insight

> [!TIP]
> IDS tells you, IPS acts for you, and acting wrongly can break legitimate traffic

---

### Common Struggles

> [!WARNING]
> - Mixing up IDS and IPS

---

## Task 2: Methodology

**Room Objective:**  
Understand the order an intrusion usually follows.

---

### Key Learning

Lockheed Martin's **Cyber Kill Chain** has seven steps.

```mermaid
flowchart LR
    a[1 Recon] --> b[2 Weaponisation] --> c[3 Delivery] --> d[4 Exploitation] --> e[5 Installation] --> f[6 Command and Control] --> g[7 Actions on Objectives]
    classDef early fill:#2ea44f,stroke:#165c2b,color:#ffffff
    classDef mid fill:#bf8700,stroke:#7d5800,color:#ffffff
    classDef late fill:#d1242f,stroke:#82071e,color:#ffffff
    class a,b,c early
    class d,e mid
    class f,g late
```

| Step | Meaning |
|------|---------|
| Recon | Learn about the target: servers, systems, addresses, names, emails |
| Weaponisation | Prepare a malicious file |
| Delivery | Get it to the target, by email or USB for example |
| Exploitation | The malicious part executes |
| Installation | Malware is installed |
| Command and Control | The attacker can control the system |
| Actions on Objectives | The goal, such as data exfiltration |

---

### Q1: Stage where the attacker gathers information?

Recon

---

### Insight

> [!TIP]
> Breaking any one stage can stop the attack, and earlier is cheaper

---

### Common Struggles

> [!WARNING]
> - Expecting every intrusion to follow all seven steps

---

## Task 3: Practical Example of Network Security

**Room Objective:**  
Attack a Linux target from the AttackBox.

---

### Key Learning

1. `nmap` finds FTP, SSH and HTTP
2. The FTP server accepts the `anonymous` login
3. `ls` shows the files and `get` downloads one, a shell script holding a password
4. `su` with that password gives **root**
5. As root, the flags in `/root` and in another user's home folder are readable

Linux shows nothing while you type a password. That is expected.

---

### Q1: Password found in the file?

*(redacted: lab root password)*

### Q2: Flag in the root directory?

THM{FTP_SERVER_OWNED}

### Q3: Flag in the librarian's home directory?

THM{LIBRARIAN_ACCOUNT_COMPROMISED}

---

### Insight

> [!TIP]
> Anonymous access, a password in a script and reuse for root are three separate mistakes, and fixing any one breaks the chain

---

### Common Struggles

> [!WARNING]
> - Thinking a password prompt is frozen because nothing appears

---

# Tools / Technologies Introduced

- Nmap
- FTP client
- `su`, `cd`, `ls`, `cat`

---

# Cheat Sheet

| Goal | Command |
|------|---------|
| Scan a host | `nmap TARGET` |
| Connect by FTP | `ftp TARGET` |
| Download a file | `get filename` |
| Become root | `su` |

---

# Reflection

The hardware in the first task never came into it. The compromise came from configuration and a careless file.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Alert on anonymous FTP logins and on any FTP where it is not expected
> - Search shares and public folders for credentials
> - Watch for `su` to root shortly after a new login
> - Keep authentication logs off the host
