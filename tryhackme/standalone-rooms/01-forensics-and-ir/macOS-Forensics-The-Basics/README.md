<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-01-forensics-and-ir-macos-forensics-the-basics.svg" alt="macOS Forensics: The Basics banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: macOS Forensics: The Basics

**Path:** Stand-alone room (Digital Forensics)  
**Module Type:** Mixed (theory plus mounting a disk image)  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/macosforensicsbasics"><img src="https://cdn-images.tryhackme.com/room-icons/61306d87a330ed00419e22e7-1738081530805" width="110" alt="macOS Forensics: The Basics room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/macosforensicsbasics"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

The room explains what makes a Mac different to investigate: its history from HFS+ to APFS, a Unix-like directory tree divided into domains, Apple file formats, and the encryption and protection layers that make imaging hard. It ends by mounting an APFS image on Linux.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | History of macOS | Lineage | ✔ |
| 3 | HFS+ | Structure and limits | ✔ |
| 4 | APFS | Features and containers | ✔ |
| 5 | Directories and Domains | Layout | ✔ |
| 6 | File Formats | plist, app, dmg, kext, dylib, xar | ✔ |
| 7 | Acquisition Challenges | Encryption, SIP, FDA | ✔ |
| 8 | Mounting APFS | apfs-fuse | ✔ |
| 9 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- HFS+ versus APFS
- Containers and volumes sharing free space
- Local, System, User and Network domains
- Property lists
- Hardware encryption, FileVault, SIP, Full Disk Access
- Read-only analysis on Linux

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("APFS container")
    n1("Volumes share space")
    n2("Domains")
    n3("plist settings")
    n4("Protected by FileVault and SIP")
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
  root((macOS Forensics The Basics))
    Introduction
      Objectives
    History of macOS
      Lineage
    HFS+
      Structure and limits
    APFS
      Features and containers
    Directories and Domains
      Layout
    File Formats
      plist, app, dmg, kext, dylib, xar
    Acquisition Challenges
      Encryption, SIP, FDA
    Mounting APFS
      apfs-fuse
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Key Learning

Apple's security features, highlighted by the dispute with the FBI over unlocking a seized iPhone, protect users and also obstruct investigators. A DFIR module is the suggested prerequisite.

### Q1: Let's begin

No answer needed.

---

## Task 2: A Brief History of macOS

**Room Objective:**  
Understand where the OS came from.

### Key Learning

- Apple was founded in 1976; after Lisa and Macintosh, Jobs left and built NeXT
- NeXT was acquired (the room gives 1998); HFS+ arrived with Mac OS 8.1
- Mac OS X (2001) was Unix-like, derived from NeXTSTEP
- The name went from Mac OS X to OS X (10.8) to macOS (10.12); Big Sur moved to version 11
- APFS replaced HFS+ in 2017 and is used across Apple devices
- About 14% desktop share as of December 2024

---

### Why the History Is Useful

Knowing the lineage tells you what to expect on an old machine. Classic Mac OS (up to 9) differs entirely from the Unix-like system that began with Mac OS X; the later names (OS X, then macOS) are the same family. A pre-2017 system is likely HFS+, a newer one APFS.

---

### Q1: In which year was APFS introduced?

2017

### Q2: Which file system is common to all Apple devices?

APFS

### Insight

> [!TIP]
> The Unix lineage means Linux habits carry over to paths, permissions and shells.

---

## Task 3: HFS+ File System

**Room Objective:**  
Understand the older format still found on old media.

### Key Learning

Sectors (usually 512 bytes) group into allocation blocks addressed with 32 bits. Sectors 0 and 1 are boot blocks and sector 2 the volume header. File names are UTF-16, up to 255 code units.

| Structure | Role |
|-----------|------|
| Allocation file | Used and free blocks |
| Catalog file | All files and folders, as a B-tree |
| Extents overflow file | Block allocations per file |
| Attributes file | File attributes |

Limits: permissions and hard links retrofitted, no dates past 6 February 2040, no concurrent access, one-second timestamps, no snapshots.

---

### How HFS+ Organises Data

Sectors group into allocation blocks. The volume header records block size and creation time, the allocation file tracks which blocks are used, and the catalog B-tree is the index of files and folders. When a file is fragmented beyond what its catalog record holds, the extents overflow file records the rest. For an examiner the catalog and allocation file are what separate "listed" from "free but possibly recoverable".

---

### Q1: Latest date HFS+ supports (DD/MM/YYYY)?

06/02/2040

### Q2: Which HFS+ file lists all files and directories?

Catalog file

### Insight

> [!TIP]
> One-second resolution limits how precisely HFS+ events can be ordered.

---

## Task 4: APFS File System

**Room Objective:**  
Understand the current format.

### Key Learning

- Nanosecond timestamps, dates beyond 2040, up to 2^63 files
- Native encryption, read-only point-in-time snapshots
- Redirect-on-write: new data goes to new blocks before old ones are released
- A GPT partition holds containers; a container holds volumes that **share free space**
- `diskutil apfs list` shows volumes, UUIDs, mount points, usage and FileVault status

---

### Containers and Shared Space

A GPT partition holds a container and the container holds several volumes that draw from one pool of free space. The free figure is therefore reported for the container, not per volume, and a volume listing shows only what each consumes. Redirect-on-write means old blocks are not overwritten immediately, which protects against crashes. The same encryption features that protect users are what complicate acquisition.

