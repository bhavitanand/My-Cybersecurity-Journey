# TryHackMe Room: Volatility

**Path:** Stand-alone room (Memory Forensics)  
**Module Type:** Hands-on  
**Difficulty:** Medium  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Tasks 1-3: Introduction, Overview, Installation

**Room Objective:**  
Understand the tool and set it up.

### Key Learning

Volatility is written in Python, runs on Windows, Linux and macOS, and works through plugins. Volatility 3 (Python 3) replaces the syntax of Volatility 2, which older articles still use. Install from the GitHub repository (`python3 vol.py -h` to check); Linux and macOS images need symbol tables.

### Questions

No answers needed.

### Common Struggles

- Copying Volatility 2 commands into Volatility 3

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

### Insight

For a VM, the hypervisor's file avoids running any tool inside the compromised guest.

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

### Insight

A process in psscan but not pslist is either terminated or deliberately hidden; check which.

---

## Task 8: Hunting and Detection

**Room Objective:**  
Find injected code and known patterns.

### Key Learning

- `windows.malfind` flags executable memory (RWE or RX) without a backing file, showing hex, ASCII and disassembly. An `MZ` header means an injected executable; other content may be shellcode
- `windows.yarascan` searches memory with YARA rules from a file or the command line

### Common Struggles

- Treating every malfind hit as malicious; JIT compilers also create executable memory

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

### Insight

Start these after you have a lead; hundreds of entries without a hypothesis go nowhere.

---

## Task 10: Practical Investigations

**Room Objective:**  
Case 001 is a banking trojan posing as an Adobe document. Case 002 is ransomware, already recovered, needing post-incident analysis.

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

**Explanation:** The process tree linked the decryptor to `tasksche.exe`, dlllist showed networking, and handles exposed the mutex.

### Insight

A random-named folder under `C:\Intel` is a good example of a directory chosen to look vendor-owned.

### Common Struggles

- Special characters in names; copy rather than retype

---

## Task 11: Conclusion

Recommended reading is The Art of Memory Forensics. No answer needed.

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

- Capture memory before isolation steps that reboot the host
- Turn confirmed mutexes and paths into hunts across the estate
