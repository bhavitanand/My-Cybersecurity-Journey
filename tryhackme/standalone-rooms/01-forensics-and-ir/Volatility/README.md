<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-01-forensics-and-ir-volatility.svg" alt="Volatility banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Volatility

**Path:** Stand-alone room (Memory Forensics)  
**Module Type:** Hands-on  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/volatility"><img src="https://cdn-images.tryhackme.com/room-icons/bdd7dca765920c9724b54dea1d17761f.png" width="110" alt="Volatility room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/volatility"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

Volatility is the open-source framework for pulling evidence out of RAM captures. The room covers how memory is acquired, how Volatility 3 names its plugins, how to list processes and connections, how to hunt injection, hooks and drivers, and applies it to a banking trojan and a WannaCry infection.

Why memory matters:

> **Analysis happens outside the suspect system, yet shows its running state.**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1-3 | Introduction, Overview, Install | Framework and setup | ✔ |
| 4 | Memory Extraction | Capture tools and VM files | ✔ |
| 5 | Plugins Overview | v3 naming | ✔ |
| 6 | Image Info | Identifying the OS | ✔ |
| 7 | Processes and Connections | pslist, psscan, pstree | ✔ |
| 8 | Hunting and Detection | malfind, yarascan | ✔ |
| 9 | Advanced Forensics | Hooks and drivers | ✔ |
| 10 | Practical Investigations | Two cases | ✔ |
| 11 | Conclusion | Further study | ✔ |

---

# Key Concepts Covered (Module-Level)

- Memory acquisition sources
- Plugins and OS namespaces
- Linked-list walking versus signature scanning
- Code injection indicators
- SSDT hooking and drivers
- Mutexes as indicators

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Memory image")
    n1("Choose OS plugins")
    n2("List processes")
    n3("Scan for hidden ones")
    n4("Injected code and hooks")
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
  root((Volatility))
    Introduction, Overview, Install
      Framework and setup
    Memory Extraction
      Capture tools and VM files
    Plugins Overview
      v3 naming
    Image Info
      Identifying the OS
    Processes and Connections
      pslist, psscan, pstree
    Hunting and Detection
      malfind, yarascan
    Advanced Forensics
      Hooks and drivers
    Practical Investigations
      Two cases
    Conclusion
      Further study
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Tasks 1-3: Introduction, Overview, Installation

**Room Objective:**  
Understand the tool and set it up.

### Key Learning

Volatility is written in Python, runs on Windows, Linux and macOS, and works through plugins. Volatility 3 (Python 3) replaces the syntax of Volatility 2, which older articles still use. Install from the GitHub repository (`python3 vol.py -h` to check); Linux and macOS images need symbol tables.

---

### What Memory Holds That Disk Does Not

A disk shows what was stored; memory shows what was happening. Running and recently exited processes, loaded DLLs and drivers, open connections, injected code and decrypted strings may exist only in RAM. Because Volatility parses a captured file on a separate machine, it does not rely on the suspect operating system to answer truthfully, which matters when a rootkit is lying to the live system.

The usual workflow is: identify what the image is, list processes and connections, pick out anomalies, then drill into those with narrower plugins.

---

### Questions

No answers needed.

### Common Struggles

> [!WARNING]
> - Copying Volatility 2 commands into Volatility 3

---

## Task 4: Memory Extraction

**Room Objective:**  
Get a memory image.

### Key Learning

Physical hosts: FTK Imager, Redline, DumpIt, win32dd/win64dd, Memoryze, FastDump. Capture can take a long time.

| Hypervisor | Memory file |
|------------|-------------|
| VMware | `.vmem` |
| Hyper-V | `.bin` |
| Parallels | `.mem` |
| VirtualBox | `.sav` (partial) |

---

### Cautions at Acquisition

Capturing memory from a physical machine takes time and the capture tool itself uses some of the memory being recorded, so note which tool ran and when. Most tools write a raw file; Redline uses its own session format. A VirtualBox `.sav` holds only part of memory, so an empty result from it proves little. Handle dumps as sensitive evidence: they can contain passwords and keys, and malware samples.

