<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-10-linux-security-monitoring-01-linux-logging-for-soc.svg" alt="Linux Logging for SOC banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Linux Logging for SOC

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Linux Log Analysis)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/linuxloggingforsoc"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1757000500308" width="110" alt="Linux Logging for SOC room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/linuxloggingforsoc"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers the **Linux logs a SOC analyst relies on**: text logs, authentication logs, shell history and runtime monitoring with auditd.

It covers:

- Reading and filtering `/var/log`
- Authentication and user management events
- Package, application and Bash history logs
- System calls
- Searching auditd with `ausearch`

> Linux logs are plain text, but the useful lines must be **filtered out**

My earlier notes on the Linux command line are under [Linux Fundamentals](../../../Cyber-Security-101/02-linux-fundamentals).

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Working With Text Logs | syslog and grep | ✔ |
| 3 | Authentication Logs | auth.log | ✔ |
| 4 | Common Linux Logs | System, app, history | ✔ |
| 5 | Runtime Monitoring | System calls | ✔ |
| 6 | Using Auditd | ausearch | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- `/var/log` layout
- Limits of Bash history
- `execve` and other system calls
- `auid` against `uid`
- `ppid` and `pid`

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Activity")
    n1("auth.log and syslog")
    n2("auditd syscalls")
    n3("auid, pid, ppid")
    n4("Process tree")
    n0 --> n1
    n0 --> n2
    n2 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c2
    class n3 c3
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Linux Logging for SOC))
    Introduction
      Room goals
    Working With Text Logs
      syslog and grep
    Authentication Logs
      auth.log
    Common Linux Logs
      System, app, history
    Runtime Monitoring
      System calls
    Using Auditd
      ausearch
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Working With Text Logs

**Room Objective:**  
Find and filter events in text logs.

---

### Key Learning

- Logs in `/var/log` are mostly plain text
- `grep` is the filter

---

Most logs are in `/var/log`. They have no event IDs or strict format, and distributions differ in what they record and where.

```bash
cat /var/log/syslog | grep CRON
grep -v CRON /var/log/syslog
grep -R -E "auth|login|session" /var/log
```

---

With no event IDs, I search by words, program names and users. `grep -v` removes noise such as cron entries, which is often as useful as matching.

---

### Q1: Which time server domain did the VM contact to sync its time?

`ntp.ubuntu.com`

> [!NOTE]
> **Explanation:**  
> Found in the time sync entries in syslog.

---

### Q2: What is the kernel message from Yama in /var/log/syslog?

`Becoming mindful.`

> [!NOTE]
> **Explanation:**  
> Filtered syslog for Yama.

---

### Insight

> [!TIP]
> Knowing what to exclude is half of filtering

---

### Common Struggles

> [!WARNING]
> - Expecting the same file names on every distribution

---

## Task 3: Authentication Logs

**Room Objective:**  
Track logins and account changes.

---

### Key Learning

- `auth.log` or `secure`: logins, sudo, user changes
- `session opened` marks logins
- `useradd` and `usermod` mark account changes

---

`/var/log/auth.log` (`/var/log/secure` on RHEL) records logins, sudo use and account changes.

```bash
grep -E 'session opened|session closed' /var/log/auth.log
grep sshd /var/log/auth.log | grep -E 'Accepted|Failed'
grep -E '(passwd|useradd|usermod|userdel)\[' /var/log/auth.log
grep 'COMMAND=' /var/log/auth.log
```

An SSH line gives the result, method, user and source IP:

```text
Accepted publickey for bob from 10.19.92.18 port 55050 ssh2
```

---

SSH lines state the result, the method, the user and the source, so a handful of `grep` patterns answers most login questions.

---

### Q1: Which IP address failed to log in on multiple users via SSH?

`10.14.94.82`

> [!NOTE]
> **Explanation:**  
> The same source appears across different usernames.

---

### Q2: Which user was created and added to the "sudo" group?

`xerxes`

> [!NOTE]
> **Explanation:**  
> Seen in the `useradd` and `usermod` lines.

---

### Insight

> [!TIP]
> `COMMAND=` lines show what was done with sudo

---

### Common Struggles

> [!WARNING]
> - Reading session lines and missing the SSH lines that hold the IP

---

## Task 4: Common Linux Logs

**Room Objective:**  
Know the other sources and their limits.

