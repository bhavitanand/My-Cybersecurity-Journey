<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-09-windows-security-monitoring-04-windows-threat-detection-3.svg" alt="Windows Threat Detection 3 banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Windows Threat Detection 3

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (C2 and Persistence)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/windowsthreatdetection3"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1750696925605" width="110" alt="Windows Threat Detection 3 room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/windowsthreatdetection3"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers how attackers **keep control**: Command and Control, persistence and finally impact.

It covers:

- C2 setup after phishing
- Backdoor accounts
- Services and scheduled tasks
- Startup folder and Run keys
- Why persistence leads to ransomware

> Deleting the first malicious file does not remove an attacker who **planted a way back**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Command and Control | C2 detection | ✔ |
| 3 | Persistence Overview | Accounts | ✔ |
| 4 | Persistence: Tasks and Services | System level | ✔ |
| 5 | Persistence: Run Keys and Startup | User level | ✔ |
| 6 | Impact and Recap | Ransomware | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- C2 channels and second stage malware
- T1136 and T1098
- Persistence event IDs
- Parent processes of persisted programs

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Second stage")
    n1("C2 channel")
    n2("New account")
    n3("Persistence")
    n4("Impact")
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
  root((Windows Threat Detection 3))
    Introduction
      Room goals
    Command and Control
      C2 detection
    Persistence Overview
      Accounts
    Persistence Tasks and Services
      System level
    Persistence Run Keys and Startup
      User level
    Impact and Recap
      Ransomware
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Command and Control

**Room Objective:**  
Detect how a phishing victim called home.

---

### Key Learning

- C2 is how the attacker keeps sending commands
- Often a second program in a quiet folder

---

After an RDP breach the attacker can simply type commands. After phishing or USB they need a process that **connects out and waits**. Often the attachment downloads a separate C2 program into a hidden folder, so the access survives if the attachment is deleted.

Log file: `Task 2\Sysmon.evtx`.

---

The infected machine connects outwards and waits. A domain built to resemble a vendor service helps it blend in, so I check the process making the connection as well as the name.

---

### Q1: Which suspicious archive did the user download?

`URGENT!.zip`

> [!NOTE]
> **Explanation:**  
> The delivery file, named to create pressure.

---

### Q2: Where did the attackers hide the C2 malware file?

`C:\Users\Administrator\AppData\Roaming\update.exe`

> [!NOTE]
> **Explanation:**  
> A user writable folder and a dull name.

---

### Q3: What is the domain of the Command and Control server?

`route.m365officesync.workers.dev`

> [!NOTE]
> **Explanation:**  
> Made to resemble Microsoft 365 traffic.

---

### Insight

> [!TIP]
> A familiar looking domain still needs checking

---

### Common Struggles

> [!WARNING]
> - Deleting the attachment and thinking the C2 is gone

---

## Task 3: Persistence Overview

**Room Objective:**  
Detect a backdoor user.

---

### Key Learning

- Backdoor users: create, then add to a privileged group
- 4720 creates, 4732 adds to a group
- 4724 shows password resets

---

```powershell
net user "mr.backd00r" "<password>" /add
net localgroup Administrators "mr.backd00r" /add
```

| Event ID | Meaning |
|---------|---------|
| 4720 | Account created |
| 4732 | Added to a group |
| 4724 | Password reset (an old account being reused) |

Ask who created it, from where, and what else happened in that session. Do not rely on the name looking suspicious.

---

For exposed services the attacker can simply return, but an extra account survives a password change on the original one.

---

### Q1: How many times did the threat actor fail to log in to the Administrator?

`6`

> [!NOTE]
> **Explanation:**  
> 4625 events before the success.

---

### Q2: After the successful login, which backdoor user did the attacker create?

`support`

> [!NOTE]
> **Explanation:**  
> An ordinary looking name, found in the 4720 event.

---

### Q3: Which privileged group was the backdoor user added to?

`Administrators`

> [!NOTE]
> **Explanation:**  
> From the 4732 event.

---

### Insight

> [!TIP]
> Changing the breached password does not remove a second account

---

### Common Struggles

> [!WARNING]
> - Judging accounts by name alone

---

## Task 4: Persistence: Tasks and Services

**Room Objective:**  
Find the two backdoors that survive a reboot.

---

### Key Learning

- Services and scheduled tasks persist across reboots
- 4697 and 7045 record services
- 4698 records tasks

---