---

### Insight

> [!TIP]
> For a VM, the hypervisor's file avoids running any tool inside the compromised guest.

---

## Tasks 5-6: Plugins and Image Information

**Room Objective:**  
Use the v3 plugin model.

### Key Learning

Profiles are gone; Volatility 3 identifies the host itself. Plugins are prefixed by OS: `windows.`, `linux.`, `mac.`. In Volatility 2, `imageinfo` suggests profiles and can be wrong.

```bash
python3 vol.py -f <file> windows.info
```

---

### From Profiles to Namespaces

Volatility 2 needed a profile matching the exact operating system build, which was hard to determine and a wrong one produced misleading output. Volatility 3 drops profiles and works out the host itself. The price is that plugin names now carry the operating system, because memory structures differ completely between Windows, Linux and macOS. The help output lists what is available; third-party plugins extend it.

---

### Identifying the Image

By default Volatility 2 shipped profiles from Windows XP to Windows 10 and `imageinfo` ranked likely candidates, which meant testing more than one when results looked wrong. In Volatility 3, `windows.info`, `linux.info` and `mac.info` describe the host directly, so this step is a quick confirmation rather than a guessing exercise.

---

## Task 7: Listing Processes and Connections

**Room Objective:**  
Enumerate what was running.

### Key Learning

| Plugin | Method | Strength and weakness |
|--------|--------|----------------------|
| `windows.pslist` | Walks the doubly linked process list | Like Task Manager; includes exit times; misses unlinked processes |
| `windows.psscan` | Scans for `_EPROCESS` structures | Finds hidden processes; may give false positives |
| `windows.pstree` | pslist data by parent | Shows the story |
| `windows.netstat` | Network structures | Can be unstable on old builds; bulk_extractor can carve a PCAP |
| `windows.dlllist` | Loaded DLLs | Filter for known indicators |

---

### Why Two Ways of Listing Processes

Windows links its process objects in a doubly linked list. `pslist` walks that list, so a rootkit that removes its entry disappears from the output even though the process still runs. `psscan` ignores the list and searches memory for structures that look like `_EPROCESS`, which also recovers exited processes and occasionally matches leftover data. Comparing the two is the actual technique; neither alone is conclusive. `pstree` adds parentage, which is where the Core Windows Processes baseline applies.

For networking, when `netstat` is unreliable on an old build, carving packets with bulk_extractor is an alternative route to the same questions.

---

### Insight

> [!TIP]
> A process in psscan but not pslist is either terminated or deliberately hidden; check which.

---

## Task 8: Hunting and Detection

**Room Objective:**  
Find injected code and known patterns.

### Key Learning

- `windows.malfind` flags executable memory (RWE or RX) without a backing file, showing hex, ASCII and disassembly. An `MZ` header means an injected executable; other content may be shellcode
- `windows.yarascan` searches memory with YARA rules from a file or the command line

---

### Reading malfind

Legitimate code is normally mapped from a file on disk. Memory that is executable (especially writable and executable) with no file behind it is unusual, because it suggests code was placed there at run time. The output shows the first bytes: `MZ` means a whole executable was injected, while other bytes need disassembly to judge. YARA complements this by matching known strings and patterns, so rules from threat intelligence can be run directly against memory.

---

### Common Struggles

> [!WARNING]
> - Treating every malfind hit as malicious; JIT compilers also create executable memory

---

## Task 9: Advanced Memory Forensics

**Room Objective:**  
Look for kernel-level evasion.

### Key Learning

Five hooking types: SSDT, IRP, IAT, EAT, inline. **SSDT** is the kernel's table of system functions; rootkits redirect its pointers.

| Plugin | Purpose |
|--------|---------|
| `windows.ssdt` | Dump table entries; compare to a baseline, since legitimate software hooks too |
| `windows.modules` | Loaded kernel modules |
| `windows.driverscan` | Scan for drivers missed by modules |

