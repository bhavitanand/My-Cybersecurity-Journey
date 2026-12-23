<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-12-defensive-security-tooling-04-flarevm-arsenal-of-tools.svg" alt="FlareVM: Arsenal of Tools banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: FlareVM: Arsenal of Tools

**Path:** Defensive Security Tooling  
**Module Type:** Malware Analysis + Reverse Engineering Environment  
**Difficulty:** Beginner–Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/flarevmarsenaloftools"><img src="https://cdn-images.tryhackme.com/room-icons/flarevmarsenaloftools-1785241445313.png" width="110" alt="FlareVM: Arsenal of Tools room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/flarevmarsenaloftools"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **FlareVM**, a Windows-based malware analysis environment designed for:

- Reverse engineering  
- Malware analysis  
- Incident response  
- Digital forensics  

It focuses on:
- Tool familiarity  
- Static + dynamic analysis  
- Process monitoring  
- Network behavior analysis  

> FlareVM = **Windows-based malware analysis + reverse engineering lab**

---

# Room Sections

| Order | Section | Focus | Status |
|------|--------|------|--------|
| 1 | Introduction | FlareVM overview | ✔ |
| 2 | Arsenal | Tool ecosystem | ✔ |
| 3 | Tools Overview | Core investigation tools | ✔ |
| 4 | Analysis | Hands-on malware analysis | ✔ |
| 5 | Conclusion | Wrap-up | ✔ |

---

# Key Concepts Covered

- Static analysis (PE files)  
- Dynamic analysis (process + network behavior)  
- API analysis  
- Malware indicators  
- Process relationships  
- C2 detection  

---

# Tool Categories (FlareVM)

---

## Reverse Engineering

- Ghidra  
- x64dbg  
- OllyDbg  
- Radare2  
- Binary Ninja  

---

## Static Analysis

- PEStudio  
- CFF Explorer  
- DIE  

---

## Dynamic Analysis

- Process Explorer  
- Process Monitor  
- Wireshark  

---

## Forensics

- Volatility  
- FTK Imager  

---

## File Analysis

- HxD  
- FileInsight  

---

## String Analysis

- FLOSS  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Sample in isolated VM")
    n1("Static: PE headers and strings")
    n2("Dynamic: processes and network")
    n3("Indicators")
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

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### Key Learning

- FlareVM = Windows DFIR + malware lab  
- Built by FireEye FLARE team  

---

### Insight

> [!TIP]
> Windows malware → analyze in Windows environment (FlareVM)

---

## Task 2: Arsenal of Tools

---

### Key Tools (Important Ones)

| Tool | Purpose |
|------|--------|
| x64dbg | Debugging binaries |
| CFF Explorer | PE file analysis |
| Process Hacker | Process monitoring |
| FTK Imager | Disk forensics |
| HxD | Hex editing |

---

### Key Learning

- Tools are **task-specific**
- No single tool solves everything  

---

### Insight

> [!TIP]
> Real analysts switch tools constantly

---

## Task 3: Core Investigation Tools

---

### 1. Process Monitor (Procmon)

---

### Purpose

- Monitor:
  - File activity  
  - Registry  
  - Process/thread activity  

---

### DFIR Use

- Detect abnormal behavior  
- Track malware actions  

---

### Key Example

- Monitoring `lsass.exe` access  
- Possible credential dumping  

---

### 2. Process Explorer

---

### Purpose

- View:
  - Running processes  
  - Parent-child relationships  
  - Loaded DLLs  

---

### Key Learning

- Identify suspicious process chains  

---

### Example

```

explorer.exe → cobaltstrike.exe

```

---

### Q6: SHA-256 of `cryptominer.bin`?

`E9627EBAAC562067759681DCEBA8DDE8D83B1D813AF8181948C549E342F67C0E`

> [!NOTE]
> **Explanation:**  
> Shown by PEStudio.

### Q7: Number of functions in `cryptominer.bin`?

`102`

> [!NOTE]
> **Explanation:**  
> Counted in PEStudio's functions view.

### Q9: MD5 of `possible_medusa.txt`?

