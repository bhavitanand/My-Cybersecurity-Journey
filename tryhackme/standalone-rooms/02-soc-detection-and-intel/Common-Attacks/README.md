<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-02-soc-detection-and-intel-common-attacks.svg" alt="Common Attacks banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Common Attacks

**Path:** Stand-alone room (Security awareness)  
**Module Type:** Theory with interactive exercises  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/commonattacks"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735573649376" width="110" alt="Common Attacks room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/commonattacks"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

The attacks ordinary users meet (social engineering, phishing, malware, password attacks, hostile public networks) paired with the habits that stop them (MFA, password managers, VPN and TLS awareness, backups, patching).

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Scope | ✔ |
| 2 | Social Engineering | Attacking people | ✔ |
| 3 | Phishing | Types and tells | ✔ |
| 4 | Malware and Ransomware | Delivery and response | ✔ |
| 5 | Passwords | Strength, hashing, attacks | ✔ |
| 6 | MFA and Managers | Stronger authentication | ✔ |
| 7 | Public Networks | MITM, VPN, TLS | ✔ |
| 8 | Backups | 3-2-1 | ✔ |
| 9 | Updates and Patches | EternalBlue | ✔ |
| 10 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Human-targeted attacks
- General, spear and whaling phishing
- Ransomware behaviour
- Hashing and credential stuffing
- Authentication factors
- Backup and patch discipline

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Lure")
    n1("Credential theft")
    n2("Ransomware")
    n3("Stuffing and reuse")
    n4("MFA stops it")
    n0 --> n1
    n0 --> n2
    n1 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c2
    class n3 c3
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Common Attacks))
    Introduction
      Scope
    Social Engineering
      Attacking people
    Phishing
      Types and tells
    Malware and Ransomware
      Delivery and response
    Passwords
      Strength, hashing, attacks
    MFA and Managers
      Stronger authentication
    Public Networks
      MITM, VPN, TLS
    Backups
      3-2-1
    Updates and Patches
      EternalBlue
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Q1: Let's get started

No answer needed.

---

## Task 2: Social Engineering

**Room Objective:**  
Understand attacks whose target is a person.

### Key Learning

Attackers often chain small facts: public social media details unlock information from a provider, which unlocks more, up to a bank account. It includes phone pretexts and planted USB devices or charging cables. Stuxnet reached an isolated nuclear facility because someone plugged in a planted drive.

**Defences:** strong or deliberately false security answers stored safely, never use unknown media, verify callers through a known channel. Legitimate staff do not ask for your password.

---

### The Snowball Effect

