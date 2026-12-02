# TryHackMe Room: Linux Logging for SOC

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Linux Log Analysis)  
**Difficulty:** Beginner  
**Status:** Completed  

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

**Explanation:**  
Found in the time sync entries in syslog.

---

### Q2: What is the kernel message from Yama in /var/log/syslog?

`Becoming mindful.`

**Explanation:**  
Filtered syslog for Yama.

---

### Insight

> Knowing what to exclude is half of filtering

---

### Common Struggles

- Expecting the same file names on every distribution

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

**Explanation:**  
The same source appears across different usernames.

---

### Q2: Which user was created and added to the "sudo" group?

`xerxes`

**Explanation:**  
Seen in the `useradd` and `usermod` lines.

---

### Insight

> `COMMAND=` lines show what was done with sudo

---

### Common Struggles

- Reading session lines and missing the SSH lines that hold the IP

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

**Explanation:**  
From the package installation entry.

---

### Q2: What is the flag you see in one of the users' bash history?

`THM{note_to_remember}`

**Explanation:**  
Each user's history file needs checking.

---

### Insight

> Absence from history proves nothing

---

### Common Struggles

- Treating Bash history as a complete record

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

**Explanation:**  
It starts a new program.

---

### Q2: Can a typical program open a file or create a process bypassing system calls? (Yea/Nay)

`Nay`

**Explanation:**  
The kernel mediates these actions.

---

### Insight

> Watching system calls sees what text logs never record

---

### Common Struggles

- Assuming Linux logs process creation by default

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

**Explanation:**  
First event under the `file_thmsecret` key.

---

### Q2: What is the original file name downloaded from GitHub via wget?

`naabu_2.3.5_linux_amd64.zip`

**Explanation:**  
From the URL in the `proc_wget` command line. Naabu is a port scanner.

---

### Q3: Which network range was scanned using the downloaded tool?

`192.168.50.0/24`

**Explanation:**  
Found in the scanner's command line.

---

### Insight

> `auid` keeps pointing at the original login even after `sudo`, which is what makes attribution possible

---

### Common Struggles

- Searching only one history file
- Mixing up `auid` and `uid`
- Forgetting `-i`, which makes `ausearch` output hard to read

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

- Forward logs off the host, since root can edit them
- Treat missing history as unknown, not as nothing happened
- Check audit rules exist before an incident
