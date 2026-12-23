<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-10-linux-security-monitoring-03-linux-threat-detection-2.svg" alt="Linux Threat Detection 2 banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Linux Threat Detection 2

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Discovery and Cryptomining)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/linuxthreatdetection2"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1757085948571" width="110" alt="Linux Threat Detection 2 room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/linuxthreatdetection2"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room follows attackers **after they get in**: discovery, downloading tools and a cryptominer infection modelled on Dota3.

It covers:

- Discovery commands
- Context through process trees
- Ingress tool transfer
- "Hack and forget" motives
- The Dota3 chain from login to miner

> CPU and RAM checks early on often mean **mining**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Discovery Overview | Commands | ✔ |
| 3 | Detecting Discovery | Context | ✔ |
| 4 | Motivation for Attacks | Tool transfer | ✔ |
| 5 | Dota3: First Actions | Access and persistence | ✔ |
| 6 | Dota3: Miner Setup | Impact | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Discovery categories
- wget, curl, scp
- Staging in hidden temporary folders
- Miners, botnets and proxies

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Discovery commands")
    n1("Download tools")
    n2("Hide in temp folders")
    n3("Miner, bot or proxy")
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
  root((Linux Threat Detection 2))
    Introduction
      Room goals
    Discovery Overview
      Commands
    Detecting Discovery
      Context
    Motivation for Attacks
      Tool transfer
    Dota3 First Actions
      Access and persistence
    Dota3 Miner Setup
      Impact
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Discovery Overview

**Room Objective:**  
Run and recognise discovery commands.

---

### Key Learning

- Discovery covers OS, users, processes, network and sandbox
- The same commands as administrators use
- `whoami` from a service is a strong signal

---

| Goal | Commands |
|-----|----------|
| OS and files | `uname -a`, `lsb_release -a`, `env` |
| Users | `id`, `whoami`, `w`, `last`, `cat /etc/passwd` |
| Processes and network | `ps aux`, `ss -tnlp`, `ip a` |
| Cloud or sandbox | `systemd-detect-virt`, `lsmod`, `uptime` |

---

Botnets run these automatically, so they tend to arrive as a fast burst right after login.

---

### Q1: Run systemd-detect-virt to detect the system's cloud. What is the command's output?

`Amazon`

> [!NOTE]
> **Explanation:**  
> The VM runs on Amazon's platform.

---

### Q2: What is the full path to the detected antimalware binary?

`/var/lib/ultrasec/malscan`

> [!NOTE]
> **Explanation:**  
> Found in the `ps aux` output.

---

### Insight

> [!TIP]
> Speed suggests a script rather than a person

---

### Common Struggles

> [!WARNING]
> - Forgetting cloud and sandbox checks are discovery too

---

## Task 3: Detecting Discovery

**Room Objective:**  
Investigate an alert for a spike of discovery commands.

---

### Key Learning

- Find the parent before judging
- Scripts can run many commands quickly
- Read the script to judge intent

---

```bash
ausearch -i -x hostname
ausearch -i --pid <ppid>
ausearch -i --ppid <script pid>
```

The same command may be an administrator, a monitoring tool or an attacker. The parent decides.

---

A troubleshooting script and an attacker script can run identical commands, so the script path, owner and contents decide.

---

### Q1: What is the path of the script that initiated the "hostname" command?

`/home/itsupport/debug.sh`

> [!NOTE]
> **Explanation:**  
> The parent of the `hostname` process.

---

### Q2: What was the last Discovery command launched by the script?

`ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu`

> [!NOTE]
> **Explanation:**  
> Last child process in time order.

---

### Q3: Looking at the script content, what's the email of the script author?

`greg@tryhackme.thm`

> [!NOTE]
> **Explanation:**  
> Written in the script, which points to troubleshooting use that needs confirming.

---

### Insight

> [!TIP]
> Ask the owner before calling it malicious

---

### Common Struggles

> [!WARNING]
> - Skipping the script's contents

---

## Task 4: Motivation for Attacks

**Room Objective:**  
Find how files were brought onto the host.

---

### Key Learning

- Downloads by wget, curl or scp
- Check domain, path and file type
- `scp` from outside appears as a login

---

Opportunistic attacks usually install a **miner**, join a **botnet** or use the host as a **proxy**.

