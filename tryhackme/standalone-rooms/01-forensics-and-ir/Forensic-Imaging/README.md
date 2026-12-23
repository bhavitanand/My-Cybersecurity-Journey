<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-01-forensics-and-ir-forensic-imaging.svg" alt="Forensic Imaging banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Forensic Imaging

**Path:** Stand-alone room (Digital Forensics, disk image analysis)  
**Module Type:** Hands-on  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/forensicimaging"><img src="https://cdn-images.tryhackme.com/room-icons/66264cef7bba67a6bbbe7179-1720673500788" width="110" alt="Forensic Imaging room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/forensicimaging"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

A practical walk through imaging a drive on Linux: prepare an auditable session, identify the device, copy it with dc3dd, prove the copy with hashes and mount the image to read it. A forensic image is a bit-for-bit copy that includes deleted and hidden files and unallocated space.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Purpose of imaging | ✔ |
| 2 | Preparation | Write blockers, audit trail, device ID | ✔ |
| 3 | Creating an Image | dc3dd | ✔ |
| 4 | Integrity Checking | Hash comparison | ✔ |
| 5 | Other Types of Imaging | Remote, USB, container; mounting | ✔ |
| 6 | Practical Exercise | End to end | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Bit-for-bit copies
- Write blockers
- Command history and session logging
- Block device identification
- Hash verification
- Loop mounting

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Source drive")
    n1("Write blocker")
    n2("Bit-for-bit image")
    n3("Hash both")
    n4("Match")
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
  root((Forensic Imaging))
    Introduction
      Purpose of imaging
    Preparation
      Write blockers, audit trail, device ID
    Creating an Image
      dc3dd
    Integrity Checking
      Hash comparison
    Other Types of Imaging
      Remote, USB, container mounting
    Practical Exercise
      End to end
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Key Learning

Imaging preserves the original, supports legal use and underpins chain of custody.

---

### Why Bit for Bit

An ordinary file copy takes only what the file system lists and rewrites timestamps along the way. A forensic image reads the device sector by sector, so deleted files, hidden files, slack and unallocated space come too. The result has to be verifiable and repeatable, because its purpose includes surviving a challenge in legal proceedings, and every transfer of it is part of the chain of custody.

The room deliberately leaves performance and timing aside to concentrate on the procedure.

---

### Q1: Complete the task

No answer needed.

---

## Task 2: Preparation

**Room Objective:**  
Make the process safe and traceable before copying anything.

### Key Learning

A **write blocker** intercepts write commands between the evidence disk and the examining system.

An **audit trail** records what was done. Bash can be set to keep a complete, timestamped history:

```bash
set -o history
shopt -s histappend
export HISTCONTROL=
export HISTIGNORE=
export HISTFILE=~/.bash_history
export HISTFILESIZE=-1
export HISTSIZE=-1
export HISTTIMEFORMAT="%F-%R "
```

`script` or `ttyrec` can record whole sessions, and command output should be saved to files.

Identifying the target:

| Command | Shows |
|---------|-------|
| `df` | Mounted file systems only |
| `lsblk -a` | All block devices, including unmounted |
| `losetup -l` | Loop devices and backing files |
| `blkid <device>` | UUID and type |

Check there is room for the image, and note hardware details (hdparm on physical disks).

---

### Choosing the Environment

Linux is a common acquisition platform: its tools are open source, which helps when the method must be explained and reproduced, and its kernel reads many file systems.

### What the History Settings Achieve

| Setting | Effect |
|---------|--------|
| `set -o history`, `shopt -s histappend` | Record commands and append, not overwrite |
| `HISTCONTROL=`, `HISTIGNORE=` | Remove filters that would skip commands |
| `HISTFILESIZE=-1`, `HISTSIZE=-1` | No truncation |
| `HISTTIMEFORMAT` | Timestamp each entry |

History records what was typed, not what came back. Saving command output to files, or recording the session with `script`, covers the other half. Legal or compliance requirements may demand more than this.

### Notes to Take Before Imaging

Device path, size, UUID and, on physical disks, manufacturer and serial number. Also confirm that the destination has room for an image as large as the whole source, not just the used space.

---

### Q1: Command to list all block devices?

