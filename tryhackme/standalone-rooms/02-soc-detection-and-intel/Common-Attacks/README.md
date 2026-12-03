# TryHackMe Room: Common Attacks

**Path:** Stand-alone room (Security awareness)  
**Module Type:** Theory with interactive exercises  
**Difficulty:** Easy  
**Status:** Completed  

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

### Q1-Q2: Deploy the cracker and load the wordlist

No answer needed.

### Q3: What password did the cracker find?

TryHackMe123!

### Q4: Reflect on the demonstration

No answer needed.

### Insight

That password meets typical complexity rules and still fell instantly because it was guessable.

---

## Task 6: MFA and Password Managers

**Room Objective:**  
Strengthen authentication.

### Key Learning

Factors: something you have, know and are. SMS codes can be redirected, so use an authenticator app that generates TOTP offline. Managers store unique random passwords in an encrypted vault behind one strong master password (1Password, LastPass, KeePass, Bitwarden).

### Q1: SMS or App for TOTP?

App

---

## Task 7: Public Network Safety

**Room Objective:**  
Reduce risk on untrusted Wi-Fi.

### Key Learning

A rogue access point enables man-in-the-middle capture, and any network member can see your device. Prefer a hotspot or use a reputable VPN. HTTPS uses TLS. **A padlock means the connection is encrypted, not that the site is honest.** Do not proceed past certificate errors.

### Q1-Q2: Interactive demonstration

No answer needed.

---

## Task 8: Backups

### Key Learning

**3-2-1:** three copies, two media, one off-site, taken often enough to matter.

### Q1: Minimum number of up-to-date copies?

3

### Q2: Minimum stored elsewhere?

1

### Insight

For ransomware, at least one copy also needs to be offline or immutable, and restores need testing.

---

## Task 9: Updates and Patches

### Key Learning

EternalBlue, leaked in April 2017, gave remote full control of Windows; MS17-010 fixed it, yet WannaCry used it months later against unpatched systems. End-of-life software must be replaced or isolated. Antivirus signatures must update.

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

- Watch for one source trying many accounts
- Treat macro and script attachments as high risk
- Isolate, keep powered, collect memory
