<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-01-forensics-and-ir-kape.svg" alt="KAPE banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: KAPE

**Path:** Stand-alone room (Windows Forensics)  
**Module Type:** Hands-on  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/kape"><img src="https://cdn-images.tryhackme.com/room-icons/54fa695b6a8fb47c3e91adf4a5594a81.png" width="110" alt="KAPE room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/kape"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

KAPE (Kroll Artifact Parser and Extractor) automates what the Windows Forensics rooms did by hand: it collects artefacts quickly from a live system or image and runs parsers over them. This gives usable evidence long before full imaging finishes.

The two ideas to hold:

> **Targets copy files. Modules process them.**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Learning Objectives | Why automate | ✔ |
| 2 | Introduction | How KAPE works | ✔ |
| 3 | Target Options | .tkape, compound targets | ✔ |
| 4 | Module Options | .mkape, bin | ✔ |
| 5 | GUI | gkape | ✔ |
| 6 | CLI | Switches, batch mode | ✔ |
| 7 | Challenge | Policy violation | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Triage collection versus full imaging
- Locked file handling
- Target and module definitions
- Compound sets
- Command line and batch mode

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Targets: what to collect")
    n1("Triage copy")
    n2("Modules: how to parse")
    n3("Timeline and reports")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((KAPE))
    Learning Objectives
      Why automate
    Introduction
      How KAPE works
    Target Options
      .tkape, compound targets
    Module Options
      .mkape, bin
    GUI
      gkape
    CLI
      Switches, batch mode
    Challenge
      Policy violation
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Learning Objectives

---

### The Problem It Solves

The manual approach of the Windows Forensics rooms means locating each artefact, copying it past file locks and running the right parser. That is slow and easy to do inconsistently during an incident. KAPE automates collection, cleaning up and processing so that the same set is gathered the same way every time.

---

### Q1: I have completed Windows Forensics 1 and 2

No answer needed.

---

## Task 2: Introduction to KAPE

**Room Objective:**  
Understand the two-stage engine.

### Key Learning

Files are queued and copied in two passes: normal copy first, then raw disk reads for files the OS has locked. Original timestamps and metadata are preserved in a mirrored directory structure. Sources can be a live system, a mounted image or F-Response. KAPE is portable, with no install.

`kape.exe` is the command line version, `gkape.exe` the GUI.

---

### Two-Pass Collection

In the first pass KAPE copies everything the operating system allows. Locked files are queued and then read directly from the raw disk. Keeping original timestamps and a mirrored folder structure matters later: the analyst can still tell where each file came from and when it changed. Collection can start long before a full image would finish, which is the main reason to use triage first and image afterwards if needed.

---

### Q1: Which binary runs the GUI?

gkape.exe

### Insight

> [!TIP]
> Raw reads are what let it grab registry hives and the MFT from a running system.

---

## Task 3: Target Options

**Room Objective:**  
Define what to collect.

### Key Learning

A `.tkape` file gives path, category and file mask. The Prefetch target collects `*.pf` from `C:\Windows\prefetch` and `C:\Windows.old\prefetch`; the latter keeps history from before an upgrade. **Compound targets** group many (`!BasicCollection`, `!SANS_Triage`, `KapeTriage`). `!Disabled` hides targets; `!Local` holds your own, unsynced ones.

---

### Anatomy of a Target

A target is a plain text definition, so collections are transparent and can be reviewed or extended. The directory also ships templates for writing your own, including compound ones. Anything not in the public repository is moved to `!Local` on update, which protects environment-specific definitions from being overwritten.

| Compound target | Idea |
|-----------------|------|
| `!BasicCollection` | A core set |
| `!SANS_Triage` | A broad triage set |
| `KapeTriage` | The set used in this room |
| Evidence of execution | Prefetch, RecentFileCache, AmCache, Syscache |

---

### Q1: File extension for Targets?

.tkape

### Q2: Which target type collects many artefacts with one command?

Compound Targets

---

## Task 4: Module Options

**Room Objective:**  
Define how to process.

### Key Learning

A `.mkape` file names an executable, its parameters, output format and file name. Binaries not present natively, mostly Eric Zimmerman's tools, go in `bin`.

---

### Anatomy of a Module

A module is the same idea for execution: which program, with which parameters, producing which output format and file. Output is usually CSV or text, ready for EZViewer. Compound modules such as `!EZParser` run several parsers in one go. A module fails quietly in practice if its binary is not where KAPE looks, so check `bin` when an expected output is missing.

---

### Q1: File extension of Module files?

.mkape