| Method | Command | Detection |
|-------|---------|-----------|
| Service | `sc create "BadService" binpath= "C:\malware.exe" start= auto` | Sysmon 1 for `sc.exe`, Security 4697, System 7045, parent `services.exe` |
| Scheduled task | `schtasks /create /tn "BadTask" /tr "C:\malware.exe" /sc onstart /ru System` | Sysmon 1 for `schtasks.exe`, Security 4698, parent `svchost.exe` (Schedule) |

---

Both need elevated rights for system level persistence and both leave creation events, provided auditing is enabled.

---

### Q1: Which Windows service was created to persist the Nessie malware?

`Data Protection Service`

> [!NOTE]
> **Explanation:**  
> From the service creation evidence.

---

### Q2: Which scheduled task was created to persist the Troy malware?

`AmazonSync`

> [!NOTE]
> **Explanation:**  
> From the task creation evidence.

---

### Q3: What flag do you get after finding and running the Troy malware?

`THM{c2_is_on_schedule!}`

> [!NOTE]
> **Explanation:**  
> Run from the path given by the task, inside the lab VM.

---

### Insight

> [!TIP]
> A task that runs from a user folder deserves a look

---

### Common Struggles

> [!WARNING]
> - Missing a service because its name sounds like Windows

---

## Task 5: Persistence: Run Keys and Startup

**Room Objective:**  
Find persistence that starts when a user logs in.

---

### Key Learning

- Startup folder and Run keys act at user logon
- Sysmon 11 covers startup files
- Sysmon 13 covers registry values

---

| Method | Location | Event |
|-------|----------|-------|
| Startup folder | `%AppData%\Microsoft\Windows\Start Menu\Programs\Startup\` | Sysmon 11 |
| Run key | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | Sysmon 13 |

There are all-user versions under `C:\ProgramData` and `HKLM`. Programs started this way have `explorer.exe` as the parent, so they look much like something the user opened.

---

These work without administrator rights when set for the current user, which makes them attractive after phishing.

---

### Q1: What is the parent process image of the "Odin" malware?

`C:\Windows\explorer.exe`

> [!NOTE]
> **Explanation:**  
> Typical of a login autostart.

---

### Q2: What is the last line that the "Odin" malware outputs?

`Done doing bad stuff!`

> [!NOTE]
> **Explanation:**  
> From the console output.

---

### Q3: What flag do you get after finding and running the "Kitten" malware?

`THM{persisting_in_basket!}`

> [!NOTE]
> **Explanation:**  
> Found through the autostart locations.

---

### Insight

> [!TIP]
> No admin rights are needed to persist

---

### Common Struggles

> [!WARNING]
> - Checking `HKCU` and forgetting `HKLM`

---

## Task 6: Impact and Threat Detection Recap

**Room Objective:**  
See why early detection matters.

---

### Key Learning

- Persistence leads to botnets, spying or ransomware
- Long stays support espionage
- Early detection prevents impact

---

Persistence lets attackers add a host to a botnet, spy for months, or use it to move through the network. In an Active Directory environment that often ends in **ransomware**.

---

### Q1: What is the biggest threat to most corporate Windows networks?

`Ransomware`

> [!NOTE]
> **Explanation:**  
> It can stop the whole business.

---

### Q2: At which stage is it best to detect and stop the attack?

`Initial Access`

> [!NOTE]
> **Explanation:**  
> Before anything has been established or taken.

---

### Insight

> [!TIP]
> Check every autostart location, because finding one backdoor says nothing about the second

---

### Common Struggles

> [!WARNING]
> - Missing a service because its name sounds like Windows
> - Checking `HKCU` and forgetting `HKLM`
> - Treating an `explorer.exe` parent as proof the user started it

---

# Tools / Technologies Introduced

- Event Viewer, Sysmon
- sc, schtasks
- Registry Editor, Task Scheduler

---

# Persistence Cheat Sheet

| Mechanism | Event IDs |
|----------|-----------|
| New user | 4720, 4732 |
| Service | 4697, 7045 |
| Scheduled task | 4698 |
| Startup folder | Sysmon 11 |
| Run key | Sysmon 13 |

---

# Reflection

This completed the chain from the earlier two rooms. I now look for the way back in, not only the way in.

> **Access → C2 → Persist → Impact**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Remove all persistence together, then reset credentials
> - Block the C2 domain and search for other hosts contacting it
> - Record each mechanism so it can be checked again after cleanup
