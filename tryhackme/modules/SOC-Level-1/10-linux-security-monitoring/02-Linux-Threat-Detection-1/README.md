# TryHackMe Room: Linux Threat Detection 1

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Initial Access Detection)  
**Difficulty:** Intermediate  
**Status:** Completed  

---

# Summary

This room detects **Initial Access** on Linux: SSH brute force, exploited services and less direct routes.

It covers:

- SSH keys and passwords
- Telling a good login from a bad one
- Command injection in web logs
- Process tree analysis with auditd
- Human-led and supply chain access

> When the cause is unknown, **follow the parent process**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Initial Access via SSH | Risks | ✔ |
| 3 | Detecting SSH Attacks | auth.log | ✔ |
| 4 | Initial Access via Services | Web logs | ✔ |
| 5 | Detecting Service Breach | Process trees | ✔ |
| 6 | Advanced Initial Access | Supply chain | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- External Remote Services and T1190
- Login red flags
- Walking a process tree

---

# Room Notes & Task Breakdown

---

## Task 2: Initial Access via SSH

**Room Objective:**  
See why exposed SSH is risky.

---

### Key Learning

- SSH is entered with a stolen key or a guessed password
- Leaked keys and weak passwords are the usual causes
- Check `auth.log` for accepted logins

---

Attackers use a **stolen key** (leaked in a repository, automation server or from an infected laptop) or a **guessed password** (weak or temporary passwords left in place).

```bash
grep sshd /var/log/auth.log
```

---

Key authentication is stronger, but a leaked private key works just as well for an attacker, so an accepted key from a new source still needs checking.

---

### Q1: When did the ubuntu user log in via SSH for the first time?

`2024-10-22`

**Explanation:**  
The earliest accepted login for that user.

---

### Q2: Did the ubuntu user use SSH keys instead of a password for the above found date? (Yea/Nay)

`Yea`

**Explanation:**  
The line shows `Accepted publickey`.

---

### Insight

> A successful key login is not automatically legitimate

---

### Common Struggles

- Only watching password logins

---

## Task 3: Detecting SSH Attacks

**Room Objective:**  
Find a brute force that succeeded.

---

### Key Learning

- Check method, source, time and history
- Password logins from outside deserve attention
- Failures before success indicate guessing

---

```bash
grep -E 'Accepted' /var/log/auth.log
```

Red flags: password authentication, an external IP and an unusual time. Then check who owns the account, the IP's reputation, any failures before the success and what happened afterwards.

---

An automation account at the exact top of the hour from an internal IP is expected. A person's account with a password from an external IP at night is not.

---

### Q1: When did the SSH password brute force start?

`2025-08-21`

**Explanation:**  
Date of the first burst of failures.

---

### Q2: Which four users did the botnet attempt to breach?

`root, roy, sol, user`

**Explanation:**  
Usernames in the failed attempts.

---

### Q3: Which IP managed to breach the root user?

`91.224.92.79`

**Explanation:**  
An accepted password for root after the failures.

---

### Insight

> Context makes a login good or bad

---

### Common Struggles

- Judging by one field

---

## Task 4: Initial Access via Services

**Room Objective:**  
Spot exploitation of the TryPingMe web app.

---

### Key Learning

- Any exposed application can lead to the host
- Command injection shows in parameters
- Application logs may not show success

---

TryPingMe puts user input into `ping -c 2 <input>` without filtering, which is **command injection**:

```text
GET /ping?host=whoami    500
GET /ping?host=;whoami   200
GET /ping?host=;ls       200
```

The semicolon ends the ping command and starts the attacker's own. Application logs help, but rarely tell the whole story.

---

Application logs give the request. They do not say whether it worked in the way the attacker wanted, so status codes and host evidence are needed too.

---

### Q1: What is the path to the Python file the attacker attempted to open?

`/opt/trypingme/main.py`

**Explanation:**  
In the injected command in `/var/log/nginx/access.log`.

---

### Q2: Looking inside the opened file, what's the flag you see there?

`THM{i_am_vulnerable!}`

**Explanation:**  
Read from the file itself.

---

### Insight

> A 500 followed by a 200 can mean the syntax was fixed

---

### Common Struggles

- Reading only the successful requests

---

## Task 5: Detecting Service Breach

**Room Objective:**  
Trace a command back to the application that ran it.

---

### Key Learning

- `--pid` goes up, `--ppid` lists children
- `-x` finds by command name
- Walk up until the origin is clear

---

```bash
ausearch -i -x whoami        # find the suspicious command
ausearch -i --pid <ppid>     # move up to the parent
ausearch -i --ppid <pid>     # list everything that parent started
```

---

Walking up ends at the process started by the system, and the one just below it is usually the application that was abused.

---

### Q1: What is the PPID of the suspicious whoami command?

`1018`

**Explanation:**  
From the `whoami` event.

---

### Q2: Moving up the tree, what is the PID of the TryPingMe app?

`577`

**Explanation:**  
Reached by following parents upwards.

---

### Q3: Which program did the attacker use to open a reverse shell?

`Python`

**Explanation:**  
Seen among the app's child processes.

---

### Insight

> The tree answers "why did this run?"

---

### Common Struggles

- Mixing up `pid` and `ppid`

---

## Task 6: Advanced Initial Access

**Room Objective:**  
Know the routes that do not start with a login.

---

### Key Learning

- Bad packages, copied scripts and compromised dependencies
- Typosquatted packages catch typing errors
- Process trees still reveal the activity

---

- Piping a script from a forum straight into `bash`
- Mistyping a package name and installing a malicious one
- Supply chain compromise, such as the XZ Utils backdoor or the tj-actions breach

---

### Q1: Which Initial Access technique is likely used if a trusted app suddenly runs malicious commands?

`Supply Chain Compromise`

**Explanation:**  
The trusted software itself has been altered.

---

### Q2: Which detection method can you use to detect a variety of Initial Access techniques?

`Process Tree Analysis`

**Explanation:**  
It shows where activity started, whatever the entry point.

---

### Insight

> A web application running `whoami` is rarely normal behaviour

---

### Common Struggles

- Confusing `--pid` with `--ppid`
- Stopping one level up the tree
- Judging a login only by whether it succeeded

---

# Tools / Technologies Introduced

- auditd, ausearch
- Nginx access logs

---

# Initial Access Cheat Sheet

| Entry | Evidence |
|------|----------|
| SSH | Failures then `Accepted password` |
| Web app | Commands in parameters |
| Any | Process tree back to its origin |

---

# Reflection

The web log showed what was typed, and the process tree showed that it actually ran.

> **Trigger → Parent → Origin**

### From a SOC / DFIR POV

- Disable password SSH where keys can be used
- Fix the injection, not only block the IP
- Check what the service account can read
