# TryHackMe Room: KAPE

**Path:** Stand-alone room (Windows Forensics)  
**Module Type:** Hands-on  
**Difficulty:** Medium  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 1: Learning Objectives

### Q1: I have completed Windows Forensics 1 and 2

No answer needed.

---

## Task 2: Introduction to KAPE

**Room Objective:**  
Understand the two-stage engine.

### Key Learning

Files are queued and copied in two passes: normal copy first, then raw disk reads for files the OS has locked. Original timestamps and metadata are preserved in a mirrored directory structure. Sources can be a live system, a mounted image or F-Response. KAPE is portable, with no install.

`kape.exe` is the command line version, `gkape.exe` the GUI.

### Q1: Which binary runs the GUI?

gkape.exe

### Insight

Raw reads are what let it grab registry hives and the MFT from a running system.

---

## Task 3: Target Options

**Room Objective:**  
Define what to collect.

### Key Learning

A `.tkape` file gives path, category and file mask. The Prefetch target collects `*.pf` from `C:\Windows\prefetch` and `C:\Windows.old\prefetch`; the latter keeps history from before an upgrade. **Compound targets** group many (`!BasicCollection`, `!SANS_Triage`, `KapeTriage`). `!Disabled` hides targets; `!Local` holds your own, unsynced ones.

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

### Q1: Which target is selected in the screenshot?

KapeTriage

### Q2: Which module?

!EZParser

### Q3: Option to append date and time?

%d

### Q4: Option to append machine information?

%m

### Common Struggles

- Leaving Flush ticked and wiping an earlier collection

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

**Explanation:** One KapeTriage and !EZParser run produced CSVs covering USB history, execution, searches and network profiles. The policy was violated.

### Insight

A single triage collection answered every part of the policy question.

---

## Task 8: Conclusion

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

- Prepare a vetted `_kape.cli` for remote collection
- Write output to external or network storage so the evidence disk is not changed
- Record the KAPE version and command used
