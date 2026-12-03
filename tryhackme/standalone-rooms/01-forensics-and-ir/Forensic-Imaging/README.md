# TryHackMe Room: Forensic Imaging

**Path:** Stand-alone room (Digital Forensics, disk image analysis)  
**Module Type:** Hands-on  
**Difficulty:** Easy  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Key Learning

Imaging preserves the original, supports legal use and underpins chain of custody.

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

### Q1: Command to list all block devices?

lsblk

### Q2: Command showing all commands executed in a session?

history

### Insight

Loop device names can differ between boots, so identify the target by size and record it each time.

### Common Struggles

- Relying on `df`, which hides the unmounted evidence device
- Swapping source and destination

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

### Q1: Complete the task

No answer needed.

### Insight

The log file is part of the evidence package; keep it with the image.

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

### Q1: MD5 of `/home/analyst/exercise.img`?

1f1da616156f73083521478c334841bb

### Insight

One changed bit gives a completely different hash, which is what makes the comparison meaningful.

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

### Q1: Content of flag.txt inside exercise.img?

THM{mounttt-mounttt-me}

### Insight

For evidential work add `ro` (for example `-o loop,ro`) so mounting cannot change the image; for ext file systems also avoid journal replay.

### Common Struggles

- Mounting read-write and changing the hash

---

## Task 6: Practical Exercise

**Room Objective:**  
Image a 1GB loop device and verify it.

### Q1: MD5 of the image?

1fab86e499934dda789c9c4aaf27101d

### Q2: Content of flag.txt?

THM{well-done-imaginggggggg}

**Explanation:** Identified the device with lsblk, imaged it, hashed it and mounted the image.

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

- Prefer SHA-256 and record both hashes with time and examiner
- Rehearse imaging before it is needed
