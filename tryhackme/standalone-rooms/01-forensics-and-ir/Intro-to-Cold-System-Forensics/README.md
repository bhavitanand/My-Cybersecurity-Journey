# TryHackMe Room: Intro to Cold System Forensics

**Path:** Stand-alone room (Digital Forensics, disk image analysis)  
**Module Type:** Theory with a static-site exercise  
**Difficulty:** Easy  
**Status:** Completed  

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

### Q1: Under which two states is cold system forensics mainly applied?

Dormant or powered-off

### Q2: Which attack provided the research basis?

Cold boot attack

### Insight

Cold analysis buys integrity at the price of volatile data and uptime.

### Common Struggles

- Pulling the plug on an encrypted system without capturing keys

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

### Q1: Making a bit-by-bit copy is known as?

Disk imaging

### Q2: What restricts access to sensitive data?

Access control

### Q3: Which evidence sources are the most volatile?

CPU registers and cache

### Insight

MD5 and SHA-1 still appear in forensic practice for change detection, but SHA-256 is the safer choice where tools allow it.

### Common Struggles

- Imaging without a write blocker and being unable to show nothing changed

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

### Q1: Hash functions minimise risk to what?

Data integrity

### Q2: Documentation listing the evidence and responsibilities?

Chain of custody

### Insight

Carving recovers content but usually loses name, path and timestamps, which live in file system metadata.

### Common Struggles

- Hashing only before analysis and not after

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

- Decide live versus cold per system, and record why
- Check encryption status before powering anything down
