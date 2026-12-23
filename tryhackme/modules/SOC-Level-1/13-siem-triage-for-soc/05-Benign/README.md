<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-13-siem-triage-for-soc-05-benign.svg" alt="Benign banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Benign

**Path:** SOC Level 1  
**Module Type:** Challenge + Practical (Host Investigation in Splunk)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/benign"><img src="https://cdn-images.tryhackme.com/room-icons/43027f83fddeab1e7b9d5642fc876390.png" width="110" alt="Benign room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/benign"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

An IDS reports suspicious process execution on an **HR host**. Only process creation events (4688) are available, in the index `win_eventlogs`.

It covers:

- Using the department list as context
- Spotting a look-alike account
- Scheduled task activity
- A LOLBin download

> Knowing **who should do what** is half the investigation

Indicators are defanged.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Lab setup | ✔ |
| 2 | Scenario | Infected host | ✔ |

---

# Key Concepts Covered

- Event ID 4688
- Departments: IT (James, Moin, Katrina), HR (Haroon, Chris, Diana), Marketing (Bell, Amelia, Deepak)
- Command line analysis

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Alert")
    n1("Event ID 4688")
    n2("Which user and department")
    n3("Odd command line")
    n4("Impersonation found")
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
  root((Benign))
    Introduction
      Lab setup
    Scenario
      Infected host
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Identify and Investigate an Infected Host

**Room Objective:**  
Find the compromised host and what it downloaded.

---

### Key Learning

- Compare users and commands with what each department should do
- Look for look-alike usernames
- Follow the download command to the site

---

```spl
index=win_eventlogs
index=win_eventlogs | stats count by UserName
index=win_eventlogs schtasks
index=win_eventlogs CommandLine="*http*"
```

---

### Q1: How many logs are ingested from March 2022?

`13959`

> [!NOTE]
> **Explanation:**  
> Event count for the month.

---

### Q2: What is the name of the imposter account?

`Amel1a`

> [!NOTE]
> **Explanation:**  
> A digit 1 replaces the letter i in Amelia.

---

### Q3: Which HR user was observed running scheduled tasks?

`Chris.fort`

> [!NOTE]
> **Explanation:**  
> Seen in the `schtasks` events.

---

### Q4: Which HR user executed a LOLBin to download a payload from a file sharing host?

`haroon`

> [!NOTE]
> **Explanation:**  
> The command line includes a web address.

---

### Q5: Which executable was used to download the payload?

`certutil.exe`

> [!NOTE]
> **Explanation:**  
> A certificate tool used as a downloader.

---

### Q6: What date was this binary executed?

`2022-03-04`

> [!NOTE]
> **Explanation:**  
> Event timestamp.

---

### Q7: Which third party site did the host contact?

`controlc[.]com`

> [!NOTE]
> **Explanation:**  
> Host in the command line.

---

### Q8: What is the name of the file saved on the host?

`benign.exe`

> [!NOTE]
> **Explanation:**  
> Output name in the command. The name is chosen to look harmless.

---

### Q9: What pattern did the downloaded file contain?

`THM{KJ&*H^B0}`

> [!NOTE]
> **Explanation:**  
> Found in the content at the address.

---

### Q10: What full URL did the infected host connect to?

`hxxps://controlc[.]com/e4d11035`

> [!NOTE]
> **Explanation:**  
> Taken from the command line.

---

### Insight

> [!TIP]
> `Amel1a` hides in a user list unless the list is compared with who really works there

---

### Common Struggles

> [!WARNING]
> - Missing the look-alike username
> - Searching for PowerShell only
> - Trusting a file because of its name

---

# Tools / Technologies Introduced

- Splunk
- certutil, schtasks (as abused)

---

# Process Log Hunting Cheat Sheet

| Look for | Search idea |
|---------|-------------|
| Odd accounts | Count by user |
| Persistence | `schtasks` |
| Downloads | `http` in command lines |
| LOLBins | `certutil`, `bitsadmin` |

---

# Reflection

One event type was enough once I used the department list to judge it.

> **Users → Commands → Download → Impact**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Disable the imposter account and find out who created it
> - Isolate the host and collect the downloaded file
