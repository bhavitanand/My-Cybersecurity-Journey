<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-02-soc-detection-and-intel-cyber-kill-chain.svg" alt="Cyber Kill Chain banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Cyber Kill Chain

**Path:** Stand-alone room (this is the newer medium room; the SOC Level 1 frameworks module has its own Kill Chain writeup)  
**Module Type:** Theory with a sorting exercise  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/cyberkillchain"><img src="https://cdn-images.tryhackme.com/room-icons/5f04259cf9bf5b57aed2c476-1748005316630" width="110" alt="Cyber Kill Chain room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/cyberkillchain"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

Lockheed Martin's seven-stage model (2011), with attacker examples and countermeasures for each stage. The defensive point:

> **Breaking any earlier link prevents the damage done in the last one.**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | The seven stages | ✔ |
| 2 | Reconnaissance | Gathering | ✔ |
| 3 | Weaponisation | Building | ✔ |
| 4 | Delivery | Sending | ✔ |
| 5 | Exploitation | Executing | ✔ |
| 6 | Installation | Persisting | ✔ |
| 7 | Command and Control | Communicating | ✔ |
| 8 | Actions on Objectives | Achieving | ✔ |
| 9 | Conclusion | Sorting challenge | ✔ |

---

# Key Concepts Covered (Module-Level)

- Passive and active reconnaissance
- Delivery methods
- Persistence and living off the land
- DNS tunnelling, DGA, Fast Flux
- Countermeasures per stage

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Recon")
        n1("Weaponisation")
        n2("Delivery")
        n3("Exploitation")
        n0 --> n1
        n1 --> n2
        n2 --> n3
    end
    subgraph r1[" "]
        direction LR
        n4("Installation")
        n5("C2")
        n6("Objectives")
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

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Cyber Kill Chain))
    Introduction
      The seven stages
    Reconnaissance
      Gathering
    Weaponisation
      Building
    Delivery
      Sending
    Exploitation
      Executing
    Installation
      Persisting
    Command and Control
      Communicating
    Actions on Objectives
      Achieving
    Conclusion
      Sorting challenge
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### Origin and Use

The idea comes from military kill chains and was applied to intrusions by Lockheed Martin. Its value is the sequence: if each step depends on the previous one, a defender has several places to interrupt, and knowing which step an alert belongs to says what has probably already happened and what comes next.

---

### Q1: How many phases?

7

---

## Task 2: Reconnaissance

### Key Learning

Passive: no direct contact (WHOIS, DNS, crawling, social media, Google dorking). Active: interaction (port and vulnerability scans, social engineering, visiting premises).

**Counter:** publish less, use WHOIS privacy, monitor traffic and service logs for scanning.

---

### What the Attacker Is Collecting

Contacts and dates from registration records, servers and addresses from DNS, content from crawling, people and habits from social media, exposed files through search engines, and, if they accept the noise, open ports, weaknesses and physical routines. Defence is partly publishing less and partly watching service logs, since active probing leaves entries.

---

### Q1: Using search engines to reveal sensitive files?

Google dorking

### Q2: Checking social media is what type of reconnaissance?

Passive reconnaissance

---

## Task 3: Weaponisation

### Key Learning

Tailor or adapt an exploit, often obfuscated or encrypted and wrapped in an Office or PDF file; exploit kits and macro documents are common.

**Counter:** user training (distrust encrypted attachments with the password in the email), remove unused software and plugins, restrict macros by Group Policy.

---

### From Knowledge to a Deliverable

The output of this stage is a file or exploit ready to send. Not every format can carry code, which is why macro-capable Office documents keep appearing. Controls here act before anything arrives: removing unused software and plugins, restricting macros to signed or trusted sources through Group Policy, and teaching people that an encrypted archive with the password in the same message is a warning sign.

---

### Q1: Technique that makes malicious code hard to analyse?

Obfuscation

### Q2: Built-in Office feature that makes malicious documents possible?

Macros

---

## Task 4: Delivery

### Key Learning

Phishing (including double extensions such as `invoice.pdf.exe`), spear phishing, malicious links with spoofed or shortened domains, file-sharing services, malvertising, smishing, social engineering and dropped USB media.

**Counter:** training, email and web filtering, WAF, monitoring, patching.

---

### Choosing a Route

Delivery methods follow from reconnaissance. A convincing context is the common factor, whether it is a sender who looks like a manager, a familiar file-sharing service, an advert on a trusted site or a physical disc described as a catalogue. Layering matters because each filter covers only some routes: mail filtering does nothing about a USB stick.

