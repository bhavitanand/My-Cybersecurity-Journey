<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-09-windows-security-monitoring-01-windows-logging-for-soc.svg" alt="Windows Logging for SOC banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Windows Logging for SOC

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Windows Log Analysis)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/windowsloggingforsoc"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1748608724312" width="110" alt="Windows Logging for SOC room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/windowsloggingforsoc"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers the **Windows logs a SOC analyst reads most**: Security, Sysmon and PowerShell history, and how to link events into one story.

It covers:

- EVTX files and Event Viewer
- Successful and failed logons
- User management events
- Sysmon process, file and network events
- PowerShell command history

> One event is a fact, a **Logon ID** turns facts into a timeline

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | What Is Logged | EVTX and Event Viewer | ✔ |
| 3 | Security Log: Authentication | 4624 and 4625 | ✔ |
| 4 | Security Log: User Management | Accounts and groups | ✔ |
| 5 | Sysmon: Process Monitoring | Event ID 1 | ✔ |
| 6 | Sysmon: Files and Network | IDs 3, 11, 13, 22 | ✔ |
| 7 | PowerShell: Logging Commands | History file | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Logon types
- Correlating by Logon ID and Process ID
- Process trees
- What each log source cannot see

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Logon event")
    n1("Logon ID")
    n2("Process creation")
    n3("Process ID")
    n4("Child actions")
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
  root((Windows Logging for SOC))
    Introduction
      Room goals
    What Is Logged
      EVTX and Event Viewer
    Security Log Authentication
      4624 and 4625
    Security Log User Management
      Accounts and groups
    Sysmon Process Monitoring
      Event ID 1
    Sysmon Files and Network
      IDs 3, 11, 13, 22
    PowerShell Logging Commands
      History file
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: What Is Logged

**Room Objective:**  
Know where Windows logs live and how to read them.

---

### Key Learning

- EVTX files, read with Event Viewer
- Not all events are enabled by default

---

Logs are stored as binary EVTX files in `C:\Windows\System32\winevt\Logs`, one per category. Event Viewer (`eventvwr`) shows each source, its list of events and the details of each one. Timestamps are shown in **system time, not UTC**. Not everything is logged by default.

---

Each row in Event Viewer has a time, a source and an **Event ID**; the details pane holds the fields I actually investigate. Filter Current Log narrows by ID, which matters because there are hundreds of IDs in the Security log alone.

---

### Q1: Looking at the last screenshot, which event ID describes a successful login?

`Security / 4624`

> [!NOTE]
> **Explanation:**  
> 4624 in the Security log records a successful logon.

---

### Insight

> [!TIP]
> Check what is being logged before concluding nothing happened

---

### Common Struggles

> [!WARNING]
> - Looking in the wrong log channel

---

## Task 3: Security Log: Authentication

**Room Objective:**  
Find a brute force and the login that followed.

---

### Key Learning

- 4624 success, 4625 failure
- Logon type and Logon ID are the key fields

---

| Event ID | Meaning | Limitation |
|---------|---------|-----------|
| 4624 | Successful logon | Very noisy on servers |
| 4625 | Failed logon | Has quirks that can mislead |

Both are logged on the machine being accessed. Logon type **3** is a network logon and **10** is interactive RDP. With NLA enabled, failed RDP attempts show as type 3, and a type 10 success is preceded by a type 3 that holds the real workstation name.

Red flags: many different usernames (password spraying), many failures on one account (brute force), an unusual workstation name or source IP. Each successful logon gets a **Logon ID**; keep it for correlation.

---

### Q1: Which IP performed a brute force of the THM-PC?

`10.10.53.248`

> [!NOTE]
> **Explanation:**  
> The source of the repeated 4625 events.

---

### Q2: Which user has been breached as a result of the attack?

`Administrator`

> [!NOTE]
> **Explanation:**  
> A 4624 follows the failures on this account.

---

### Q3: What was the Logon ID of the malicious RDP login?

`0x183C36D`

> [!NOTE]
> **Explanation:**  
> Taken from the 4624 with Logon Type 10.

---

### Insight

> [!TIP]
> Failures followed by one success is the pattern to find

---

### Common Struggles

> [!WARNING]
> - Reading the workstation name from the type 10 event only

---

## Task 4: Security Log: User Management

**Room Objective:**  
See what the attacker did to accounts.

---

### Key Learning

- 4720 creation, 4732 group addition
- Subject did it, object received it

---

| Event ID | Action |
|---------|--------|
| 4720 / 4722 / 4738 | Account created / enabled / changed |
| 4725 / 4726 | Account disabled / deleted |
| 4723 / 4724 | Password changed / reset |
| 4732 / 4733 | Added to / removed from a group |

Each event has a **subject** (who did it), an **object** (who it was done to) and details. The subject's Logon ID links the change back to a login.

---

### Q1: Which user was created by the attacker soon after the RDP login?

`svc_sysrestore`

> [!NOTE]
> **Explanation:**  
> From the 4720 event. The name is chosen to look like a system account.

---

### Q2: Which two privileged groups was the backdoor user added to?

`Backup Operators, Remote Desktop Users`

