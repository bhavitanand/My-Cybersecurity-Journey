<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-01-forensics-and-ir-intro-to-cold-system-forensics.svg" alt="Intro to Cold System Forensics banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Intro to Cold System Forensics

**Path:** Stand-alone room (Digital Forensics, disk image analysis)  
**Module Type:** Theory with a static-site exercise  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introtocoldsystemforensics"><img src="https://cdn-images.tryhackme.com/room-icons/5fc2847e1bbebc03aa89fbf2-1720706060187" width="110" alt="Intro to Cold System Forensics room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/introtocoldsystemforensics"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Cold system forensics examines machines that are dormant or powered off. The room compares it with live forensics, explains when each fits, and covers order of volatility, imaging, write blocking, secure storage, chain of custody and the main imaging and analysis tools.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Challenges and Opportunities | Cold versus live | ✔ |
| 3 | Acquisition and Preservation | Volatility, imaging, custody | ✔ |
| 4 | Tools and Techniques | Imaging and analysis tooling | ✔ |
| 5 | Practical | Swiftspend Finance exercises | ✔ |
| 6 | Conclusion | Next rooms | ✔ |

---

# Key Concepts Covered (Module-Level)

- Cold boot attacks and why they started the field
- Trade-offs between cold and live analysis
- Order of volatility
- Disk imaging, write blockers, hashing
- Chain of custody
- Analysis workflow and file carving

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Power on")
    n1("Live: capture memory")
    n2("Power off")
    n3("Cold: image disk")
    n4("Analysis")
    n0 --> n1
    n2 --> n3
    n1 --> n4
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c0
    class n3 c2
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Intro to Cold System Forensics))
    Introduction
      Objectives
    Challenges and Opportunities
      Cold versus live
    Acquisition and Preservation
      Volatility, imaging, custody
    Tools and Techniques
      Imaging and analysis tooling
    Practical
      Swiftspend Finance exercises
    Conclusion
      Next rooms
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Q1: Ready to embark

No answer needed.

---

## Task 2: Challenges and Opportunities

**Room Objective:**  
Choose between cold and live forensics.

### Key Learning

RAM keeps data briefly after power-off, longer when cold. Attackers exploited this with **cold boot attacks** to read keys and passwords, and research into preserving that memory started the discipline, which now covers the whole dormant system.

| Aspect | Cold | Live |
|--------|------|------|
| System state | Powered off | Running |
| Risk to integrity | Minimal | High |
| Capture | Whole drives | Active data |
| Volatile memory | Not available | Available |
| Speed | Slow | Fast triage |
| Legal suitability | Strong | Weaker |
| Encrypted data | May be lost | Accessible while running |

Suited to: evidence that must not change, full examinations such as fraud cases, deleted file recovery, legal proceedings, unstable legacy systems, and VM snapshots. A critical production server is usually triaged live first and cloned for cold analysis.

---

### From Memory Attacks to Whole Systems

The cold boot idea is that RAM does not empty the instant power is lost, and cooling slows the decay. An attacker with physical access could reboot into their own tooling and read keys. Research into capturing that memory grew into a discipline covering drives, peripherals, hardware configuration and residual data.

### Matching the Scenario to the Method

| Scenario | Why cold analysis |
|----------|-------------------|
| Fraud investigation | Everything, including deleted files, is needed |
| Intellectual property theft | Must show collection changed nothing |
| Legacy or industrial system | Live tools may not run or may destabilise it |
| Cloud or virtual machine | A snapshot can be examined while service continues |
| Critical server | Often live response first, then a cloned disk |

The disadvantage to weigh is access: a running system has encrypted files open, and powering it off or having passwords reset can lose that.

---

### Q1: Under which two states is cold system forensics mainly applied?

Dormant or powered-off

### Q2: Which attack provided the research basis?

Cold boot attack

### Insight

> [!TIP]
> Cold analysis buys integrity at the price of volatile data and uptime.

### Common Struggles

> [!WARNING]
> - Pulling the plug on an encrypted system without capturing keys

---

## Task 3: Data Acquisition and Preservation

**Room Objective:**  
Collect in the right order and protect what is collected.

### Key Learning

Most to least volatile:

1. CPU registers and cache
2. Routing table, ARP cache, process table, kernel statistics, RAM
3. Temporary file systems
4. Hard disk
5. Remote logging and monitoring data
6. Physical configuration and network topology
7. Archival media