```bash
ausearch -i -x wget
ausearch -i -x curl
ausearch -i -x scp
```

If the attacker pushes a file with `scp` from their own machine, the victim shows an SSH login and no transfer command.

---

Check the domain, the destination path and the file type together. A vendor domain saving a package is different from a script landing in `/var/tmp`.

---

### Q1: From which domain was the Elastic agent downloaded?

`artifacts.elastic.co`

> [!NOTE]
> **Explanation:**  
> The vendor's own domain, so likely legitimate.

---

### Q2: What is the full path to the downloaded "helper.sh" script?

`/var/tmp/helper.sh`

> [!NOTE]
> **Explanation:**  
> From the output path in the command.

---

### Q3: Which of the downloaded files is more likely to be malicious: the one downloaded with curl or wget?

`curl`

> [!NOTE]
> **Explanation:**  
> A script into a temporary folder, compared with a known vendor package.

---

### Insight

> [!TIP]
> Where it was saved says a lot about why

---

### Common Struggles

> [!WARNING]
> - Expecting an scp upload to appear as a command on the victim

---

## Task 5: Dota3: First Actions

**Room Objective:**  
Trace the start of the infection.

---

### Key Learning

- Brute force, discovery, persistence by password and key
- CPU checks suggest mining
- Key replacement locks others out

---

Dota3 brute forces SSH, then checks CPU and memory, changes the user's password and replaces SSH keys (its key comment is `mdrfckr`).

```bash
grep Accepted /home/ubuntu/scenario/auth.log
ausearch -i -if /home/ubuntu/scenario/audit.log
```

---

Hardware checks come early because mining is only worth it on a capable machine.

---

### Q1: Which IP address managed to brute-force the exposed SSH?

`45.9.148.125`

> [!NOTE]
> **Explanation:**  
> Accepted login after repeated failures.

---

### Q2: Which command did the attacker use to list the last logged-in users?

`last`

> [!NOTE]
> **Explanation:**  
> Seen in the audit log.

---

### Q3: Which three EDR processes did the attacker look for with "egrep"?

`ds_agent,falcon,sentinel`

> [!NOTE]
> **Explanation:**  
> Checking for security tools before continuing.

---

### Insight

> [!TIP]
> Attackers lock out competitors as well as owners

---

### Common Struggles

> [!WARNING]
> - Treating the password change as an admin action

---

## Task 6: Dota3: Miner Setup

**Room Objective:**  
Follow the transfer, scan and miner launch.

---

### Key Learning

- Hidden temp folder, internal scan, miner with `nohup`
- The archive is uploaded over SSH
- The scanner looks for more victims

---

The documented Dota3 pattern: upload an archive by SCP, unpack into a hidden folder under `/tmp`, scan the internal network for SSH, then run the miner with `nohup` so it survives logout.

---

### Q1: What is the name of the malicious archive that was transferred via SCP?

`kernupd.tar.gz`

> [!NOTE]
> **Explanation:**  
> A name resembling a kernel update.

---

### Q2: What was the full command line of the cryptominer launch?

`nohup /tmp/.apt/kernupd/kernupd`

> [!NOTE]
> **Explanation:**  
> Run from a hidden folder.

---

### Q3: Which IP address range did the attacker scan for an exposed SSH?

`10.10.12.1-10.10.12.10`

> [!NOTE]
> **Explanation:**  
> Targets in the scan commands.

---

### Insight

> [!TIP]
> Changing the password and keys also locks the real owner out, so that complaint can be the first alert

---

### Common Struggles

> [!WARNING]
> - Reading the live log instead of the scenario log with `-if`
> - Expecting a transfer command for every uploaded file
> - Calling all downloads malicious

---

# Tools / Technologies Introduced

- auditd, ausearch
- wget, curl, scp

---

# Dota3 Detection Cheat Sheet

| Stage | Signal |
|------|--------|
| Access | Password login from external IP |
| Discovery | `lscpu`, `free -m`, `last` |
| Persistence | New SSH key, password change |
| Tooling | Hidden folder in `/tmp` |
| Impact | `nohup` miner, internal SSH scan |

---

# Reflection

Seeing a whole infection in order made each small command meaningful.

> **Brute Force → Discovery → Persist → Mine**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Isolate the host, since it scans for others
> - Check every address in the scanned range for logins
> - Rebuilding is safer than only deleting the miner