Others: modscan, driverirp, callbacks, idt, apihooks, moddump, handles (some only in v2 or third party).

---

### Hooks in Plain Terms

A hook redirects a function so that other code runs first or instead.

| Hook | Redirects |
|------|-----------|
| SSDT | The kernel's system call table |
| IRP | A driver's request handlers |
| IAT | A program's table of imported functions |
| EAT | A library's table of exported functions |
| Inline | Instructions inside the function itself |

Security products hook too, so a finding is only meaningful against a baseline or alongside other evidence. For drivers, `modules` lists what the system knows about and `driverscan` searches memory for driver objects, mirroring the pslist and psscan pair.

---

### Insight

> [!TIP]
> Start these after you have a lead; hundreds of entries without a hypothesis go nowhere.

---

## Task 10: Practical Investigations

**Room Objective:**  
Case 001 is a banking trojan posing as an Adobe document. Case 002 is ransomware, already recovered, needing post-incident analysis.

---

### Method Behind the Two Cases

The banking trojan case starts from outside knowledge (a suspicious address and a file posing as an Adobe document) and confirms it in memory: the process name imitates Adobe's reader helper, and strings from that process expose what it was targeting. The ransomware case starts from the visible decryptor and walks backwards to its parent, forwards to loaded libraries, and sideways to handles, where the mutex acts as a family fingerprint. A mutex is a named lock that malware creates to avoid running twice, which is why it makes a stable indicator.

---

### Q1: Host build version, Case 001?

2600.xpsp.080413-2111

### Q2: Acquisition time?

2012-07-22 02:45:08

### Q3: Suspicious process?

reader_sl.exe

### Q4: Its parent?

explorer.exe

### Q5: Its PID?

1640

### Q6: Parent PID?

1484

### Q7: User-Agent used by the adversary?

Mozilla/5.0 (Windows; U; MSIE 7.0; Windows NT 6.0; en-US)

### Q8: Was Chase Bank among the suspicious domains?

Y

### Q9: Suspicious process at PID 740, Case 002?

@WanaDecryptor@

### Q10: Full path?

C:\Intel\ivecuqmanpnirkt615\@WanaDecryptor@.exe

### Q11: Parent process?

tasksche.exe

### Q12: Parent PID?

1940

### Q13: Malware present?

WannaCry

### Q14: DLL loaded for sockets?

Ws2_32.dll

### Q15: Mutex that indicates this malware?

MsWinZonesCacheCounterMutexA

### Q16: Plugin to list files from the working directory?

windows.filescan

> [!NOTE]
> **Explanation:** The process tree linked the decryptor to `tasksche.exe`, dlllist showed networking, and handles exposed the mutex.

### Insight

> [!TIP]
> A random-named folder under `C:\Intel` is a good example of a directory chosen to look vendor-owned.

### Common Struggles

> [!WARNING]
> - Special characters in names; copy rather than retype

---

## Task 11: Conclusion

Recommended reading is The Art of Memory Forensics. No answer needed.

---

### What the Room Does Not Cover

The room describes this as a thin slice of memory forensics. Linux and macOS analysis, symbol handling and deeper kernel work are left for further study.

---

# Tools / Technologies Introduced

- Volatility 3, YARA, bulk_extractor, DumpIt

---

# Cheat Sheet

```bash
python3 vol.py -f mem windows.info
python3 vol.py -f mem windows.pstree
python3 vol.py -f mem windows.psscan
python3 vol.py -f mem windows.netstat
python3 vol.py -f mem windows.dlllist --pid <pid>
python3 vol.py -f mem windows.malfind
python3 vol.py -f mem windows.filescan
```

---

# Reflection

The cases showed a repeatable order: identify the image, view the process tree, pivot on the odd process, confirm with DLLs, files and mutexes.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Capture memory before isolation steps that reboot the host
> - Turn confirmed mutexes and paths into hunts across the estate