Social engineering is rarely a single trick. Each small success supplies the proof needed for the next request, so information that seems harmless on its own (a pet's name, a provider, a billing detail) can end in account takeover. Often the person manipulated is not even the victim but someone who can act on their account, which is why providers' verification habits matter as much as your own.

### Why Stuxnet Is in This Room

The target network was cut off from the internet, so network defences were not the weak point. The bridge was a person carrying a USB drive inside. Because the worm also replicated, it later spread far beyond its intended target.

---

### Q1: Read and watch

No answer needed.

### Q2: Original target of Stuxnet?

The Iranian nuclear programme

---

## Task 3: Phishing

**Room Objective:**  
Recognise malicious messages.

### Key Learning

| Type | Target |
|------|--------|
| General | Anyone, mass volume, often sloppy |
| Spear phishing | A person or group, better crafted |
| Whaling | Executives, very polished |

SMS phishing is smishing and voice is vishing. Messages create urgency and push a link to a cloned page.

**Tells:** generic greeting, errors, look-alike domains (the real 2021 case `royalmai1.co.uk`), link text that differs from the real destination on hover, free-mail sender addresses.

**Defences:** report and delete, no unexpected attachments, navigate to sites yourself, keep software current, limit public contact details. If caught, change passwords and tell IT.

---

### Anatomy of a Phishing Campaign

A message is sent, some recipients open it and follow the link, they enter details into a copy of a familiar page, the page stores or forwards them, and the attacker logs in to the real service. A common refinement redirects the victim to the genuine site afterwards so nothing seems wrong. Cloning a page takes little skill, which is why appearance is no evidence of legitimacy.

---

### Q1: Click View Site

No answer needed.

### Q2: Flag for identifying all messages?

THM{I_CAUGHT_ALL_THE_PHISH}

---

## Task 4: Malware and Ransomware

**Room Objective:**  
Understand infection and first response.

### Key Learning

Malware steals, damages or runs commands, often connecting to command and control. Ransomware encrypts as much as possible and demands cryptocurrency, often spreading through known vulnerabilities. Delivery includes macro documents ("Enable Content"), executables, scripts and HTA files, and exploitation of public servers.

**If infected:** do not pay; contain by disconnecting; contact authorities; **do not power off**, which can destroy chances of recovering keys.

---

### Command and Control in Everyday Malware

Once running, much malware connects back to a server and waits for instructions, with functions such as keylogging built in. Ransomware adds scale: it aims to reach as many systems as possible and make as much data unreadable as possible with a key only the attacker holds. Delivery is mostly persuasion (a document that asks you to enable content) or exploitation of an exposed server.

---

### Q1: Currency WannaCry demanded?

Bitcoin

---

## Task 5: Passwords and Authentication

**Room Objective:**  
Judge password strength and storage.

### Key Learning

Length beats complexity; random is best; name-year-symbol patterns are weak; reuse is as dangerous as weakness. Services should **hash** passwords (one-way), not store them plain or reversibly encrypted, as in Adobe's 2013 breach.

| Attack | Where |
|--------|-------|
| Offline cracking (brute force, wordlist, hybrid) | On the attacker's machine against stolen hashes |
| Online brute force | Against the live service |
| Credential stuffing | Known pairs reused elsewhere |

Have I Been Pwned gives early warning.

---

### Why Hashing and Not Encryption

At login the service hashes what you typed and compares. It never needs the original, so there is no key whose theft would reveal every password. A leaked database then forces an attacker to guess candidates, and length is what makes that expensive. If the plaintext or a weak hash leaks, the pair gets tried against other services.

---

### Q1-Q2: Deploy the cracker and load the wordlist

No answer needed.

### Q3: What password did the cracker find?

TryHackMe123!

### Q4: Reflect on the demonstration

No answer needed.

### Insight

> [!TIP]
> That password meets typical complexity rules and still fell instantly because it was guessable.

---

## Task 6: MFA and Password Managers

**Room Objective:**  
Strengthen authentication.

### Key Learning

Factors: something you have, know and are. SMS codes can be redirected, so use an authenticator app that generates TOTP offline. Managers store unique random passwords in an encrypted vault behind one strong master password (1Password, LastPass, KeePass, Bitwarden).

---

### Factors and Their Weaknesses

Smart cards, hardware keys and TOTP are things you have; passwords are things you know; fingerprints and iris scans are things you are. Two weaker factors still force an attacker to do two different jobs. A password manager moves the risk to one place, so the master password and MFA on the manager deserve the most care.

---

### Q1: SMS or App for TOTP?

App

---

## Task 7: Public Network Safety

**Room Objective:**  
Reduce risk on untrusted Wi-Fi.

### Key Learning

A rogue access point enables man-in-the-middle capture, and any network member can see your device. Prefer a hotspot or use a reputable VPN. HTTPS uses TLS. **A padlock means the connection is encrypted, not that the site is honest.** Do not proceed past certificate errors.

---

### What a VPN Does and Does Not Do

It encrypts traffic between you and the provider, so a hostile local network sees little. It also means trusting the provider instead, which is why the room warns about free services. It does not make a malicious website safe.

---

### Q1-Q2: Interactive demonstration

No answer needed.

---

## Task 8: Backups

### Key Learning

**3-2-1:** three copies, two media, one off-site, taken often enough to matter.

---

### Backups as Ransomware Insurance

Frequency should follow how much work you can afford to lose: a business handling sensitive data may back up several times a day, a home user weekly.

---

### Q1: Minimum number of up-to-date copies?

3

### Q2: Minimum stored elsewhere?

1

### Insight

> [!TIP]
> For ransomware, at least one copy also needs to be offline or immutable, and restores need testing.

---

## Task 9: Updates and Patches

### Key Learning

EternalBlue, leaked in April 2017, gave remote full control of Windows; MS17-010 fixed it, yet WannaCry used it months later against unpatched systems. End-of-life software must be replaced or isolated. Antivirus signatures must update.

---

### End of Life and Signatures

Software that no longer receives fixes accumulates known holes, so it should be replaced or isolated. Signature-based antivirus is only as current as its database, though it has other detection methods too.

---

### Q1: Optionally complete Blue

No answer needed.

---

## Task 10: Conclusion

### Q1: Completed

No answer needed.

---

# Tools / Technologies Introduced

- Have I Been Pwned, authenticator apps, password managers, VPNs

---

# Cheat Sheet

| Threat | Main defence |
|--------|--------------|
| Phishing | Verify before clicking |
| Credential stuffing | Unique passwords and MFA |
| Ransomware | Patching and backups |
| Rogue Wi-Fi | VPN or hotspot |

---

# Reflection

Most defences here are cheap; consistency is the hard part.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Watch for one source trying many accounts
> - Treat macro and script attachments as high risk
> - Isolate, keep powered, collect memory