---

### Q1: Ads on legitimate sites redirecting to malicious pages?

Malvertising

### Q2: Phishing by text message?

Smishing

---

## Task 5: Exploitation

### Key Learning

Weak or default passwords, phished credentials, software vulnerabilities (including SQL injection and buffer overflows) and misconfiguration. A **zero-day** is exploited before the vendor knows.

**Counter:** password policy and MFA, patching, scanning, IPS, WAF.

---

### Three Ways In

Credentials (weak, default or phished), software flaws on clients or services, and misconfiguration. Some flaws need no login at all. MFA addresses the first, patching and scanning the second, and IPS or WAF can block known exploit traffic while a patch is pending.

---

### Q1: Exploit used before the vendor is aware?

Zero-day exploit

### Q2: Technology that blocks access even with valid credentials?

MFA

---

## Task 6: Installation

### Key Learning

The keyword is persistence: scheduled tasks, cron, startup scripts, services and daemons, backdoors, rootkits, LOLBins, and web shells.

**Counter:** analyse new processes with parent context, EDR, baseline audits, application allowlisting.

---

### Persistence by Platform

| Windows | Linux |
|---------|-------|
| Scheduled tasks | Cron jobs |
| Services | Daemons |
| Startup entries | Startup scripts and configuration |

Using built-in tools hides activity among legitimate administration, so judging a process needs its parent and surrounding actions, not just its name. Comparing against a secure baseline finds new accounts and services.

---

### Q1: Tactic for running OS commands through a browser?

Web shell

### Q2: Technique allowing only approved applications?

Allowlisting

---

## Task 7: Command and Control

### Key Learning

| Technique | Explanation |
|-----------|-------------|
| Common protocols (HTTP, HTTPS, DNS, SMTP) | Blend into normal traffic |
| DNS tunnelling | Data encoded in queries |
| Legitimate services | Social media, Dropbox, Google Docs |
| Domain Generation Algorithm | Thousands of candidate domains, a few registered (the room's task text calls it "Domain Registration Algorithms") |
| Fast Flux | Many rotating IPs behind one domain through compromised proxies |

**Counter:** IDS/IPS, DNS monitoring for long or high-volume queries, web filtering, TLS inspection, honeypots.

---

### Resilient Control

A single hard-coded domain is easy to take down, so operators use many generated candidates or rapidly rotating addresses behind proxies. This is why blocking one indicator often fails and why behaviour (long or very frequent DNS queries, regular connections to new domains) is the better detection.

---

### Q1: Hiding data in DNS queries?

DNS tunnelling

### Q2: Protocol to smuggle data as encrypted web traffic?

HTTPS

---

## Task 8: Actions on Objectives

### Key Learning

Destruction, ransomware, fraud, exfiltration, lateral movement, ICS manipulation.

**Counter:** DLP, tested backups, segmentation, least privilege, user activity monitoring, EDR.

---

### Matching Controls to Goals

| Goal | Control |
|------|---------|
| Destruction or ransom | Tested backups and recovery plan |
| Theft | DLP, least privilege |
| Spread | Segmentation |
| Fraud or odd access | User activity monitoring |

---

### Q1: Stealing sensitive files is called?

Data exfiltration

### Q2: Principle limiting access to sensitive systems?

Principle of least privilege

### Q3: Encrypting files and demanding payment?

Ransomware

---

## Task 9: Conclusion

**Key Learning:** To place an action, ask what the attacker is trying to achieve at that moment.

---

### The Sorting Method

Ask what the attacker is trying to achieve at that moment: learning, building, sending, executing, staying, communicating or finishing the job.

---

### Q1: Flag after the static site?

THM{CKC_NJHERDX327}

### Q2: Explore the next room

No answer needed.

---

# Tools / Technologies Introduced

- WAF, IDS/IPS, EDR, DLP, allowlisting

---

# Cheat Sheet

| Stage | Attacker goal | One control |
|-------|---------------|-------------|
| Recon | Learn | Reduce exposure |
| Weaponise | Build | Macro restrictions |
| Delivery | Send | Mail filtering |
| Exploitation | Execute | Patching, MFA |
| Installation | Persist | EDR, allowlisting |
| C2 | Control | DNS and egress monitoring |
| Actions | Achieve | Segmentation, backups |

---

# Reflection

The model fits intrusion-from-outside best; insiders and cloud identity attacks skip stages, which is where ATT&CK helps.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Tag alerts with a stage to judge how far an attack has progressed
> - Look backwards from any late-stage alert for the earlier links