`646698572AFBBF24F50EC5681FEB2DB7`

> [!NOTE]
> **Explanation:**  
> Shown by CFF Explorer.

### Q10: Value in the DOS header?

`5A4D`

> [!NOTE]
> **Explanation:**  
> `5A4D` is the `MZ` signature of a Windows executable.

---

### Insight

> [!TIP]
> Parent-child relationship = VERY important in SOC

---

### 3. HxD (Hex Editor)

---

### Purpose

- View raw binary data  

---

### Key Finding

```

4D 5A → Executable (MZ header)

```

---

### Insight

> [!TIP]
> File extension can lie, headers don’t

---

### 4. CFF Explorer

---

### Purpose

- Analyze PE file structure  
- Generate hashes  

---

### Key Learning

- Verify:
  - File integrity  
  - Authenticity  

---

### 5. Wireshark

---

### Purpose

- Analyze network traffic  

---

### Key Observations

- Protocols  
- IPs  
- Ports  
- Encrypted traffic (TLS)  

---

### 6. PEStudio

---

### Purpose

- Static malware analysis  

---

### Key Indicators

- Entropy  
- Imports (APIs)  
- Metadata  
- Suspicious behavior  

---

### 7. FLOSS

---

### Purpose

- Extract strings from binaries  

---

### Key Learning

- Finds:
  - URLs  
  - IPs  
  - Commands  
  - Keys  

---

## Task 4: Malware Analysis (Hands-On)

---

### Q5: Imphash of `cobaltstrike.exe`?

`92EEF189FB188C541CBD83AC8BA4ACF5`

> [!NOTE]
> **Explanation:**  
> The import hash groups related binaries.

---

## Step 1: Static Analysis (PEStudio)

---

### File

```

windows.exe

````

---

### Key Findings

| Indicator | Value |
|----------|------|
| Entropy | 7.999 |
| Execution Level | requireAdministrator |
| MD5 | 9FDD4767DE5AEC8E577C1916ECC3E1D6 |

---

### Red Flags

- High entropy → packed/obfuscated  
- Fake metadata (REGEDIT impersonation)  
- Russian strings (suspicious context)  
- Not in System32  

---

### Key APIs

| API | Purpose |
|-----|--------|
| set_UseShellExecute | Execute processes |
| RijndaelManaged | AES encryption |

---

### Insight

> [!TIP]
> Crypto APIs = possible ransomware / obfuscation

---

## Step 2: String Analysis (FLOSS)

---

### Command

```bash
FLOSS.exe .\windows.exe > windows.txt
````

---

### Findings

* Extracted strings confirm:

  * API usage
  * Behavior indicators

---

### Insight

> [!TIP]
> Strings = quick intel before deep analysis

---

## Step 3: Dynamic Analysis

---

### Target

```
cobaltstrike.exe
```

---

### Process Explorer

---

### Findings

| Attribute      | Value        |
| -------------- | ------------ |
| Parent Process | explorer.exe |
| Process Type   | Child        |

---

### Network Analysis

---

### Findings

| Indicator | Value               |
| --------- | ------------------- |
| C2 IP     | 47[.]120[.]46[.]210 |
| Port      | 81                  |

---

### Process Monitor (Procmon)

---

### Purpose

* Confirm behavior
* Filter by process

---

### Key Learning

* Always verify using multiple tools

---

## Key Indicators Identified

---

### Malware Traits

* Process spawning
* Network communication
* Encryption usage
* Elevated privileges

---

### Attack Pattern

```
User → Download → Execution → Process Spawn → C2 Connection
```

---

# FlareVM Cheat Sheet

---

## Static Analysis Flow

```
File → PEStudio → FLOSS → CFF Explorer
```

---

## Dynamic Analysis Flow

```
Execute → Process Explorer → Procmon → Wireshark
```

---

## Investigation Flow

```
File → Behavior → Network → Indicators → Conclusion
```

---

# Reflection

This room builds on REMnux and introduces:

* Windows-focused malware analysis
* Real process monitoring
* C2 detection
