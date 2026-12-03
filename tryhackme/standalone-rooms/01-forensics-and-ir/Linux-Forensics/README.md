# TryHackMe Room: Linux Forensics

**Path:** Stand-alone room (Digital Forensics)  
**Module Type:** Hands-on  
**Difficulty:** Medium  
**Status:** Completed  

---

# Summary

Linux dominates servers, and public-facing servers are one of the two usual ways into an enterprise. This room shows where to find system and account facts, live state, persistence, evidence of execution and logs on an Ubuntu host. Unlike Windows there is no registry: the evidence is files.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Linux Forensics | Distributions | ✔ |
| 3 | OS and account information | passwd, group, sudoers, logins | ✔ |
| 4 | System Configuration | Host, time, network, processes | ✔ |
| 5 | Persistence mechanisms | Cron, services, shell startup | ✔ |
| 6 | Evidence of Execution | sudo, bash, vim history | ✔ |
| 7 | Log files | syslog, auth.log, application logs | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Text and binary evidence files
- Account and privilege files
- Live versus on-disk information
- Persistence locations
- Per-user history files
- Log rotation

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Set scope: OS and account data, processes and schedules, logs, third-party applications.

### Q1: Go through the objectives

No answer needed.

---

## Task 2: Linux Forensics

**Room Objective:**  
Know where Linux appears.

### Key Learning

Linux runs web servers, phones and car systems because it is open-source, lightweight and modular. Distributions include Ubuntu, Red Hat, Arch, openSUSE, Mint, CentOS and Debian, with differences from cosmetic to significant. The room uses Ubuntu.

### Q1: Identify the distribution logos

No answer needed.

### Insight

Check the distribution first: log names and paths differ (for example Red Hat family systems use `/var/log/secure` instead of `auth.log`).

### Common Struggles

- Assuming Ubuntu paths everywhere

---

## Task 3: OS and account information

**Room Objective:**  
Identify the system and its users.

### Key Learning

| File | Contents | Read with |
|------|----------|-----------|
| `/etc/os-release` | Distribution and version | `cat` |
| `/etc/passwd` | Seven fields: name, password flag, UID, GID, description, home, shell | `cat /etc/passwd \| column -t -s :` |
| `/etc/shadow` | Password hashes (`x` in passwd points here) | root |
| `/etc/group` | Groups and members | `cat` |
| `/etc/sudoers` | Who may elevate | root |
| `/var/log/wtmp` | Login history (binary) | `last -f` |
| `/var/log/btmp` | Failed logins (binary) | `last -f` |
| `/var/log/auth.log` | Authentication and sudo events | `tail`, `less`, `grep` |

Human accounts start at UID 1000.

### Q1: Which two users are members of group audio?

ubuntu,pulse

### Q2: UID of the account tryhackme?

1001

### Q3: How long did the session starting Sat Apr 16 20:10 last?

01:32

### Insight

An account with UID 0 other than root, or a service account with a real shell, deserves immediate attention.

### Common Struggles

- Trying to `cat` wtmp or btmp

---

## Task 4: System Configuration

**Room Objective:**  
Record host identity, time and network state.

### Key Learning

| Item | Source |
|------|--------|
| Hostname | `/etc/hostname` |
| Time zone | `/etc/timezone` |
| Interfaces | `/etc/network/interfaces`, `ip a` (live) |
| Connections and listeners | `netstat` (live) |
| Processes | `ps` (live) |
| Local name overrides | `/etc/hosts` |
| DNS servers | `/etc/resolv.conf` |

### Q1: Hostname of the VM?

Linux4n6

### Q2: Time zone?

Asia/Karachi

### Q3: Which program listens on 127.0.0.1:5901?

Xtigervnc

### Q4: Full path of that program?

/usr/bin/Xtigervnc

### Q5: Read the man pages for the flags used

No answer needed.

**Explanation:** `netstat -natp` style output names the owning process; `ps` gives its full path.

### Insight

Live state vanishes on reboot, so capture connections and processes first.

### Common Struggles

- Running netstat without root and getting no process names

---

## Task 5: Persistence mechanisms

**Room Objective:**  
Find what would survive a reboot.

### Key Learning

| Location | Runs |
|----------|------|
| `/etc/crontab` | Scheduled commands with interval, user and command |
| `/etc/init.d` | Services at boot |
| `~/.bashrc` | When a user's shell starts |
| `/etc/bash.bashrc`, `/etc/profile` | System-wide shell startup |

### Q1: History file size set for user ubuntu?

2000

### Insight

On a real case also check per-user crontabs, `/etc/cron.*`, systemd units and timers, and SSH `authorized_keys`, which go beyond this room.

### Common Struggles

- Checking only root's startup files

---

## Task 6: Evidence of Execution

**Room Objective:**  
Reconstruct what was run.

### Key Learning

- sudo commands are logged in `auth.log` with the user and working directory
- Other commands are in each user's `~/.bash_history`, including root's
- `~/.viminfo` records files opened in Vim, command and search history

### Q1: Command tryhackme used to install a package?

sudo apt-get install apache2

### Q2: Working directory when net-tools was installed?

/home/ubuntu

### Insight

`auth.log` is timestamped and root-owned; bash history by default is neither timestamped nor protected from its owner.

### Common Struggles

- Treating an empty history as proof nothing ran

---

## Task 7: Log files

**Room Objective:**  
Use system and application logs.

### Key Learning

Logs sit in `/var/log`. `syslog` holds system messages (time, host, process, PID, message), `auth.log` holds users and authentication, including new users and group changes, and applications keep their own folders (`apache2`, `samba`, MySQL). Old logs rotate to `.1`, `.2` and so on, so search with `syslog*`.

### Q1: What was the machine's previous hostname?

tryhackme

**Explanation:** Older rotated logs still carry the old name on each line.

### Insight

Rotated logs preserve history from before a change that the live configuration no longer shows.

### Common Struggles

- Searching only the current file
- Forgetting compressed `.gz` rotations need `zcat` or `zgrep`

---

## Task 8: Conclusion

### Q1: Check the cheat sheet

No answer needed.

---

# Tools / Technologies Introduced

- cat, column, last, grep, netstat, ps, ip

---

# Cheat Sheet

```bash
cat /etc/os-release
cat /etc/passwd | column -t -s :
last -f /var/log/wtmp
grep -a COMMAND /var/log/auth.log*
netstat -natp
cat /etc/crontab
```

---

# Reflection

The answers came from plain files, which makes Linux triage quick but also makes tampering easy for anyone with root.

### From a SOC / DFIR POV

- Forward auth logs off the host so they cannot be edited in place
- Baseline cron, services and shell startup files
- Image before running live commands where the case needs it
