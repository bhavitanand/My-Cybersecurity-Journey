<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-10-defensive-security-03-digital-forensics-fundamentals.svg" alt="Digital Forensics Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Digital Forensics Fundamentals

**Path:** Defensive Security  
**Module Type:** Concept + Practical (DFIR)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/digitalforensicsfundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/1773339531380-digitalforensicsfundamentals.png" width="110" alt="Digital Forensics Fundamentals room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/digitalforensicsfundamentals"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **Digital Forensics**, the process of investigating cyber incidents by collecting and analyzing digital evidence.

It covers:
- Forensic methodology (NIST model)  
- Evidence acquisition  
- Windows forensics  
- Metadata analysis (PDF + EXIF)  

> Digital Forensics focuses on:
> **Evidence → Analysis → Attribution**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Forensics fundamentals | ✔ |
| 2 | Methodology | NIST framework | ✔ |
| 3 | Evidence Acquisition | Data integrity | ✔ |
| 4 | Windows Forensics | Disk & memory analysis | ✔ |
| 5 | Practical | Metadata investigation | ✔ |

---

# Key Concepts Covered

- Digital evidence handling  
- Chain of custody  
- Forensic imaging  
- Memory vs disk analysis  
- Metadata analysis (PDF + EXIF)  
- DFIR workflow  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Seize")
        n1("Record chain of custody")
        n2("Image the media")
        n0 --> n1
        n1 --> n2
    end
    subgraph r1[" "]
        direction LR
        n3("Verify hash")
        n4("Analyse the copy")
        n5("Report")
        n3 --> n4
        n4 --> n5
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
    class n3 c3
    class n4 c4
    class n5 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Digital Forensics Fundamentals))
    Introduction
      Forensics fundamentals
    Methodology
      NIST framework
    Evidence Acquisition
      Data integrity
    Windows Forensics
      Disk & memory analysis
    Practical
      Metadata investigation
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction to Digital Forensics

**Room Objective:**  
Understand role of digital forensics in investigations.

---

### Q1: Which team handled the case?

`digital forensics`

> [!NOTE]
> **Explanation:**  
> Specialized team responsible for investigating digital evidence.

---

### Key Learning

- Digital forensics = cybercrime investigation  
- Evidence comes from:
  - Computers  
  - Phones  
  - Storage devices  

---

### Insight

> [!TIP]
> Every digital action leaves a trace

---

### Common Struggles

> [!WARNING]
> - Thinking logs = only evidence  
> - Ignoring device-level artifacts  

---

## Task 2: Digital Forensics Methodology (NIST)

**Room Objective:**  
Understand structured forensic workflow.

---

### Q1: Phase for correlating data?

`Analysis`

> [!NOTE]
> **Explanation:**  
> Draw conclusions from collected evidence.

---

### Q2: Phase for filtering data?

`Examination`

> [!NOTE]
> **Explanation:**  
> Extract relevant data from large datasets.

---

### NIST Phases

| Phase | Purpose |
|------|--------|
| Collection | Gather evidence |
| Examination | Filter data |
| Analysis | Correlate findings |
| Reporting | Document results |

---

### Key Learning

- Investigations must follow structured process  
- Raw data ≠ useful evidence  

---

### Insight

> [!TIP]
> DFIR = structured reasoning, not guesswork

---

### Common Struggles

> [!WARNING]
> - Skipping examination phase  
> - Jumping directly to conclusions  

---

## Task 3: Evidence Acquisition

**Room Objective:**  
Understand how to safely collect evidence.

---

### Q1: Tool ensuring data integrity?

`write blocker`

> [!NOTE]
> **Explanation:**  
> Prevents modification of original evidence.

---

### Q2: Evidence tracking document?

`chain of custody`

> [!NOTE]
> **Explanation:**  
> Tracks ownership and handling of evidence.

---

### Key Learning

- Always maintain:
  - Authorization  
  - Integrity  
  - Documentation  

---

### Chain of Custody Includes

- Evidence description  
- Collector  
- Timestamp  
- Storage location  
- Access logs  

---

### Insight

> [!TIP]
> If integrity is broken → evidence is useless in court

---

### Common Struggles

> [!WARNING]
> - Not preserving original data  
> - Missing documentation  

---

## Task 4: Windows Forensics

**Room Objective:**  
Understand forensic imaging.

---

### Q1: Image for volatile data?

`Memory Image`

> [!NOTE]
> **Explanation:**  
> Captures RAM (lost after shutdown).

---

### Types of Forensic Images

| Type | Data |
|------|------|
| Disk Image | Files, history, persistent data |
| Memory Image | Processes, connections, runtime data |

---

### Key Tools

| Tool | Purpose |
|------|--------|
| FTK Imager | Disk acquisition |
| Autopsy | Disk analysis |
| DumpIt | Memory acquisition |
| Volatility | Memory analysis |

---

### Insight

> [!TIP]
> Memory first, disk second (volatile data priority)

---

### Common Struggles

> [!WARNING]
> - Forgetting volatile data  
> - Using wrong tools for analysis  

---

## Task 5: Practical — Metadata Investigation

**Room Objective:**  
Extract forensic evidence from files.

---

### Case Overview

- Kidnapper sent ransom note  
- Evidence:
  - PDF document  
  - Image file  

---

### Evidence Preview

:contentReference[oaicite:0]{index=0}  

---

### PDF Metadata Analysis

Command:

pdfinfo ransom-letter.pdf

---

### Q1: Author?

`Ann Gree Shepherd`

> [!NOTE]
> **Explanation:**  
> Extracted from PDF metadata.

---

### EXIF Analysis

Command:

exiftool image.jpg

---

### Q2: Location?

`Milk Street`

> [!NOTE]
> **Explanation:**  
> Derived from GPS coordinates.

---

### Q3: Camera model?

`Canon EOS R6`

> [!NOTE]
> **Explanation:**  
> Found in EXIF metadata.

---

### Key Learning

- Files contain hidden metadata  
- Metadata reveals:
  - Author  
  - Location  
  - Device used  

---

### Insight

> [!TIP]
> Metadata = silent evidence

---

### Common Struggles

> [!WARNING]
> - Ignoring metadata completely  
> - Not using proper tools (pdfinfo, exiftool)  

---

# Tools Used

- pdfinfo (PDF metadata)  
- exiftool (image metadata)  
- FTK Imager  
- Autopsy  
- Volatility  

---

# Commands Cheat Sheet

PDF metadata

pdfinfo file.pdf

EXIF metadata

exiftool image.jpg

---

# DFIR Workflow Summary

1. Identify evidence  
2. Acquire safely (write blocker)  
3. Maintain chain of custody  
4. Examine data  
5. Analyze findings  
6. Report conclusions  

---

# Reflection

This module is **directly aligned with your long-term goal (DFIR)**.

Key takeaways:

- Evidence integrity is critical  
- Metadata is powerful  
- Memory forensics is essential  
- Investigations must be structured
