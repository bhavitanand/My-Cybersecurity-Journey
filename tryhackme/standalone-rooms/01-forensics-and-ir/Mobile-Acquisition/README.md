<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-01-forensics-and-ir-mobile-acquisition.svg" alt="Mobile Acquisition banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Mobile Acquisition

**Path:** Stand-alone room (Digital Forensics, mobile)  
**Module Type:** Theory with a simulated acquisition suite  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/mobileacquisition"><img src="https://cdn-images.tryhackme.com/room-icons/5de96d9ca744773ea7ef8c00-1746735905728" width="110" alt="Mobile Acquisition room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/mobileacquisition"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Phones hold some of the richest evidence and some of the strongest protections. The room covers what they contain, the manufacturer defences and legal debates around them, why attackers target them, the four acquisition levels and specialist techniques, and ends with a simulated iPhone capture.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Mobile devices in forensics | Evidence and entry point | ✔ |
| 3 | Challenges | Protections, law, malware | ✔ |
| 4 | APTs and mobile | Malicious apps, spyware | ✔ |
| 5 | Acquisition Techniques | Four levels | ✔ |
| 6 | Specialist Techniques | Jailbreak, boot, JTAG, cloud | ✔ |
| 7 | Practical | Case and capture | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Mobile artefacts
- Encryption, hardware key storage, secure boot, sandboxing
- Preserving access to unlocked devices
- Manual, logical, file system and physical acquisition
- Forensic soundness of invasive methods

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Locked phone")
    n1("Manual")
    n2("Logical")
    n3("File system")
    n4("Physical")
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

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Mobile Acquisition))
    Introduction
      Objectives
    Mobile devices in forensics
      Evidence and entry point
    Challenges
      Protections, law, malware
    APTs and mobile
      Malicious apps, spyware
    Acquisition Techniques
      Four levels
    Specialist Techniques
      Jailbreak, boot, JTAG, cloud
    Practical
      Case and capture
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Q1: Ready to get started

No answer needed.

---

## Task 2: Mobile Devices Within Digital Forensics

**Room Objective:**  
Understand their evidential and security value.

### Key Learning

- Artefacts: calls and chats, GPS, documents, photos, browsing, Wi-Fi history, app data
- Android held about 72% of the market at the time of writing
- In a 2013 South African case, step-count data was used against a defence claim
- A work phone that joins home and cafe networks is an entry point into the corporate environment

---

### Why a Phone Is Different Evidence

It travels with its owner, so location, Wi-Fi history and health data describe behaviour over time as well as files. The same richness helps an attacker learn routines and contacts, and a phone moving between home, public and office networks carries risk across boundaries a desktop never crosses.

---

### Q1: In which country was the famous example?

South Africa

### Q2: Term for a device that becomes an attacker's initial access?

Entry point

### Insight

> [!TIP]
> The data that builds an investigator's timeline builds an attacker's profile just as well.

---

## Task 3: Challenges With Mobile Device Forensics

**Room Objective:**  
Know what stands between you and the data.

### Key Learning

| Protection | Effect |
|------------|--------|
| Full-disk and file-based encryption | Data unreadable without authentication; different keys per file |
| Hardware-isolated keys | Very hard to extract |
| Secure boot | Only trusted manufacturer code loads |
| Sandboxing | Apps isolated from each other |
| Lockout wiping | Data erased after repeated wrong PINs |
| Remote wiping | Owner or attacker can erase from elsewhere |

Data availability depends on state, for example Before First Unlock. Legal pressure is live: Apple withdrew Advanced Data Protection in the UK rather than provide access. Mobile malware is hard to detect, EDR coverage lags and users are less wary on phones.

---

### Lock States

How much is readable depends on the device's state. Before First Unlock, after a reboot, most user data is still encrypted. After one unlock, much of it becomes accessible to the system until the next reboot. Some items demand authentication every time and some need none. This is why seizing an already unlocked phone is so valuable and why restarting it is costly.

### Detection Gaps

Analysts cannot inspect apps on a phone the way they can on a workstation, monitoring agents are less mature, users trust the device more, and older devices lack newer protections.

---

### Q1: Which protection stops untrusted code loading at boot?

Secure boot

### Q2: Are encryption keys stored in software or hardware?

Hardware

### Insight

> [!TIP]
> A phone that has not been unlocked since reboot exposes far less than one that has.

---

## Task 4: APTs Meet Mobile Devices

**Room Objective:**  
Recognise mobile threats.

### Key Learning

- Apps posing as utilities have passed store vetting, collecting contacts, call logs and clipboard, or overlaying other apps to steal credentials
- Pegasus: one-click and zero-click infection, reading messages and mail, tracking, recording, leaving little trace
- Banking trojans such as Anubis and Cerberus

