<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-04-cyber-defence-frameworks-02-cyber-kill-chain.svg" alt="Cyber Kill Chain banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Cyber Kill Chain

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Attack Frameworks)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/cyberkillchainzmt"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735573085552" width="110" alt="Cyber Kill Chain room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/cyberkillchainzmt"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers the **Cyber Kill Chain**, introduced by Lockheed Martin in 2011, which splits an attack into seven stages.

It covers:

- Each of the seven stages
- Attacker examples per stage
- Countermeasures per stage

> Break **any link** and the attack is interrupted

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Seven stages | ✔ |
| 2 | Reconnaissance | Information gathering | ✔ |
| 3 | Weaponisation | Building the payload | ✔ |
| 4 | Delivery | Getting it to the target | ✔ |
| 5 | Exploitation | Triggering the weakness | ✔ |
| 6 | Installation | Persistence | ✔ |
| 7 | Command & Control | Remote control | ✔ |
| 8 | Actions on Objectives | The goal | ✔ |
| 9 | Conclusion | Sorting exercise | ✔ |

---

# Key Concepts Covered

- Passive vs active reconnaissance
- Macros, obfuscation, exploit kits
- Phishing variants
- Persistence and LOLBins
- C2 resilience: DGA, Fast Flux, DNS tunnelling

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Recon")
        n1("Weaponise")
        n2("Deliver")
        n3("Exploit")
        n0 --> n1
        n1 --> n2
        n2 --> n3
    end
    subgraph r1[" "]
        direction LR
        n4("Install")
        n5("C2")
        n6("Actions on objectives")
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
      Seven stages
    Reconnaissance
      Information gathering
    Weaponisation
      Building the payload
    Delivery
      Getting it to the target
    Exploitation
      Triggering the weakness
    Installation
      Persistence
    Command & Control
      Remote control
    Actions on Objectives
      The goal
    Conclusion
      Sorting exercise
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Learn the seven stages.

---

### Key Learning

- Lockheed Martin's model of an intrusion in **seven stages**
- Breaking any stage can stop the attack
- Gives a shared way to say how far an attacker got

---

1. Reconnaissance
2. Weaponisation
3. Delivery
4. Exploitation
5. Installation
6. Command & Control
7. Actions on Objectives

---

The term comes from military use. Applied to cyber security it turns an incident into a sequence, so I can ask two things for every alert: which stage is this, and what must have happened before it. My earlier module on the layer above these frameworks is [Pyramid Of Pain](../01-Pyramid-Of-Pain).

---

### Q1: How many phases comprise the Cyber Kill Chain?

`7`

> [!NOTE]
> **Explanation:**  
> From Reconnaissance through Actions on Objectives.

---

### Insight

> [!TIP]
> An alert late in the chain means earlier stages already succeeded

---

### Common Struggles

> [!WARNING]
> - Treating the stages as a list to memorise and not as a story

---

## Task 2: Reconnaissance

**Room Objective:**  
Understand how attackers research a target.

---

### Key Learning

- **Passive** recon leaves no trace on the target, **active** recon does
- Public information shapes the later lure
- Only active recon shows up in my logs

---

| Type | Examples |
|-----|---------|
| Passive (no noise) | WHOIS, DNS, website scraping, social media, Google Dorking |
| Active (interaction) | Port scans, vulnerability scans, social engineering, physical visits |

**Countermeasures:** limit public information, use WHOIS privacy, monitor traffic and service logs for scans.

---

Names, roles, email formats and technologies gathered here make a later phishing mail believable. Because passive research is invisible, the practical defence is limiting what is published and watching for the active part, such as scans.

---

### Q1: What is using search engines to reveal sensitive information called?

`Google Dorking`

> [!NOTE]
> **Explanation:**  
> Advanced search operators expose files not meant to be found.

---

### Q2: What type of reconnaissance is checking social media pages?

`passive reconnaissance`

> [!NOTE]
> **Explanation:**  
> The target's systems are never touched.

---

### Insight

> [!TIP]
> What the company publishes is part of its attack surface

---

### Common Struggles

> [!WARNING]
> - Expecting to detect passive reconnaissance

---

## Task 3: Weaponisation

**Room Objective:**  
Understand how a deliverable payload is built.

---

### Key Learning

- The attacker pairs an **exploit** with a **payload**
- It happens on their side, so I rarely see it directly
- Macros and obfuscation are common choices

---

- Ready made, edited or custom exploits and exploit kits
- Hidden in Office or PDF files, often obfuscated or encrypted
- Office macros are a common carrier

**Countermeasures:** user training, remove unneeded software and plugins, disable macros or allow only signed ones through Group Policy.

---

This stage turns research into something deliverable. Defence here is mostly preparation: removing the features the payload will need, such as unrestricted macros, so the weapon fails when it arrives.

---

### Q1: What technique makes malicious code hard to analyse and detect?

