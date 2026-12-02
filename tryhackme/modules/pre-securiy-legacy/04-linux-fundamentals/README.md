# TryHackMe Module: Linux Fundamentals

**Path:** Pre Security (Legacy)  
**Module Type:** Hands-on (VM)  
**Difficulty:** Beginner  
**Status:** Completed  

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

# Room Notes & Key Learnings

Linux is foundational in cybersecurity. A large percentage of servers, cloud infrastructure, and security tools operate on Linux-based systems.

This section builds command-line literacy and system-level understanding.

---

## 🔹 Linux Fundamentals Part 1 – CLI & File System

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

## 🔹 Linux Fundamentals Part 2 – Permissions & SSH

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

## 🔹 Linux Fundamentals Part 3 – Processes & Logs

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
