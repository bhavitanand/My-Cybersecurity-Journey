<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-14-capstone-challenges-03-boogeyman-2.svg" alt="Boogeyman 2 banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Boogeyman 2

**Path:** SOC Level 1  
**Module Type:** Challenge + Practical (Memory Forensics)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/boogeyman2"><img src="https://cdn-images.tryhackme.com/room-icons/2fb0a9b7f813718a338cbc765071c7e7.png" width="110" alt="Boogeyman 2 room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/boogeyman2"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

The Boogeyman returns with a **fake job application** sent to HR. The evidence is the email and a memory dump.

It covers:

- Phishing email and document analysis
- VBA macros
- Memory analysis with Volatility
- C2 and persistence

> Memory still holds what the attacker **ran and connected to**

Attacker domains and addresses are defanged.

My earlier room on this actor is [Boogeyman 1](../02-Boogeyman-1).

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Artefacts and tools | ✔ |
| 2 | Spear Phishing Human Resources | Full investigation | ✔ |

---

# Key Concepts Covered

- Macro extraction
- Parent and child processes in memory
- Network and file scanning
- Scheduled task persistence

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Email with macro document")
    n1("Second stage download")
    n2("Process in memory")
    n3("C2")
    n4("Scheduled task")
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
  root((Boogeyman 2))
    Introduction
      Artefacts and tools
    Spear Phishing Human Resources
      Full investigation
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

Artefacts are in `/home/ubuntu/Desktop/Artefacts`.

---

## Task 2: Spear Phishing Human Resources

**Room Objective:**  
Assess the compromise of Maxine's workstation.

---

### Key Learning

- Email, macro, memory: each confirms the next
- Note PIDs and parents
- Record persistence for removal

---

```bash
md5sum Resume_WesleyTaylor.doc
olevba Resume_WesleyTaylor.doc
vol -f <memorydump>.raw windows.pstree
vol -f <memorydump>.raw windows.cmdline
vol -f <memorydump>.raw windows.netscan
vol -f <memorydump>.raw windows.filescan
```

---

### Q1: What email was used to send the phishing email?

`westaylor23@outlook.com`

> [!NOTE]
> **Explanation:**  
> Sender header, a free mail account posing as an applicant.

---

### Q2: What is the victim's email?

`maxine.beck@quicklogisticsorg.onmicrosoft.com`

> [!NOTE]
> **Explanation:**  
> Recipient header.

---

### Q3: What is the name of the attached document?

`Resume_WesleyTaylor.doc`

> [!NOTE]
> **Explanation:**  
> The lure suits an HR mailbox.

---

### Q4: What is the MD5 hash of the attachment?

`52c4384a0b9e248b95804352ebec6c5b`

> [!NOTE]
> **Explanation:**  
> Generated with `md5sum`.

---

### Q5: What URL downloads the stage 2 payload, based on the macro?

`hxxps://files[.]boogeymanisback[.]lol/aa2a9c53cbb80416d3b47d85538d9971/update[.]png`

> [!NOTE]
> **Explanation:**  
> Read from the macro. The image extension hides a script.

---

### Q6: What process executed the stage 2 payload?

`wscript.exe`

> [!NOTE]
> **Explanation:**  
> The Windows script host.

---

### Q7: What is the full path of the stage 2 payload?

`C:\ProgramData\update.js`

> [!NOTE]
> **Explanation:**  
> Seen in the process command line.

---

### Q8: What is the PID of the process that executed it?

`4260`

> [!NOTE]
> **Explanation:**  
> From the process listing.

---

### Q9: What is its parent PID?

`1124`

> [!NOTE]
> **Explanation:**  
> Links the script to the process that started it.

---

### Q10: What URL downloads the binary run by the stage 2 payload?

`hxxps://files[.]boogeymanisback[.]lol/aa2a9c53cbb80416d3b47d85538d9971/update[.]exe`

> [!NOTE]
> **Explanation:**  
> Found in the script content held in memory.

---

### Q11: What is the PID of the process that established the C2 connection?

`6216`

> [!NOTE]
> **Explanation:**  
> Owner of the outbound connection.

---

### Q12: What is the full path of that process?

`C:\Windows\Tasks\updater.exe`

> [!NOTE]
> **Explanation:**  
> An unusual location for an executable.

---

### Q13: What IP address and port does it connect to?

`128[.]199[.]95[.]189:8080`

> [!NOTE]
> **Explanation:**  
> From the network scan.

---

### Q14: What is the full path of the email attachment according to the memory dump?

`C:\Users\maxine.beck\AppData\Local\Microsoft\Windows\INetCache\Content.Outlook\WQHGZCFI\Resume_WesleyTaylor (002).doc`

> [!NOTE]
> **Explanation:**  
> The Outlook cache shows it was opened from the email.

---

### Q15: What command did the attacker use to keep persistent access?

```text
schtasks /Create /F /SC DAILY /ST 09:00 /TN Updater /TR 'C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -NonI -W hidden -c \"IEX ([Text.Encoding]::UNICODE.GetString([Convert]::FromBase64String((gp HKCU:\Software\Microsoft\Windows\CurrentVersion debug).debug)))\"'
```

> [!NOTE]
> **Explanation:**  
> A daily task decodes and runs code stored in a registry value, so no script file is needed.

---

### Insight

> [!TIP]
> The task alone looks small because the real payload is sitting in the registry

---

### Common Struggles

> [!WARNING]
> - Waiting on slow Volatility plugins and rerunning them
> - Confusing the PID with the parent PID
> - Cleaning up the task but not the registry value

---

# Tools / Technologies Introduced

- Volatility 3
- olevba

---

# Memory Triage Cheat Sheet

| Question | Plugin |
|---------|--------|
| What ran? | `windows.pstree`, `windows.cmdline` |
| What connected? | `windows.netscan` |
| Which files? | `windows.filescan` |

---

# Reflection

The macro told me what should happen and memory confirmed that it did.

> **Resume → Macro → Script → Binary → C2 → Task**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Capture memory before rebooting or rebuilding
> - Remove both the `Updater` task and the registry value
> - Block macros in documents from the internet