`Obfuscation`

> [!NOTE]
> **Explanation:**  
> It hides what the code does.

---

### Q2: What built-in feature makes malicious MS Office documents possible?

`Macro`

> [!NOTE]
> **Explanation:**  
> Macros run instructions when the document is opened.

---

### Insight

> [!TIP]
> I cannot watch the weapon being built, but I can remove what it relies on

---

### Common Struggles

> [!WARNING]
> - Confusing weaponisation with delivery

---

## Task 4: Delivery

**Room Objective:**  
Know the routes a payload takes.

---

### Key Learning

- Delivery is **how the payload reaches the target**
- Email is the usual route, but far from the only one
- This is one of the best places to block

---

| Method | Note |
|-------|-----|
| Phishing | Attachments or links, e.g. `invoice.pdf.exe` |
| Spear phishing | Targeted, spoofing a trusted sender |
| Malicious links | Domain spoofing, URL shorteners |
| File sharing | Abuses trust in the provider |
| Malvertising | Adverts that redirect |
| Smishing | SMS phishing |
| Social engineering | Persuading the user to run it |
| Physical | USB drives, discs |

**Countermeasures:** awareness training, email and web filtering, WAF, network monitoring, patching.

---

It is the first stage where the attacker has to touch something I control, so mail gateways, web filters and user reporting all get a chance. A user who reports a message here prevents every later stage.

---

### Q1: What method uses adverts on legitimate websites to redirect users?

`Malvertising`

> [!NOTE]
> **Explanation:**  
> Malicious advertising.

---

### Q2: What phishing attack sends text messages with malicious links?

`Smishing`

> [!NOTE]
> **Explanation:**  
> SMS plus phishing.

---

### Insight

> [!TIP]
> Stopping delivery is cheaper than cleaning up installation

---

### Common Struggles

> [!WARNING]
> - Only thinking about email and forgetting USB and SMS

---

## Task 5: Exploitation

**Room Objective:**  
Understand what gets abused.

---

### Key Learning

- Exploitation is the moment **code runs or access is gained**
- It can abuse software, configuration or weak passwords
- Patching and MFA close most of the easy routes

---

- Weak or default passwords
- Software vulnerabilities (SQL injection, buffer overflow)
- Misconfigurations
- **Zero-day:** exploited before the vendor knows

**Countermeasures:** password policy and MFA, patching, vulnerability scanning, IPS, WAF.

---

Not every exploitation needs a software flaw. A reused password with no second factor gets the attacker in without any exploit code, which is why identity controls belong at this stage next to patching.

---

### Q1: What exploit is used before the vendor knows of the vulnerability?

`Zero-day exploit`

> [!NOTE]
> **Explanation:**  
> There has been no time to fix it.

---

### Q2: What stops an attacker even with valid login credentials?

`MFA`

> [!NOTE]
> **Explanation:**  
> A second factor is still required.

---

### Insight

> [!TIP]
> Logging in with a stolen password is still exploitation

---

### Common Struggles

> [!WARNING]
> - Thinking only of zero-days

---

## Task 6: Installation

**Room Objective:**  
Understand persistence.

---

### Key Learning

- Installation is about **staying**: persistence
- Services, scheduled tasks, startup entries, web shells
- LOLBins hide it among normal tools

---

- Scheduled tasks, cron jobs, startup scripts
- New services or daemons
- Backdoors, rootkits, **LOLBins**
- **Web shell:** runs OS commands through a web interface

**Countermeasures:** monitor new processes and services with parent context, EDR, baseline audits, application allowlisting.

---

Without persistence a reboot or a closed session can end the attack, so the attacker plants a way back. These changes are fairly rare on a healthy host, which makes new services and tasks good things to monitor with their parent process. [Windows Threat Detection 3](../../09-windows-security-monitoring/04-Windows-Threat-Detection-3) shows the event IDs.

---

### Q1: What allows running OS commands through a web browser interface?

`web shell`

> [!NOTE]
> **Explanation:**  
> A small script on the compromised server.

---

### Q2: What prevents unauthorised software by allowing only approved applications?

`allowlisting`

> [!NOTE]
> **Explanation:**  
> Anything not on the list does not run.

---

### Insight

> [!TIP]
> New autostart entries deserve an explanation

---

### Common Struggles

> [!WARNING]
> - Removing the malware but leaving the persistence

---

## Task 7: Command and Control (C2)

**Room Objective:**  
Understand covert communication and its resilience.

---

### Key Learning

- **C2** is the channel for sending commands
- It hides in protocols that are normally allowed
- DGA and Fast Flux make blocking harder

---

| Technique | Description |
|----------|------------|
| Common protocols | HTTP, HTTPS, DNS, SMTP to blend in |
| DNS tunnelling | Data encoded in DNS requests |
| Public services | Social media or cloud storage |
| DGA | Generates many domains, registers a few |
| Fast Flux | One domain, constantly changing IPs |