| Method | Description |
|--------|-------------|
| Disk imaging | Bit-for-bit copy, using hardware or software write blockers and recording their use |
| Physical acquisition | Removing drives; chip-off or JTAG for embedded devices |

Storage: AES-256 encryption, access control, a physically secure environment, regular audits.

Custody: document every action (who, when, why), tamper-evident transport, hashes, write blocking.

---

### Acquisition Techniques Beyond Imaging

**Physical acquisition** removes the storage to read it, and is needed for damaged or some encrypted devices. **Chip-off** takes the memory chip itself and reads it with special equipment. **JTAG** uses a hardware test interface, mainly on embedded, mobile and IoT devices. Both are delicate and can destroy the exhibit if done badly.

### Storing What Was Collected

Evidence security continues after collection: strong encryption at rest, access limited to authorised people, a locked and controlled physical location and periodic audit of access logs. Each supports the custody record, which should be able to answer who touched the item, when and why, from collection to presentation.

---

### Q1: Making a bit-by-bit copy is known as?

Disk imaging

### Q2: What restricts access to sensitive data?

Access control

### Q3: Which evidence sources are the most volatile?

CPU registers and cache

### Insight

> [!TIP]
> MD5 and SHA-1 still appear in forensic practice for change detection, but SHA-256 is the safer choice where tools allow it.

### Common Struggles

> [!WARNING]
> - Imaging without a write blocker and being unable to show nothing changed

---

## Task 4: Forensic Tools and Techniques

**Room Objective:**  
Match tools to the acquisition and analysis stages.

### Key Learning

| Stage | Tool | Notes |
|-------|------|-------|
| Imaging | dd, dc3dd | dc3dd adds progress, error handling, hashing |
| Imaging | Guymager | GUI, E01/AFF/raw, hashes and logs |
| Imaging | FTK Imager | Preview, mount, image, hash |
| Analysis | The Sleuth Kit | `fls`, `icat`, `tsk_recover`; FAT, NTFS, EXT |
| Analysis | Autopsy | GUI over TSK, timeline, keyword, carving |
| Analysis | EnCase, FTK, Magnet AXIOM | Commercial suites |

Workflow: load image, run initial processing, analyse artefacts, recover deleted data, bookmark and report. Mount read-only. **Carving** finds file headers and footers in raw data.

Risks: unverified integrity, misreading one source without corroboration, and poor documentation of tool versions and steps.

---

### Choosing Between Tools

Command line tools suit scripting and reproducibility; GUI tools suit browsing and reporting. Commercial suites add case management, indexing and cross-device correlation (AXIOM also covers mobile and cloud). Bulk Extractor and X-Ways are mentioned as further options.

### Artefacts to Extract First

User documents and downloads, registry data, application and system logs, email stores, browser history and cache, and installed programs. Keyword search, metadata review and timestamp correlation then tie them together.

---

### Q1: Hash functions minimise risk to what?

Data integrity

### Q2: Documentation listing the evidence and responsibilities?

Chain of custody

### Insight

> [!TIP]
> Carving recovers content but usually loses name, path and timestamps, which live in file system metadata.

### Common Struggles

> [!WARNING]
> - Hashing only before analysis and not after

---

## Task 5: Practical

**Room Objective:**  
Apply volatility order and custody at Swiftspend Finance after a breach.

### Q1: Flag for the Order of Volatility challenge?

THM{729a68a1253a5f4c7126110c0c600740}

### Q2: Flag for the Chain of Custody challenge?

THM{4de91692a4057c140d5a09875aba0431}

---

## Task 6: Conclusion

---

### Beyond This Room

The ideas apply to all digital forensics. Suggested follow-ups include legal considerations and the Linux and Windows forensics rooms.

---

### Q1: Ready for Disk Image Analysis

No answer needed.

---

# Tools / Technologies Introduced

- dd, dc3dd, Guymager, FTK Imager, The Sleuth Kit, Autopsy, EnCase, AXIOM

---

# Cheat Sheet

| Rule | Detail |
|------|--------|
| Capture | Most volatile first |
| Protect | Write blocker, hash, custody form |
| Analyse | A verified copy, mounted read-only |

---

# Reflection

This room supplies the reasoning; Forensic Imaging and Autopsy supply the practice.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Decide live versus cold per system, and record why
> - Check encryption status before powering anything down
