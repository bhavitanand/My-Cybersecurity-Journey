<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-01-forensics-and-ir-linux-forensics.svg" alt="Linux Forensics banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Linux Forensics

**Path:** Stand-alone room (Digital Forensics)  
**Module Type:** Hands-on  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/linuxforensics"><img src="https://cdn-images.tryhackme.com/room-icons/5b1eb3e74900aa4cb2d28dca730e649a.png" width="110" alt="Linux Forensics room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/linuxforensics"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Accounts and groups")
    n1("System configuration")
    n2("Persistence points")
    n3("Logs")
    n4("User history")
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
  root((Linux Forensics))
    Introduction
      Objectives
    Linux Forensics
      Distributions
    OS and account information
      passwd, group, sudoers, logins
    System Configuration
      Host, time, network, processes
    Persistence mechanisms
      Cron, services, shell startup
    Evidence of Execution
      sudo, bash, vim history
    Log files
      syslog, auth.log, application logs
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Set scope: OS and account data, processes and schedules, logs, third-party applications.

---

### Why Linux Matters to an Investigator

An external attacker usually enters through a public server or a user's endpoint, and Linux can be either. Server compromises often have no interactive user to notice anything, so the artefacts carry the whole story.

---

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

> [!TIP]
> Check the distribution first: log names and paths differ (for example Red Hat family systems use `/var/log/secure` instead of `auth.log`).

### Common Struggles

> [!WARNING]
> - Assuming Ubuntu paths everywhere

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

---

### Reading a passwd Line

The seven fields are user name, password placeholder, UID, GID, description, home directory and shell. An `x` in the second field means the hash is in `/etc/shadow`. A shell such as `nologin` shows an account is not meant for interactive use, so one that suddenly has a real shell deserves a question. Group membership matters too: `adm` can read logs and `sudo` can elevate.

### What the Login Records Tell You

`wtmp` keeps the history of sessions with start, end and duration, `btmp` keeps failures, and `auth.log` gives the text detail, including which command was run through sudo and when the root session opened and closed.

---

### Q1: Which two users are members of group audio?

ubuntu,pulse

### Q2: UID of the account tryhackme?

1001

### Q3: How long did the session starting Sat Apr 16 20:10 last?

01:32

### Insight

> [!TIP]
> An account with UID 0 other than root, or a service account with a real shell, deserves immediate attention.

### Common Struggles

> [!WARNING]
> - Trying to `cat` wtmp or btmp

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

---

### Live Facts and Disk Facts

Hostname, time zone, interface configuration, hosts and resolver settings are files and can be read from an image. Current addresses, connections and processes exist only on a running machine. Collect the second group first. A `hosts` entry or a changed resolver can silently send traffic somewhere else, so check both when connections look odd.

---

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

> [!NOTE]
> **Explanation:** `netstat -natp` style output names the owning process; `ps` gives its full path.

### Insight

> [!TIP]
> Live state vanishes on reboot, so capture connections and processes first.

### Common Struggles

> [!WARNING]
> - Running netstat without root and getting no process names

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

---

### Why These Locations Persist

Each one is something the system or shell runs without being asked again: cron on a schedule, init scripts at boot, `.bashrc` at every new shell, `profile` files at login. A crontab line carries its schedule, the user it runs as and the command, so a root entry pointing at a writable script is a serious finding.

---

### Q1: History file size set for user ubuntu?

2000

### Insight

> [!TIP]
> On a real case also check per-user crontabs, `/etc/cron.*`, systemd units and timers, and SSH `authorized_keys`, which go beyond this room.

### Common Struggles

> [!WARNING]
> - Checking only root's startup files

---

## Task 6: Evidence of Execution

**Room Objective:**  
Reconstruct what was run.

### Key Learning

- sudo commands are logged in `auth.log` with the user and working directory
- Other commands are in each user's `~/.bash_history`, including root's
- `~/.viminfo` records files opened in Vim, command and search history

---

### Strength of Each History Source

| Source | Records | Can the user alter it? |
|--------|---------|------------------------|
| auth.log sudo lines | Time, user, directory, command | Needs root |
| bash history | Commands, usually without time | Yes |
| viminfo | Files and commands used in Vim | Yes |

Root's history must be checked separately from each user's.

---

### Q1: Command tryhackme used to install a package?

sudo apt-get install apache2

### Q2: Working directory when net-tools was installed?

/home/ubuntu

### Insight

> [!TIP]
> `auth.log` is timestamped and root-owned; bash history by default is neither timestamped nor protected from its owner.

### Common Struggles

> [!WARNING]
> - Treating an empty history as proof nothing ran

---

## Task 7: Log files

**Room Objective:**  
Use system and application logs.

### Key Learning

Logs sit in `/var/log`. `syslog` holds system messages (time, host, process, PID, message), `auth.log` holds users and authentication, including new users and group changes, and applications keep their own folders (`apache2`, `samba`, MySQL). Old logs rotate to `.1`, `.2` and so on, so search with `syslog*`.

---

### Logging Levels and Application Logs

How much syslog records depends on the configured level, so silence may mean nothing was logged rather than nothing happened. Web, database and file sharing services keep their own folders under `/var/log`, and for a public server these are often where the initial intrusion appears, while auth.log shows what happened after (new users, groups, privilege use).

---

### Q1: What was the machine's previous hostname?

tryhackme

> [!NOTE]
> **Explanation:** Older rotated logs still carry the old name on each line.

### Insight

> [!TIP]
> Rotated logs preserve history from before a change that the live configuration no longer shows.

### Common Struggles

> [!WARNING]
> - Searching only the current file
> - Forgetting compressed `.gz` rotations need `zcat` or `zgrep`

---

## Task 8: Conclusion

---

### Putting It in Order

A practical sequence is identity (release, hostname, time zone), accounts, live state, persistence, execution history, then logs. Each step narrows the time window used to search the next.

---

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

> [!IMPORTANT]
> - Forward auth logs off the host so they cannot be edited in place
> - Baseline cron, services and shell startup files
> - Image before running live commands where the case needs it
