<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-pre-security-legacy-04-linux-fundamentals.svg" alt="Linux Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Module: Linux Fundamentals

**Path:** Pre Security (Legacy)  
**Module Type:** Hands-on (VM)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/linuxfundamentalspart1"><img src="https://cdn-images.tryhackme.com/room-icons/linuxfundamentalspart1-1785241447142.png" width="56" alt="Linux Fundamentals Part 1" title="Linux Fundamentals Part 1"></a>
  <a href="https://tryhackme.com/room/linuxfundamentalspart3"><img src="https://cdn-images.tryhackme.com/room-icons/linuxfundamentalspart3-1785241447458.png" width="56" alt="Linux Fundamentals Part 3" title="Linux Fundamentals Part 3"></a>
  <a href="https://tryhackme.com/room/linuxfundamentalspart2vm"><img src="https://cdn-images.tryhackme.com/room-icons/772d6bdc9c2c2a557c4ab417eb8cf1a0230209edbc08238811392c94afea4534.png" width="56" alt="Linux Fundamentals Part 2" title="Linux Fundamentals Part 2"></a>
</p>
<!-- /viz:icons -->

---

## Summary

This module builds command-line literacy and system-level understanding of Linux: the file system, permissions and SSH, then processes, services and logs.

---

## Rooms in This Module

| Order | Room Name | Primary Focus | Status |
|-------|-----------|---------------|--------|
| 1 | Linux Fundamentals Part 1 | CLI & File System | ✔ |
| 2 | Linux Fundamentals Part 2 | Permissions & SSH | ✔ |
| 3 | Linux Fundamentals Part 3 | Processes & Logs | ✔ |

---

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Linux Fundamentals))
    Linux Fundamentals Part 1
      CLI & File System
    Linux Fundamentals Part 2
      Permissions & SSH
    Linux Fundamentals Part 3
      Processes & Logs
```

---
<!-- /viz:diagram -->

# Room Notes & Key Learnings

Linux is foundational in cybersecurity. A large percentage of servers, cloud infrastructure, and security tools operate on Linux-based systems.

This section builds command-line literacy and system-level understanding.

---

## Linux Fundamentals Part 1 – CLI & File System

### Core Concepts

- Terminal usage
- Directory structure
- File navigation
- Manual pages
- Basic commands

---

### Linux File System Hierarchy

Root directory: `/`

Key directories:

- `/bin` → Essential user binaries
- `/boot` → Boot loader files
- `/dev` → Device files
- `/etc` → Configuration files
- `/home` → User directories
- `/lib` → System libraries
- `/opt` → Optional software
- `/root` → Root user home
- `/tmp` → Temporary files
- `/usr` → User programs
- `/var` → Logs & variable data

Understanding `/etc`, `/var`, and `/home` is especially important for security analysis.

---

### Core Navigation Commands

| Command | Function |
|----------|-----------|
| `pwd` | Print working directory |
| `ls` | List files |
| `ls -la` | Show hidden files & permissions |
| `cd` | Change directory |
| `cat` | Display file contents |
| `clear` | Clear terminal |

Hidden files start with `.`

---

### Manual Pages

`man <command>`

Manual pages provide documentation for commands.

Example:

man ls

---

## Linux Fundamentals Part 2 – Permissions & SSH

### Users & Permissions

Linux permission structure:

-rwxr-xr–

Breakdown:
- First character → File type
- Next 3 → Owner permissions
- Next 3 → Group permissions
- Last 3 → Others permissions

Permission meanings:

- r → Read
- w → Write
- x → Execute

---

### Changing Permissions

`chmod`

Example:

chmod 755 script.sh

Numeric breakdown:
- 4 → Read
- 2 → Write
- 1 → Execute

7 = 4+2+1 (rwx)

---

### Ownership

`chown`

Example:

chown user:group file.txt

---

### SSH (Secure Shell)

Used for remote access.

ssh user@ip_address

Security relevance:
- SSH brute-force attacks
- Key-based authentication
- Log analysis via `/var/log/auth.log`

---

## Linux Fundamentals Part 3 – Processes & Logs

### Processes

Every running program is a process.

Key commands:

| Command | Function |
|----------|-----------|
| `ps` | List processes |
| `ps aux` | Detailed process list |
| `top` | Real-time process monitoring |
| `kill <PID>` | Terminate process |
| `systemctl` | Manage services |

---

### Services

Managed via:

systemctl status apache2
systemctl start apache2
systemctl stop apache2

Services may auto-start at boot.

Persistence mechanisms often abuse services.

---

### Log Files

Located in `/var/log`

Common logs:

- `/var/log/auth.log` → Authentication logs
- `/var/log/syslog` → System events
- `/var/log/apache2/` → Web logs

Log analysis is critical in SOC and DFIR.
