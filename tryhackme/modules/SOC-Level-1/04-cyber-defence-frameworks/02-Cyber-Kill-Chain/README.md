# TryHackMe Room: Cyber Kill Chain

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Attack Frameworks)  
**Difficulty:** Beginner  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Learn the seven stages.

---

1. Reconnaissance
2. Weaponisation
3. Delivery
4. Exploitation
5. Installation
6. Command & Control
7. Actions on Objectives

---

### Q1: How many phases comprise the Cyber Kill Chain?

`7`

**Explanation:**  
From Reconnaissance through Actions on Objectives.

---

## Task 2: Reconnaissance

**Room Objective:**  
Understand how attackers research a target.

---

| Type | Examples |
|-----|---------|
| Passive (no noise) | WHOIS, DNS, website scraping, social media, Google Dorking |
| Active (interaction) | Port scans, vulnerability scans, social engineering, physical visits |

**Countermeasures:** limit public information, use WHOIS privacy, monitor traffic and service logs for scans.

---

### Q1: What is using search engines to reveal sensitive information called?

`Google Dorking`

**Explanation:**  
Advanced search operators expose files not meant to be found.

---

### Q2: What type of reconnaissance is checking social media pages?

`passive reconnaissance`

**Explanation:**  
The target's systems are never touched.

---

## Task 3: Weaponisation

**Room Objective:**  
Understand how a deliverable payload is built.

---

- Ready made, edited or custom exploits and exploit kits
- Hidden in Office or PDF files, often obfuscated or encrypted
- Office macros are a common carrier

**Countermeasures:** user training, remove unneeded software and plugins, disable macros or allow only signed ones through Group Policy.

---

### Q1: What technique makes malicious code hard to analyse and detect?

`Obfuscation`

**Explanation:**  
It hides what the code does.

---

### Q2: What built-in feature makes malicious MS Office documents possible?

`Macro`

**Explanation:**  
Macros run instructions when the document is opened.

---

## Task 4: Delivery

**Room Objective:**  
Know the routes a payload takes.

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

### Q1: What method uses adverts on legitimate websites to redirect users?

`Malvertising`

**Explanation:**  
Malicious advertising.

---

### Q2: What phishing attack sends text messages with malicious links?

`Smishing`

**Explanation:**  
SMS plus phishing.

---

## Task 5: Exploitation

**Room Objective:**  
Understand what gets abused.

---

- Weak or default passwords
- Software vulnerabilities (SQL injection, buffer overflow)
- Misconfigurations
- **Zero-day:** exploited before the vendor knows

**Countermeasures:** password policy and MFA, patching, vulnerability scanning, IPS, WAF.

---

### Q1: What exploit is used before the vendor knows of the vulnerability?

`Zero-day exploit`

**Explanation:**  
There has been no time to fix it.

---

### Q2: What stops an attacker even with valid login credentials?

`MFA`

**Explanation:**  
A second factor is still required.

---

## Task 6: Installation

**Room Objective:**  
Understand persistence.

---

- Scheduled tasks, cron jobs, startup scripts
- New services or daemons
- Backdoors, rootkits, **LOLBins**
- **Web shell:** runs OS commands through a web interface

**Countermeasures:** monitor new processes and services with parent context, EDR, baseline audits, application allowlisting.

---

### Q1: What allows running OS commands through a web browser interface?

`web shell`

**Explanation:**  
A small script on the compromised server.

---

### Q2: What prevents unauthorised software by allowing only approved applications?

`allowlisting`

**Explanation:**  
Anything not on the list does not run.

---

## Task 7: Command and Control (C2)

**Room Objective:**  
Understand covert communication and its resilience.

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

### Q1: What hides data within DNS queries?

`DNS tunnelling`

**Explanation:**  
DNS is usually allowed out of a network.

---

### Q2: What protocol smuggles data as encrypted web traffic?

`HTTPS`

**Explanation:**  
It looks like normal browsing.

---

### Insight

> Long or very frequent DNS queries deserve a second look

---

## Task 8: Actions on Objectives

**Room Objective:**  
Understand what the attacker was after.

---

Goals include destruction, ransomware, fraud, data theft, lateral movement and tampering with industrial control systems.

**Countermeasures:** DLP, backups and recovery plans, segmentation, least privilege, user activity monitoring, EDR.

---

### Q1: What is stealing sensitive files from a network called?

`Data Exfiltration`

**Explanation:**  
Data leaving without permission.

---

### Q2: What principle limits who can access sensitive systems and data?

`principle of least privilege`

**Explanation:**  
Less access means less damage.

---

### Q3: What attack encrypts files and demands payment?

`Ransomware`

**Explanation:**  
Payment is asked for the decryption key.

---

## Task 9: Conclusion

Final sorting exercise: for each action, ask what the attacker is trying to achieve at that moment.

---

### Q1: What is the flag after completing the static site?

`THM{CKC_NJHERDX327}`

**Explanation:**  
Awarded when every action sat in the right stage.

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

- Tag each alert with a stage to judge urgency
- Seeing a late stage means looking back for the earlier ones
