# TryHackMe Room: Windows Forensics 2

**Path:** Stand-alone room (Digital Forensics)  
**Module Type:** Hands-on  
**Difficulty:** Medium  
**Status:** Completed  

---

# Summary

Windows Forensics 1 stayed in the registry; this room moves to the file system. It explains FAT, exFAT and NTFS, shows why deleted files can come back, and then works through the file-system artefacts for program execution, file and folder knowledge, and removable devices, using Eric Zimmerman's parsers and Autopsy.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Scope | ✔ |
| 2 | FAT file systems | FAT12/16/32, exFAT | ✔ |
| 3 | NTFS | Journaling, ADS, MFT | ✔ |
| 4 | Recovering deleted files | Disk images, Autopsy | ✔ |
| 5 | Evidence of Execution | Prefetch, Timeline, Jump Lists | ✔ |
| 6 | File and folder knowledge | LNK files, web cache | ✔ |
| 7 | USB device forensics | setupapi.dev.log, LNK | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Cluster-based allocation and the FAT chain
- NTFS metadata files: $MFT, $LogFile, $UsnJrnl
- Alternate data streams and shadow copies
- Deletion versus overwriting
- Prefetch, Windows Timeline, Jump Lists, shortcut files
- Device installation logging

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Extend registry forensics to other artefact sources.

### Key Learning

Artefacts also live in the file system; the room covers execution, file knowledge, devices and recovery.

### Q1: Check out the Windows Forensics 1 room

No answer needed.

### Insight

Two independent sources agreeing is far stronger than either alone.

### Common Struggles

- Stopping at the registry

---

## Task 2: The FAT file systems

**Room Objective:**  
Understand the simple file system still common on removable media.

### Key Learning

A file system organises raw bits so they can be interpreted. FAT uses **clusters** (storage units), **directories** (names, starting cluster, length) and the **File Allocation Table**, a linked list giving each cluster's status and next pointer.

| Attribute | FAT12 | FAT16 | FAT32 |
|-----------|-------|-------|-------|
| Addressable bits | 12 | 16 | 28 |
| Max clusters | 4,096 | 65,536 | 268,435,456 |
| Cluster size | 512B to 8KB | 2KB to 32KB | 4KB to 32KB |
| Max volume | 32MB | 2GB | 2TB (Windows formats up to 32GB) |

FAT32 files are limited to 4GB minus one byte, which led to **exFAT**: clusters of 4KB to 32MB, files and volumes up to 128PB, less overhead, and the default for SD cards over 32GB.

---

### Following a File in FAT

A directory entry gives the name, length and first cluster. The table then gives the next cluster, and so on until an end marker. Deleting a file marks the entry and frees the chain without erasing the cluster contents. The FAT32 count is 28 bits because the remaining bits of each 32-bit entry are not used for addressing.

---

### Q1: How many addressable bits in FAT32?

28 bits

### Q2: Maximum file size in FAT32 (GB)?

4

### Q3: Which file system is used by digital cameras and SD cards?

exFAT

### Insight

FAT has no per-user permissions, so removable media rarely tells you who wrote a file.

### Common Struggles

- Assuming FAT32 uses 32 bits for cluster addressing

---

## Task 3: The NTFS File System

**Room Objective:**  
Learn what NTFS records and where.

### Key Learning

| Feature | Meaning |
|---------|---------|
| Journaling | Metadata changes logged in `$LogFile` for crash recovery |
| Access controls | Owner and per-user permissions |
| Volume Shadow Copy | Earlier versions can be restored; ransomware often deletes them |
| Alternate Data Streams | Several streams per file; browsers mark downloads with Zone.Identifier, malware hides code in ADS |
| Master File Table | Structured database of every object on the volume |

| Metadata file | Content |
|---------------|---------|
| `$MFT` | Where every object is; the Volume Boot Record points to it |
| `$LogFile` | Transaction log of the file system |
| `$UsnJrnl` (under `$Extend`) | Change journal: which files changed and why |

`MFTECmd.exe -f <path to $MFT> --csv <output folder>` parses it; EZViewer reads the CSV. It also handles `$Boot`, not `$LogFile`.

---

### What the NTFS Metadata Answers

| File | Question it answers |
|------|---------------------|
| `$MFT` | What files exist or existed, where, how large, and when |
| `$LogFile` | What metadata operations were in progress |
| `$UsnJrnl` | Which files changed, and why (created, renamed, deleted) |

Shadow copies give earlier versions of files, so their deletion shortly before encryption is a recognised ransomware step.

---

### Q1: Size of `.\Windows\Security\logs\SceSetupLog.etl`?

49152

### Q2: Cluster size of the volume?

4096

**Explanation:** The file size came from the parsed $MFT and the cluster size from `$Boot`.

### Insight

The MFT lists files you may never be able to open, including their sizes and times.

### Common Struggles

- Running the tools without an elevated prompt

---

## Task 4: Recovering deleted files

**Room Objective:**  
Recover deleted data from a disk image.

### Key Learning

Deletion removes the file system's record of where data is and marks the space available. The content stays until something overwrites it. A **disk image** is a bit-for-bit copy including metadata, which protects the original and allows analysis without special hardware.

In Autopsy: new case, add a disk image data source (`usb.001`), deselect ingest modules for speed, browse the volume, find entries marked with an X, then Extract File(s).