lsblk

### Q2: Command showing all commands executed in a session?

history

### Insight

> [!TIP]
> Loop device names can differ between boots, so identify the target by size and record it each time.

### Common Struggles

> [!WARNING]
> - Relying on `df`, which hides the unmounted evidence device
> - Swapping source and destination

---

## Task 3: Creating a Forensic Image

**Room Objective:**  
Acquire a raw image.

### Key Learning

| Tool | Use |
|------|-----|
| dd | Basic raw copy |
| dc3dd | dd with hashing and logging |
| ddrescue | Damaged drives |
| FTK Imager, Guymager | GUI imaging, multiple formats |
| ewfacquire | Expert Witness (E01) images |

```bash
sudo dc3dd if=/dev/loop11 of=example1.img log=imaging_loop11.txt
```

`if` is the source, `of` the image, `log` the record. Confirm the image size matches.

---

### Raw Images and Container Formats

A raw image is an exact stream of the device's bytes and nearly every tool can read it, but it is as large as the source and carries no case details. Expert Witness (E01) images can store compression, metadata and checksums inside the file. `ddrescue` is for failing media, where getting as much data as possible matters more than a single clean pass.

---

### Q1: Complete the task

No answer needed.

### Insight

> [!TIP]
> The log file is part of the evidence package; keep it with the image.

---

## Task 4: Integrity Checking

**Room Objective:**  
Prove the copy equals the original.

### Key Learning

Hash both (MD5, SHA-1 or SHA-256) and compare; they must match. Re-check during the investigation.

```bash
sudo md5sum /dev/loop11
md5sum example1.img
```

---

### When Verification Happens

Hash the source and the image after acquisition, and hash the working copy again later in the investigation. Matching values show the copy equals the source; an unchanged value later shows analysis did not alter it. dc3dd can compute hashes while it copies, which ties the value to the moment of acquisition.

A mismatch means stop: find out whether the source changed (for example because it was mounted), the media has read errors or the copy was interrupted, and document it.

---

### Q1: MD5 of `/home/analyst/exercise.img`?

1f1da616156f73083521478c334841bb

### Insight

> [!TIP]
> One changed bit gives a completely different hash, which is what makes the comparison meaningful.

---

## Task 5: Other Types of Imaging

**Room Objective:**  
See other sources and verify the image is usable.

### Key Learning

Remote imaging over a network, USB images, and snapshots of Docker container file systems.

```bash
sudo mkdir -p /mnt/example1
sudo mount -o loop example1.img /mnt/example1
```

---

### Other Sources

Remote imaging acquires over the network when physical access is not possible. USB devices are imaged like any block device. A container snapshot captures a container's file system and configuration, which is useful but is not a sector-level image of a disk.

### Proving the Image Is Usable

Mounting the image on an empty directory and listing it shows the file system is intact. A correct hash proves fidelity; a successful mount proves you can work with it.

---

### Q1: Content of flag.txt inside exercise.img?

THM{mounttt-mounttt-me}

### Insight

> [!TIP]
> For evidential work add `ro` (for example `-o loop,ro`) so mounting cannot change the image; for ext file systems also avoid journal replay.

### Common Struggles

> [!WARNING]
> - Mounting read-write and changing the hash

---

## Task 6: Practical Exercise

**Room Objective:**  
Image a 1GB loop device and verify it.

### Q1: MD5 of the image?

1fab86e499934dda789c9c4aaf27101d

### Q2: Content of flag.txt?

THM{well-done-imaginggggggg}

> [!NOTE]
> **Explanation:** Identified the device with lsblk, imaged it, hashed it and mounted the image.

---

## Task 7: Conclusion

### Q1: Complete the task

No answer needed.

---

# Tools / Technologies Introduced

- dc3dd, lsblk, losetup, blkid, md5sum, mount, script

---

# Cheat Sheet

```bash
lsblk -a
sudo dc3dd if=<device> of=<image> log=<log>
md5sum <device> <image>
sudo mount -o loop,ro <image> <mountpoint>
```

---

# Reflection

The procedure is short; the care is in identifying the right device and recording everything.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Prefer SHA-256 and record both hashes with time and examiner
> - Rehearse imaging before it is needed
