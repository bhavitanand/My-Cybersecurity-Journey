<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-10-linux-security-monitoring-02-linux-threat-detection-1.svg" alt="Linux Threat Detection 1 banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Linux Threat Detection 1

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Initial Access Detection)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/linuxthreatdetection1"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1757085920858" width="110" alt="Linux Threat Detection 1 room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/linuxthreatdetection1"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Exposed SSH or web app")
    n1("Login or exploit")
    n2("Shell")
    n3("Walk the process tree")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Linux Threat Detection 1))
    Introduction
      Room goals
    Initial Access via SSH
      Risks
    Detecting SSH Attacks
      auth.log
    Initial Access via Services
      Web logs
    Detecting Service Breach
      Process trees
    Advanced Initial Access
      Supply chain
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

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

> [!NOTE]
> **Explanation:**  
> The earliest accepted login for that user.

---

### Q2: Did the ubuntu user use SSH keys instead of a password for the above found date? (Yea/Nay)

`Yea`

> [!NOTE]
> **Explanation:**  
> The line shows `Accepted publickey`.

---

### Insight

> [!TIP]
> A successful key login is not automatically legitimate

---

### Common Struggles

> [!WARNING]
> - Only watching password logins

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

> [!NOTE]
> **Explanation:**  
> Date of the first burst of failures.

---

### Q2: Which four users did the botnet attempt to breach?

`root, roy, sol, user`

> [!NOTE]
> **Explanation:**  
> Usernames in the failed attempts.

---

### Q3: Which IP managed to breach the root user?

`91.224.92.79`

> [!NOTE]
> **Explanation:**  
> An accepted password for root after the failures.

---

### Insight

> [!TIP]
> Context makes a login good or bad

---

### Common Struggles

> [!WARNING]
> - Judging by one field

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

> [!NOTE]
> **Explanation:**  
> In the injected command in `/var/log/nginx/access.log`.

---

### Q2: Looking inside the opened file, what's the flag you see there?

`THM{i_am_vulnerable!}`

> [!NOTE]
> **Explanation:**  
> Read from the file itself.

---

### Insight

> [!TIP]
> A 500 followed by a 200 can mean the syntax was fixed

---

### Common Struggles

> [!WARNING]
> - Reading only the successful requests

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

> [!NOTE]
> **Explanation:**  
> From the `whoami` event.

---

### Q2: Moving up the tree, what is the PID of the TryPingMe app?

`577`

> [!NOTE]
> **Explanation:**  
> Reached by following parents upwards.

---

### Q3: Which program did the attacker use to open a reverse shell?

`Python`

> [!NOTE]
> **Explanation:**  
> Seen among the app's child processes.

---

### Insight

> [!TIP]
> The tree answers "why did this run?"

---

### Common Struggles

> [!WARNING]
> - Mixing up `pid` and `ppid`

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

> [!NOTE]
> **Explanation:**  
> The trusted software itself has been altered.

---

### Q2: Which detection method can you use to detect a variety of Initial Access techniques?

`Process Tree Analysis`

> [!NOTE]
> **Explanation:**  
> It shows where activity started, whatever the entry point.

---

### Insight

> [!TIP]
> A web application running `whoami` is rarely normal behaviour

---

### Common Struggles

> [!WARNING]
> - Confusing `--pid` with `--ppid`
> - Stopping one level up the tree
> - Judging a login only by whether it succeeded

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

> [!IMPORTANT]
> - Disable password SSH where keys can be used
> - Fix the injection, not only block the IP
> - Check what the service account can read