---

### Why Recovery Works

The file system forgets the location, not the content. Recovery is possible until new writes or the drive's own maintenance reuse the space. Working from a disk image means the recovery attempt cannot make things worse, and several copies can be examined independently. Recognising file types from raw bytes (carving) is the fallback when directory information is gone; this room relies on Autopsy for it.

---

### Q1: Full name of the other deleted xlsx file?

Tryhackme.xlsx

### Q2: Name of the deleted TXT file?

TryHackMe2.txt

### Q3: What was written in the recovered TXT file?

thm-4n6-2-4

### Insight

The temporary `~RF...TMP` style files that Office leaves behind are themselves evidence that a document was edited.

### Common Struggles

- Continuing to use a drive you want to recover from
- Expecting recovery from SSDs where TRIM has already cleared blocks

---

## Task 5: Evidence of Execution

**Room Objective:**  
Prove programs ran from file-system artefacts.

### Key Learning

| Artefact | Location | Contents | Parser |
|----------|----------|----------|--------|
| Prefetch (`.pf`) | `C:\Windows\Prefetch` | Run count, last run times, files and devices used | `PECmd.exe -f` / `-d` |
| Windows 10 Timeline | `AppData\Local\ConnectedDevicesPlatform\<folder>\ActivitiesCache.db` (SQLite) | Applications and focus time | `WxTCmd.exe -f` |
| Jump Lists | `AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations` | Applications and recent files per AppID, first and last use | `JLECmd.exe -f` |

All take `--csv <folder>` for output.

---

### Three Artefacts, Three Strengths

Prefetch exists to speed program loading, so it records what the program touched as well as when it ran. The Timeline database was built for a user feature and adds duration of focus, which suggests a person was actually using the program. Jump Lists were built for taskbar shortcuts and link an application (by AppID) to the files it opened.

---

### Q1: How many times was gkape.exe executed?

2

### Q2: Last execution time of gkape.exe?

12/01/2021 13:04

### Q3: How long did Notepad remain in focus when opened on 11/30/2021 at 10:56?

00:00:41

### Q4: Which program opened `KAPE\ChangeLog.txt`?

Notepad.exe

### Insight

Prefetch answers "did it run and how often"; Timeline adds "for how long was the user actually looking at it".

### Common Struggles

- Forgetting prefetch is typically disabled on Windows Server

---

## Task 6: File/folder knowledge

**Room Objective:**  
Show what was opened, and when first and last.

### Key Learning

- **Shortcut (LNK) files** are created for files opened locally or remotely, in `AppData\Roaming\Microsoft\Windows\Recent\` and `...\Office\Recent\`. Creation time is the first open, modification time the last. Parse with `LECmd.exe`
- **IE/Edge WebCache** (`AppData\Local\Microsoft\Windows\WebCache\WebCacheV*.dat`) records local file access with a `file:///` prefix, even without browsing. In Autopsy, add as logical files and run Recent Activity
- **Jump Lists** also serve here

---

### Knowing a File Was Opened

LNK files are created automatically when files are opened, including remote ones. The WebCache entry with a `file:///` prefix is a surprise to many: local file access is recorded in browser history storage. Using two of these for the same file gives confidence in both the path and the times.

---

### Q1: When was the folder `Desktop\regripper` last opened?

12/1/2021 13:01

### Q2: When was it first opened?

12/1/2021 12:31

### Insight

LNK files outlive their targets, so they prove a deleted file once existed at a path.

### Common Struggles

- Swapping the meanings of the LNK creation and modification times

---

## Task 7: External Devices/USB device forensics

**Room Objective:**  
Find device history outside the registry.

### Key Learning

- `C:\Windows\inf\setupapi.dev.log` records device installation with serial number and first and last connection times
- Shortcut files can give the volume name, type and serial number of removable media

---

### Device Evidence Outside the Registry

The setup log is plain text, so it can be read with any editor, and it records installation of each device with serial number and times. LNK files add the volume side (name, type, serial), which the setup log does not describe.

---

### Q1: Which artefact gives first and last connection times of a removable drive?

setupapi.dev.log

### Insight

Matching the volume serial in an LNK file to a seized stick ties a specific file open to specific hardware.

### Common Struggles

- Not noting that setupapi timestamps are in local time

---

## Task 8: Conclusion and Further material

---

### When to Automate

The room points to KAPE for collecting and parsing these artefacts in one pass once the manual meaning of each is understood.

---

### Q1: Completed the room

No answer needed.

---

# Tools / Technologies Introduced

- MFTECmd, PECmd, WxTCmd, JLECmd, LECmd, EZViewer
- Autopsy

---

# Cheat Sheet

```text
MFTECmd.exe -f <$MFT>      --csv <out>
PECmd.exe   -d <Prefetch>  --csv <out>
WxTCmd.exe  -f <ActivitiesCache.db> --csv <out>
JLECmd.exe  -f <jumplist>  --csv <out>
LECmd.exe   -f <lnk>       --csv <out>
```

---

# Reflection

Execution and file-knowledge artefacts overlap on purpose. The ChangeLog question was answered by linking what ran with what was opened.

### From a SOC / DFIR POV

- Watch for shadow copy deletion as a ransomware precursor
- Check Zone.Identifier to confirm a file came from the internet
- Pull $UsnJrnl early; it rolls over