**Countermeasures:** firewall/IDS/IPS monitoring, DNS analysis, web filtering, encrypted traffic inspection, honeypots.

---

The infected host usually connects outwards, since inbound connections are normally blocked. That means outbound monitoring matters: regular beaconing, new domains and unusual DNS volume are the signals.

---

### Q1: What hides data within DNS queries?

`DNS tunnelling`

> [!NOTE]
> **Explanation:**  
> DNS is usually allowed out of a network.

---

### Q2: What protocol smuggles data as encrypted web traffic?

`HTTPS`

> [!NOTE]
> **Explanation:**  
> It looks like normal browsing.

---

### Insight

> [!TIP]
> Long or very frequent DNS queries deserve a second look

---

### Common Struggles

> [!WARNING]
> - Only watching inbound traffic

---

## Task 8: Actions on Objectives

**Room Objective:**  
Understand what the attacker was after.

---

### Key Learning

- The final stage is the **actual goal**
- Theft, encryption, destruction or fraud
- DLP, backups, segmentation and least privilege limit damage

---

Goals include destruction, ransomware, fraud, data theft, lateral movement and tampering with industrial control systems.

**Countermeasures:** DLP, backups and recovery plans, segmentation, least privilege, user activity monitoring, EDR.

---

By now several defences have failed, so the aim changes from prevention to containment. How much the attacker can reach was decided long before, by permissions and network design.

---

### Q1: What is stealing sensitive files from a network called?

`Data Exfiltration`

> [!NOTE]
> **Explanation:**  
> Data leaving without permission.

---

### Q2: What principle limits who can access sensitive systems and data?

`principle of least privilege`

> [!NOTE]
> **Explanation:**  
> Less access means less damage.

---

### Q3: What attack encrypts files and demands payment?

`Ransomware`

> [!NOTE]
> **Explanation:**  
> Payment is asked for the decryption key.

---

### Insight

> [!TIP]
> Least privilege decides how bad the last stage can be

---

### Common Struggles

> [!WARNING]
> - Assuming ransomware is the first thing that happened

---

## Task 9: Conclusion

### Key Learning

- Place an action by **what the attacker is trying to achieve** with it
- The chain is linear, which is also its limit

---

Final sorting exercise: for each action, ask what the attacker is trying to achieve at that moment.

---

The model is simple and good for explaining incidents, but it centres on getting in and says less about movement inside a network. The next room, Unified Kill Chain, addresses that.

---

### Q1: What is the flag after completing the static site?

`THM{CKC_NJHERDX327}`

> [!NOTE]
> **Explanation:**  
> Awarded when every action sat in the right stage.

---

### Insight

> [!TIP]
> Same tool, different stage, depending on the intent

---

### Common Struggles

> [!WARNING]
> - Placing actions by tool name

---

# Questions From the Original Room Version

## Task 2

### Q1: Web collection of open-source intelligence tools?

`OSINT Framework`

> [!NOTE]
> **Explanation:**  
> OSINT Framework indexes tools by task.

### Q2: Term for gathering email addresses in reconnaissance?

`email harvesting`

> [!NOTE]
> **Explanation:**  
> Addresses feed later phishing.

## Task 4

### Q1: Attack that infects a site the target group visits?

`Watering hole attack`

> [!NOTE]
> **Explanation:**  
> A watering hole.

## Task 6

### Q1: Technique that alters file time attributes?

`Timestomping`

> [!NOTE]
> **Explanation:**  
> Timestomping hides new or changed files.

## Task 7

### Q1: C2 that uses regular DNS requests?

`DNS Tunneling`

> [!NOTE]
> **Explanation:**  
> DNS tunnelling.

## Task 8

### Q1: Windows technology for snapshots and backups?

`Shadow Copy`

> [!NOTE]
> **Explanation:**  
> Attackers often delete Shadow Copies.

## Task 9

### Q1: Flag from the static site?

`THM{7HR347_1N73L_12_4w35om3}`

> [!NOTE]
> **Explanation:**  
> Awarded on completing the chain.

---

# Tools / Technologies Introduced

- WHOIS, DNS lookups
- IPS, WAF, EDR, DLP
- Honeypots

---

# Kill Chain Cheat Sheet

| Stage | Defensive move |
|------|---------------|
| Reconnaissance | Reduce exposure, detect scans |
| Weaponisation | Restrict macros |
| Delivery | Filter mail and web |
| Exploitation | Patch, MFA |
| Installation | EDR, allowlisting |
| C2 | Monitor DNS and web traffic |
| Actions | DLP, segmentation, backups |

---

# Reflection

The most damage happens at the end, so every earlier stage is a chance to stop it.

> **Earlier detection, smaller incident**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Tag each alert with a stage to judge urgency
> - Seeing a late stage means looking back for the earlier ones
