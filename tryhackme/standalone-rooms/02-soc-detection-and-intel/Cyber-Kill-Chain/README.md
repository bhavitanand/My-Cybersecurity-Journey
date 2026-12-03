# TryHackMe Room: Cyber Kill Chain

**Path:** Stand-alone room (this is the newer medium room; the SOC Level 1 frameworks module has its own Kill Chain writeup)  
**Module Type:** Theory with a sorting exercise  
**Difficulty:** Medium  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Q1: How many phases?

7

---

## Task 2: Reconnaissance

### Key Learning

Passive: no direct contact (WHOIS, DNS, crawling, social media, Google dorking). Active: interaction (port and vulnerability scans, social engineering, visiting premises).

**Counter:** publish less, use WHOIS privacy, monitor traffic and service logs for scanning.

### Q1: Using search engines to reveal sensitive files?

Google dorking

### Q2: Checking social media is what type of reconnaissance?

Passive reconnaissance

---

## Task 3: Weaponisation

### Key Learning

Tailor or adapt an exploit, often obfuscated or encrypted and wrapped in an Office or PDF file; exploit kits and macro documents are common.

**Counter:** user training (distrust encrypted attachments with the password in the email), remove unused software and plugins, restrict macros by Group Policy.

### Q1: Technique that makes malicious code hard to analyse?

Obfuscation

### Q2: Built-in Office feature that makes malicious documents possible?

Macros

---

## Task 4: Delivery

### Key Learning

Phishing (including double extensions such as `invoice.pdf.exe`), spear phishing, malicious links with spoofed or shortened domains, file-sharing services, malvertising, smishing, social engineering and dropped USB media.

**Counter:** training, email and web filtering, WAF, monitoring, patching.

### Q1: Ads on legitimate sites redirecting to malicious pages?

Malvertising

### Q2: Phishing by text message?

Smishing

---

## Task 5: Exploitation

### Key Learning

Weak or default passwords, phished credentials, software vulnerabilities (including SQL injection and buffer overflows) and misconfiguration. A **zero-day** is exploited before the vendor knows.

**Counter:** password policy and MFA, patching, scanning, IPS, WAF.

### Q1: Exploit used before the vendor is aware?

Zero-day exploit

### Q2: Technology that blocks access even with valid credentials?

MFA

---

## Task 6: Installation

### Key Learning

The keyword is persistence: scheduled tasks, cron, startup scripts, services and daemons, backdoors, rootkits, LOLBins, and web shells.

**Counter:** analyse new processes with parent context, EDR, baseline audits, application allowlisting.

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

### Q1: Hiding data in DNS queries?

DNS tunnelling

### Q2: Protocol to smuggle data as encrypted web traffic?

HTTPS

---

## Task 8: Actions on Objectives

### Key Learning

Destruction, ransomware, fraud, exfiltration, lateral movement, ICS manipulation.

**Counter:** DLP, tested backups, segmentation, least privilege, user activity monitoring, EDR.

### Q1: Stealing sensitive files is called?

Data exfiltration

### Q2: Principle limiting access to sensitive systems?

Principle of least privilege

### Q3: Encrypting files and demanding payment?

Ransomware

---

## Task 9: Conclusion

**Key Learning:** To place an action, ask what the attacker is trying to achieve at that moment.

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

- Tag alerts with a stage to judge how far an attack has progressed
- Look backwards from any late-stage alert for the earlier links