### Q2: Directory for required binaries?

bin

---

## Task 5: KAPE GUI

**Room Objective:**  
Configure a collection and processing run.

### Key Learning

- Target source and destination, module destination; module source is unnecessary when targets feed modules
- **Flush deletes the destination's contents**
- `%d` adds date, `%m` adds machine name
- Options for shadow copies, SHA-1 exclusions, containers (Zip, VHD, VHDX) and SFTP or S3 transfer
- The window shows the equivalent command line

---

### Options Worth Understanding

| Option | Effect | Care needed |
|--------|--------|-------------|
| Process VSCs | Also collects from volume shadow copies | Recovers earlier versions; takes longer |
| Container (Zip, VHD, VHDX) | Packages output | Needs a base name; required for transfer |
| Transfer (SFTP, S3) | Sends results off the host | Protect the credentials used |
| SHA-1 exclusions | Skips known files | A wrong list can hide evidence |
| Flush | Empties the destination first | Destroys earlier output |

The GUI shows the command it is about to run, which makes it a good way to learn the switches.

---

### Q1: Which target is selected in the screenshot?

KapeTriage

### Q2: Which module?

!EZParser

### Q3: Option to append date and time?

%d

### Q4: Option to append machine information?

%m

### Common Struggles

> [!WARNING]
> - Leaving Flush ticked and wiping an earlier collection

---

## Task 6: KAPE CLI

**Room Objective:**  
Run from the command line.

### Key Learning

Collection requires `--tsource`, `--target`, `--tdest`; processing requires `--module` and `--mdest`. Run elevated.

```text
kape.exe --tsource C: --target KapeTriage --tdest C:\Users\thm-4n6\Desktop\Target --mdest C:\Users\thm-4n6\Desktop\module --module !EZParser
```

**Batch mode:** put the switches in `_kape.cli` beside the binary; running `kape.exe` as administrator executes them, useful when someone non-technical has to collect for you.

---

### Required Switches

Collecting needs a source, a target and a destination; processing needs a module and a module destination. When both happen in one command, the collected folder serves as the module source. Batch mode puts the same line into `_kape.cli`, so a person at a remote site only has to run the program as administrator.

---

### Q1: Variable that adds the timestamp?

%d

### Q2: Variable that adds machine information?

%m

### Q3: Switch for debug information?

debug

### Q4: Switch to list all targets?

tlist

### Q5: Flag that deletes `_kape.cli`, targets and modules after batch execution?

cu

---

## Task 7: Hands-on Challenge

**Room Objective:**  
Check whether a user broke the portable device policy (removable and network drives, unknown software sources, unknown networks).

---

### Turning Policy into Artefact Questions

| Policy rule | Artefact family |
|-------------|-----------------|
| No removable drives | USB device history |
| No network drives | Paths in execution records |
| No unknown software sources | Where installers were run from |
| No unknown networks | Network profile history |

Writing the table first makes the CSV review quick, because each file is opened with a question in mind.

---

### Q1: Serial of the other USB device?

1C6F654E59A3B0C179D366AE

### Q2: Drive and path 7zip, Chrome and Firefox were installed from?

Z:\Setups

### Q3: Execution time of CHROMESETUP.EXE?

11/25/2021 03:33

### Q4: What search query was run?

RunWallpaperSetup.cmd

### Q5: When was Network 3 first connected?

11/30/2021 15:44

### Q6: Drive letter KAPE was copied from?

E:

> [!NOTE]
> **Explanation:** One KapeTriage and !EZParser run produced CSVs covering USB history, execution, searches and network profiles. The policy was violated.

### Insight

> [!TIP]
> A single triage collection answered every part of the policy question.

---

## Task 8: Conclusion

---

### Where Next

The room suggests trying KAPE on your own system to see what it records, which is also a useful way to learn what normal output looks like.

---

### Q1: Read the above

No answer needed.

---

# Tools / Technologies Introduced

- KAPE, gkape, Eric Zimmerman's tools, EZViewer

---

# Cheat Sheet

| Switch | Meaning |
|--------|---------|
| `--tsource` / `--tdest` | Collect from / to |
| `--target` | What to collect |
| `--module` / `--mdest` | Parser and output |
| `--tflush` | Clear destination |
| `--tlist` | List targets |
| `--debug` | Debug output |

---

# Reflection

Automation saves hours, but reading the output still needs the artefact knowledge from the manual rooms.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Prepare a vetted `_kape.cli` for remote collection
> - Write output to external or network storage so the evidence disk is not changed
> - Record the KAPE version and command used