> [!NOTE]
> **Explanation:**  
> From the 4732 events.

---

### Q3: Does the Logon ID field match what you saw in the previous task (Yea/Nay)?

`Yea`

> [!NOTE]
> **Explanation:**  
> The account was created inside the attacker's RDP session.

---

### Insight

> [!TIP]
> The Logon ID ties a new account to the session that made it

---

### Common Struggles

> [!WARNING]
> - Confusing the subject with the new account

---

## Task 5: Sysmon: Process Monitoring

**Room Objective:**  
Trace how a malicious file arrived and ran.

---

### Key Learning

- Sysmon event 1 gives command line, parent and hash
- Walk up the tree with `ParentProcessId`

---

| Event | Source | Note |
|------|--------|------|
| 4688 | Security | Process creation, disabled by default |
| 1 | Sysmon | Adds hashes, signature and parent details |

Sysmon logs are under Applications and Services → Microsoft → Windows → Sysmon → Operational.

Check the image path (`C:\Temp`, `C:\Users\Public`), odd names, the hash, and whether the parent makes sense. Follow `ParentProcessId` upwards until the chain is clear.

---

### Q1: Which web browser does Sarah use to browse the web?

`Google Chrome`

> [!NOTE]
> **Explanation:**  
> Seen in the process creation events.

---

### Q2: Which file did Sarah download from the browser?

`C:\Users\sarah.miller\Downloads\ckjg.exe`

> [!NOTE]
> **Explanation:**  
> A randomly named executable in Downloads.

---

### Q3: Which URL was the file downloaded from?

`http://gettsveriff.com/bgj3/ckjg.exe`

> [!NOTE]
> **Explanation:**  
> Recorded by another Sysmon event tied to the downloaded file.

---

### Insight

> [!TIP]
> The parent often decides the verdict

---

### Common Struggles

> [!WARNING]
> - Expecting 4688 to be enabled everywhere

---

## Task 6: Sysmon: Files and Network

**Room Objective:**  
Find what the malware created and where it connected.

---

### Key Learning

- Sysmon 3, 11, 13, 22
- Join them to event 1 by `ProcessId`

---

| Event ID | Records |
|---------|---------|
| 11 | File creation |
| 13 | Registry value set |
| 3 | Network connection |
| 22 | DNS query |

These do not carry the Logon ID or parent details, so take the `ProcessId` back to the matching event ID 1. Watch for connections on ports such as 4444, odd domains, and files dropped in staging or startup folders.

---

### Q1: Which file was created by the downloaded malware to persist on the host?

`C:\Users\sarah.miller\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\DeleteApp.url`

> [!NOTE]
> **Explanation:**  
> A file in the Startup folder runs at login.

---

### Q2: What is the Command & Control server malware connected to?

`193.46.217.4:7777`

> [!NOTE]
> **Explanation:**  
> From the network connection event of the same process.

---

### Q3: Which domain does the malicious IP correspond to?

`hkfasfsafg.click`

> [!NOTE]
> **Explanation:**  
> From the DNS query event.

---

### Insight

> [!TIP]
> One process ID links the file, the registry change and the connection

---

### Common Struggles

> [!WARNING]
> - Looking for a Logon ID in events that do not carry it

---

## Task 7: PowerShell: Logging Commands

**Room Objective:**  
Recover commands that process logs do not show.

---

### Key Learning

- One history file per user
- Records commands, not output

---

Process logs only show that `powershell.exe` started, not what was typed inside it. The history file does:

```text
C:\Users\<USER>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt
```

It is one file per user and survives reboots. It does not record output or the contents of scripts that were run.

---

### Q1: Which PowerShell command was executed first?

`Get-ComputerInfo`

> [!NOTE]
> **Explanation:**  
> The first line of the Administrator's history.

---

### Q2: When did the Administrator run the first PS command?

`May 18, 2025`

> [!NOTE]
> **Explanation:**  
> Taken from the history file's properties.

---

### Q3: Can you find the flag stored in the PowerShell history?

`THM{it_was_me!}`

> [!NOTE]
> **Explanation:**  
> It was in another local user's history file.

---

### Insight

> [!TIP]
> The account name `svc_sysrestore` shows why "it looks like a Windows thing" is not a safe verdict

---

### Common Struggles

> [!WARNING]
> - Reading the workstation name from the type 10 event and not the type 3 before it
> - Forgetting that Event Viewer shows local time
> - Checking only one user's PowerShell history

---

# Tools / Technologies Introduced

- Event Viewer
- Sysmon
- PSReadLine history

---

# Windows Event ID Cheat Sheet

| Question | Look for |
|---------|----------|
| Who logged in? | 4624, 4625 |
| Any new accounts? | 4720, 4732 |
| What ran? | Sysmon 1 |
| What was written? | Sysmon 11, 13 |
| Where did it connect? | Sysmon 3, 22 |

---

# Reflection

The room made sense once I followed one Logon ID and one Process ID through the logs.

> **Logon → Account Change → Process → Network**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Collect these logs centrally, since an attacker can clear them locally
> - Note the time zone before building a timeline
> - Treat every account the attacker touched as compromised