---

### Q1: Command to list all APFS volumes?

diskutil apfs list

### Insight

> [!TIP]
> Snapshots can preserve files as they were before deletion, so list them early.

### Common Struggles

> [!WARNING]
> - Reading per-volume capacity as partition size

---

## Task 5: macOS Directory Structure and Domains

**Room Objective:**  
Know where to look.

### Key Learning

`/bin`, `/sbin`, `/dev`, `/opt` resemble Linux. `/etc`, `/var` and `/tmp` are symlinks into `/private`.

| Domain | Path | Contents |
|--------|------|----------|
| Local | `/Applications`, `/Library` | Shared by all users, admin-managed |
| System | `/System` | Apple's software; cannot be modified even with root |
| User | `/Users/<user>` (with hidden `Library`) | Personal data and per-user configuration |
| Network | | Shares, printers, other computers |

---

### Familiar and Unfamiliar Paths

`/bin`, `/sbin`, `/dev` and `/opt` (often Homebrew) behave much as on Linux, while `/private` holds the real `etc`, `var` and `tmp`. Domains separate whose the data is: Local for everyone on this machine, User for one person, System for Apple's own files, Network for shared resources run by administrators.

---

### Q1: Which domain can't be modified even with sudo?

System

### Q2: Which domain matters most for user activity?

User

### Insight

> [!TIP]
> `~/Library` is hidden by default and holds much of what an examiner wants.

---

## Task 6: macOS File Formats

**Room Objective:**  
Recognise Apple formats.

### Key Learning

| Format | Meaning |
|--------|---------|
| `.plist` | Configuration, XML or binary; the registry's rough equivalent (binary ones open in Xcode) |
| `.app` | Application bundle; contents viewable |
| `.dmg` | Disk image, common for installers |
| `.kext` | Kernel extension, like a Windows driver; deprecated and gated by recovery-mode approval |
| `.dylib` | Shared library, like DLL or .so |
| `.xar` | Archive used for installers and extensions |

---

### Formats as Evidence

Property lists record settings and history for the OS and apps, so they answer many of the questions the registry answers on Windows. An application bundle is really a folder, which means its contents and any added files can be inspected.

---

### Q1: Which type is like a Windows device driver?

.kext

### Insight

> [!TIP]
> A user approving a third-party kext is a significant, deliberate action worth explaining in a timeline.

---

## Task 7: Challenges in Data Acquisition

**Room Objective:**  
Understand why imaging a Mac is hard.

### Key Learning

| Obstacle | Effect |
|----------|--------|
| Soldered or proprietary SSD | Cannot simply remove the disk |
| Hardware encryption (T2 and later) | Key held in the Secure Enclave; a removed drive is unreadable |
| FileVault | Data locked until the password or organisation key is supplied |
| Full Disk Access | Live tools need it granted |
| System Integrity Protection | Blocks parts of disk and memory even for root; disabled from recovery with `csrutil disable`, which risks losing volatile data and changing the disk |

Options: commercial tools (Magnet AXIOM, Cellebrite) on a live system; boot to recovery with the password and image with `dd`, `dc3dd` or `hdiutil`; sharing mode or Target Disk Mode (not on Apple silicon).

---

### Layers of Difficulty

The problems stack: you may not be able to remove the drive; if you can, it is encrypted with keys tied to the original hardware; on that hardware FileVault still needs a password or organisation key; and a live system restricts what tools can read. Each layer has a different answer, so establish early which of them apply to the machine in front of you.

---

### Q1: Which command disables SIP?

csrutil disable

### Insight

> [!TIP]
> Powering a Mac off can turn an accessible volume into a locked one. Establish password and key availability first.

### Common Struggles

> [!WARNING]
> - Planning a classic dead-box acquisition

---

## Task 8: Mounting APFS Disk Image

**Room Objective:**  
Read a Mac image without a Mac.

### Key Learning

`apfsutil mac.dmg` lists volumes; `apfs-fuse` mounts one read-only. The default mount shows no user data, because user files live on the Data volume, selected with `-v 4` here.

---

### Reading the Volume List First

The exercise shows why listing before mounting matters. `apfsutil` shows every volume with name, UUID, size and FileVault status; the system volume mounts fine but holds no user files. Choosing the Data volume by number fixes it. The tool cannot write, which suits forensic use.

---

### Q1: UUID of the volume with user data?

84E5F2BD-503F-4E3A-8105-EEBEBC1925B4

### Q2: Name of the user?

thm

### Q3: Text file in that user's directory?

creds.txt

### Q4: Password stored for that user in the file?

12345

### Insight

> [!TIP]
> An empty `Users` folder usually means the wrong volume, not wiped data.

### Common Struggles

> [!WARNING]
> - Mounting the system volume and concluding the image is empty

---

## Task 9: Conclusion

### Q1: Ready to perform forensics on macOS

No answer needed.

---

# Tools / Technologies Introduced

- diskutil, apfsutil, apfs-fuse, Xcode, csrutil

---

# Cheat Sheet

```bash
diskutil apfs list
apfsutil mac.dmg
sudo apfs-fuse -v 4 mac.dmg mac/
```

---

# Reflection

Acquisition, not analysis, is the main difficulty with Macs.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Ensure managed Macs escrow FileVault recovery keys before any incident
> - Do not shut down a seized unlocked Mac without a decision on keys
> - Plaintext credential files remain a finding on any platform