---

### Key Learning

- Package, application and history files add context
- History is easy to avoid

---

| Log | Contents |
|----|---------|
| `kern.log` | Kernel messages |
| `syslog` / `messages` | General events |
| `dpkg.log`, `apt` | Packages on Debian based systems |
| `dnf.log`, `yum.log` | Packages on RHEL based systems |
| Application logs | For example `/var/log/nginx/access.log` |

`~/.bash_history` records typed commands per user, written at logout. It misses non-interactive commands, and can be avoided with a leading space, a script file or another shell.

---

Package logs show when a tool was installed, which can date an attacker's activity.

---

### Q1: According to the VM's package manager logs, which version of unzip was installed on the system?

`6.0-28ubuntu4.1`

> [!NOTE]
> **Explanation:**  
> From the package installation entry.

---

### Q2: What is the flag you see in one of the users' bash history?

`THM{note_to_remember}`

> [!NOTE]
> **Explanation:**  
> Each user's history file needs checking.

---

### Insight

> [!TIP]
> Absence from history proves nothing

---

### Common Struggles

> [!WARNING]
> - Treating Bash history as a complete record

---

## Task 5: Runtime Monitoring

**Room Objective:**  
Understand why default logs are not enough.

---

### Key Learning

- Runtime events need extra tooling
- Everything passes through system calls

---

By default Linux does not log process creation, file changes or network activity. Programs request these through **system calls**, so tools that watch system calls see them.

---

`execve` for programs, `openat` for files and network calls for connections are what monitoring tools hook, which is why they are hard to bypass.

---

### Q1: Which Linux system call is commonly used to execute a program?

`execve`

> [!NOTE]
> **Explanation:**  
> It starts a new program.

---

### Q2: Can a typical program open a file or create a process bypassing system calls? (Yea/Nay)

`Nay`

> [!NOTE]
> **Explanation:**  
> The kernel mediates these actions.

---

### Insight

> [!TIP]
> Watching system calls sees what text logs never record

---

### Common Struggles

> [!WARNING]
> - Assuming Linux logs process creation by default

---

## Task 6: Using Auditd

**Room Objective:**  
Follow a threat actor through audit logs.

---

### Key Learning

- `ausearch -i -k <key>` finds tagged events
- Keys are set by audit rules
- Add `-i` for readable output

---

Rules live in `/etc/audit/rules.d/`, events in `/var/log/audit/audit.log`. Rules are kept selective because logging everything buries the signal.

```bash
ausearch -i -k proc_wget
ausearch -i -k file_sshconf
```

| Field | Meaning |
|------|---------|
| `auid` | Account that originally logged in |
| `uid` | Account running the command |
| `pid`, `ppid` | Process and parent |
| `exe` | Binary path |
| `key` | Rule tag |

Alternatives include Sysmon for Linux, Falco, Osquery and EDR agents.

---

### Q1: When was the secret.thm file opened for the first time?

`08/13/25 18:36:54`

> [!NOTE]
> **Explanation:**  
> First event under the `file_thmsecret` key.

---

### Q2: What is the original file name downloaded from GitHub via wget?

`naabu_2.3.5_linux_amd64.zip`

> [!NOTE]
> **Explanation:**  
> From the URL in the `proc_wget` command line. Naabu is a port scanner.

---

### Q3: Which network range was scanned using the downloaded tool?

`192.168.50.0/24`

> [!NOTE]
> **Explanation:**  
> Found in the scanner's command line.

---

### Insight

> [!TIP]
> `auid` keeps pointing at the original login even after `sudo`, which is what makes attribution possible

---

### Common Struggles

> [!WARNING]
> - Searching only one history file
> - Mixing up `auid` and `uid`
> - Forgetting `-i`, which makes `ausearch` output hard to read

---

# Tools / Technologies Introduced

- grep
- auditd, ausearch

---

# Linux Logging Cheat Sheet

| Question | Source |
|---------|--------|
| Who logged in? | `auth.log` |
| What was installed? | Package logs |
| What did a user type? | Bash history |
| What actually ran? | auditd |

---

# Reflection

No single file answered everything. The scan only became clear from audit logs.

> **auth.log → history → auditd**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Forward logs off the host, since root can edit them
> - Treat missing history as unknown, not as nothing happened
> - Check audit rules exist before an incident
