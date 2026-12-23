<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-14-capstone-challenges-04-boogeyman-3.svg" alt="Boogeyman 3 banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Boogeyman 3

**Path:** SOC Level 1  
**Module Type:** Challenge + Practical (Domain Compromise)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/boogeyman3"><img src="https://cdn-images.tryhackme.com/room-icons/fcaf0ba32b5d1904a428fbc17d297a65.png" width="110" alt="Boogeyman 3 room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/boogeyman3"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

The Boogeyman targets the **CEO**, Evan Hutchinson, and the intrusion spreads across the domain. The investigation uses Elastic.

It covers:

- ISO delivered payload
- Persistence and C2
- UAC bypass and credential dumping
- Lateral movement
- DCSync and ransomware staging

> One opened attachment ended at the **domain controller**

Attacker addresses are defanged. Credentials shown are the lab's fictional data.

My earlier rooms on this actor are [Boogeyman 1](../02-Boogeyman-1) and [Boogeyman 2](../03-Boogeyman-2).

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Elastic access | ✔ |
| 2 | The Chaos Inside | Full investigation | ✔ |

---

# Key Concepts Covered

- Following process command lines
- Pass the hash and credential reuse
- PowerShell remoting
- DCSync

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Phishing")
    n1("Foothold")
    n2("Credential reuse and pass the hash")
    n3("PowerShell remoting")
    n4("DCSync")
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
  root((Boogeyman 3))
    Introduction
      Elastic access
    The Chaos Inside
      Full investigation
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: The Chaos Inside

**Room Objective:**  
Assess the impact between 29 and 30 August 2023.

---

### Key Learning

- Track each account and host as the intrusion spreads
- Move host by host
- Record credentials used at each step

---

The CEO reported an attachment that seemed to do nothing. I set that time range, found the process that started the payload and followed its children, then moved to the next account and host.

---

### Q1: What is the PID of the process that executed the stage 1 payload?

`6392`

> [!NOTE]
> **Explanation:**  
> Start of the process chain.

---

### Q2: What command implanted a file in another location?

`"C:\Windows\System32\xcopy.exe" /s /i /e /h D:\review.dat C:\Users\EVAN~1.HUT\AppData\Local\Temp\review.dat`

> [!NOTE]
> **Explanation:**  
> Copies the file from the mounted image to Temp.

---

### Q3: What command executed the implanted file?

`"C:\Windows\System32\rundll32.exe" D:\review.dat,DllRegisterServer`

> [!NOTE]
> **Explanation:**  
> The `.dat` file is really a DLL.

---

### Q4: What is the name of the scheduled task created for persistence?

`Review`

> [!NOTE]
> **Explanation:**  
> Created by the stage 1 script.

---

### Q5: What IP and port was used for the C2 connection?

`165[.]232[.]170[.]151:80`

> [!NOTE]
> **Explanation:**  
> From the network events.

---

### Q6: What process was used for the UAC bypass?

`fodhelper.exe`

> [!NOTE]
> **Explanation:**  
> A trusted Windows binary that can be made to start a program elevated.

---

### Q7: What GitHub link was used to download the credential dumping tool?

`hxxps://github[.]com/gentilkiwi/mimikatz/releases/download/2.2.0-20220919/mimikatz_trunk.zip`

> [!NOTE]
> **Explanation:**  
> Mimikatz.

---

### Q8: What is the new username and hash pair?

`itadmin:F84769D250EB95EB2D7D8B4A1C5613F2`

> [!NOTE]
> **Explanation:**  
> Used afterwards without knowing the password.

---

### Q9: What file was accessed from a remote share?

`IT_Automation.ps1`

> [!NOTE]
> **Explanation:**  
> Found while enumerating shares.

---

### Q10: What new credentials were discovered?

`QUICKLOGISTICS\allan.smith:Tr!ckyP@ssw0rd987`

> [!NOTE]
> **Explanation:**  
> Stored in plain text in the script.

---

### Q11: What is the hostname targeted for lateral movement?

`WKSTN-1327`

> [!NOTE]
> **Explanation:**  
> Named in the remote command.

---

### Q12: What is the parent process of the command on the second machine?

`wsmprovhost.exe`

> [!NOTE]
> **Explanation:**  
> The host process for PowerShell remoting.

---

### Q13: What username and hash were dumped on the second machine?

`administrator:00f80f2538dcb54e7adc715c0e7091ec`

> [!NOTE]
> **Explanation:**  
> A more powerful account for the next move.

---

### Q14: Besides administrator, which account was dumped by DCSync?

`backupda`

> [!NOTE]
> **Explanation:**  
> Requested through directory replication.

---

### Q15: What link was used to download the ransomware binary?

`hxxp://ff[.]sillytechninja[.]io/ransomboogey[.]exe`

> [!NOTE]
> **Explanation:**  
> The final stage.

---

### Insight

> [!TIP]
> A password saved in an automation script turned one stolen account into another

---

### Common Struggles

> [!WARNING]
> - Staying filtered on the first host after the attacker moved
> - Losing track of which credential was used where
> - Reading `rundll32` activity as normal

---

# Tools / Technologies Introduced

- Elastic, Kibana
- Mimikatz (attacker tool)

---

# Domain Intrusion Cheat Sheet

| Stage | Evidence |
|------|----------|
| Execution | `rundll32` with `review.dat` |
| Persistence | Task `Review` |
| Elevation | `fodhelper.exe` |
| Credentials | Mimikatz |
| Movement | `wsmprovhost.exe` |
| Domain | DCSync |
| Impact | `ransomboogey.exe` |

---

# Reflection

Keeping a table of accounts and hosts made the spread understandable.

> **CEO → Admin → Next Host → Domain Controller**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Treat the domain as compromised: reset privileged accounts and `krbtgt`
> - Remove plain text passwords from scripts and shares
> - Alert on replication requests from non domain controllers