---

### Motives

Mass malicious apps mostly harvest data and credentials to sell, sometimes overlaying other apps to capture logins. Targeted spyware is different: expensive, used against chosen people, designed to leave little trace.

---

### Q1: Which app store was found to have malicious applications?

Google Play

### Q2: Sophisticated malware using one-click and zero-click attacks?

Pegasus

### Insight

> [!TIP]
> Zero-click means user awareness training cannot be the only control; patching matters.

---

## Task 5: Acquisition Techniques

**Room Objective:**  
Choose the depth of extraction.

### Key Learning

Choice depends on device age, protections, locked state, tooling and whether deleted data is needed.

| Level | Method | Access | Notes |
|-------|--------|--------|-------|
| Manual | Browse the phone and photograph the screen | Minimal | Quick, but weak integrity and non-repudiation |
| Logical | OS backup and APIs | Partial | Safer for integrity |
| File system | Copy of the file system | Substantial | Needs privileged access |
| Physical | Bit-for-bit image | Full on unencrypted storage | Recovers deleted data; hard on modern devices |

Preserve access: keep an unlocked phone unlocked (disable auto-lock) and enable airplane mode to stop changes and remote wipe.

Tools: `idevicebackup2` (libimobiledevice) for iOS, ADB for Android, plus 3uTools and similar.

---

### Choosing a Level

Age and patch level, protections, whether it is locked, available tooling and whether deleted data is required all decide the method. Each step down the table gives more data and needs more privilege, with a greater chance of altering the device.

| Level | Main weakness |
|-------|---------------|
| Manual | Examiner interacts with the evidence; easy to challenge |
| Logical | Backups omit data types, including system files |
| File system | Needs privileged access, often via a vulnerability |
| Physical | Often blocked by encryption on modern devices |

---

### Q1: Which method to recover deleted data?

Physical

### Q2: Which method uses OS features to extract data?

Logical acquisition

### Q3: CLI utility for a full iPhone backup?

idevicebackup2

### Q4: CLI tool for Android backup (acronym)?

ADB

### Insight

> [!TIP]
> Airplane mode should be paired with checking that Wi-Fi and Bluetooth are actually off, or the device placed in a shielded bag.

### Common Struggles

> [!WARNING]
> - Letting the screen lock before changing the timeout

---

## Task 6: Specialist Acquisition Techniques

**Room Objective:**  
Know the heavier options and their cost.

### Key Learning

| Technique | Notes |
|-----------|-------|
| Cellebrite UFED, Oxygen | Restricted or commercial suites; Oxygen also pulls cloud data |
| Jailbreaking | Root access through a vulnerability; modifies the device, not forensically sound |
| Custom boot loading | Temporary OS; does not permanently alter; encryption and secure boot limit it |
| JTAG | Hardware-level extraction, now largely obsolete for modern phones |
| Brute force | Possible where wipe or lockout is not enforced; rate limits slow it |
| Cloud extraction | Legal requests to vendors for data and backups |

---

### Soundness Versus Access

Jailbreaking and custom boot both aim at low-level access, but only the temporary boot leaves the installed system as it was. Neither defeats hardware-held keys by itself. Cloud and vendor requests go around the device and are often more productive than attacking it, though they depend on legal authority.

---

### Q1: Technique that boots a temporary OS?

Custom boot loading

### Q2: Technique that exploits a vulnerability for root access?

Jailbreaking

---

## Task 7: Practical

**Room Objective:**  
Open a case at TryAnalyseMe, add an iPhone as evidence, acquire and export the report.

---

### Recording the Item

The exercise enters identifying details (IMEI, type, colour, operating system, investigator) before capture. That record is the start of the chain of custody for the device.

---

### Q1: Flag once the capture is complete?

THM{MOBILE_ACQUISITION}

> [!NOTE]
> **Explanation:** Evidence details (IMEI, type, colour, OS, investigator) were recorded before acquisition.

---

## Task 8: Conclusion

### Q1: Continue the module

No answer needed.

---

# Tools / Technologies Introduced

- libimobiledevice, ADB, Cellebrite UFED, Oxygen Forensic Suite

---

# Cheat Sheet

| On seizing a phone | Action |
|--------------------|--------|
| Unlocked | Keep it unlocked, disable auto-lock |
| Network | Airplane mode or shielding |
| Record | IMEI, model, OS, state, time |
| Acquire | Least invasive method that answers the question |

---

# Reflection

State at seizure decides what is possible, more than the tool does.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Include phones in incident scope and in MDM
> - Document legal authority before touching personal data
