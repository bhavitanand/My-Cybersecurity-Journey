# TryHackMe Room: Core Windows Processes

**Path:** Stand-alone room (Endpoint Analysis)  
**Module Type:** Theory with live inspection  
**Difficulty:** Easy  
**Status:** Completed  

---

# Summary

To spot a malicious process you have to know what normal looks like. This room goes through the core Windows processes with their expected path, parent, instance count, account and start time, and the signs that something is imitating them. EDR and antivirus can be bypassed, so the analyst's baseline matters.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Why baselines | ✔ |
| 2 | Task Manager | Native view and limits | ✔ |
| 3 | System | PID 4 | ✔ |
| 4 | smss.exe | Session manager | ✔ |
| 5 | csrss.exe | Windows subsystem | ✔ |
| 6 | wininit.exe | Session 0 start | ✔ |
| 7 | services.exe | Service Control Manager | ✔ |
| 8 | svchost.exe | Service host | ✔ |
| 9 | lsass.exe | Authentication | ✔ |
| 10 | winlogon.exe | Interactive logon | ✔ |
| 11 | explorer.exe | User shell | ✔ |
| 12 | Conclusion | Others to learn | ✔ |

---

# Key Concepts Covered (Module-Level)

- Parent and child relationships
- Sessions 0 and 1
- Processes whose parents have exited
- Masquerading and misspelling
- svchost service groups and ServiceDLL

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Key Learning

Antivirus alone is no longer enough, and EDR is not perfect. When something is flagged, someone has to decide whether it is normal.

---

### Why a Baseline Beats a Signature

Antivirus matches what is already known to be bad. A baseline works the other way round: it records what is known to be normal, so anything else stands out even if nobody has seen it before. When a tool flags a process, the analyst has to decide whether it is benign, and that decision needs five facts about the genuine process: path, parent, number of instances, account and start time.

---

### Q1: Read and deployed

No answer needed.

---

## Task 2: Task Manager

**Room Objective:**  
Use the built-in tool and know what it lacks.

### Key Learning

Useful columns: Type, Publisher, PID, Process name, Command line, CPU, Memory, Image path. Task Manager shows **no parent process**, so use Process Hacker or Process Explorer. PIDs are not start order. Command line equivalents: `tasklist`, `Get-Process`, `wmic`.

---

### Reading Task Manager Properly

The Processes tab groups entries as apps, background processes and Windows processes. The Details tab is the useful one for investigation, especially after adding **Image path name** and **Command line**. A process can borrow a trusted name, but it then has to explain where it lives and how it was started.

Task Manager's limit is lineage. A low PID on an `svchost.exe` does not mean it started before `services.exe`, because PIDs are not handed out in start order. Without a parent column the relationship has to come from Process Explorer, Process Hacker or the command line.

---

### Q1: Next task

No answer needed.

---

## Task 3: System

### Key Learning

Hosts kernel-mode system threads. PID is always 4, one instance, Local System, Session 0, started at boot. Parent is none (Process Hacker shows System Idle Process, with image `ntoskrnl.exe`).

**Unusual:** a different parent or PID, several instances, not in Session 0.

---

### User Mode and Kernel Mode

User-mode processes get their own address space and cannot touch hardware or kernel memory directly. Kernel-mode code runs with full privilege. The System process holds kernel-mode threads that execute code from `ntoskrnl.exe` and drivers, which is why it has no ordinary image and no user address space. Tools differ here: Process Explorer shows no path or parent, while Process Hacker shows the kernel image and System Idle Process as parent. Both are correct, and knowing this avoids a false alarm.

---

### Q1: What PID should System always be?

4

---

## Task 4: smss.exe

### Key Learning

First user-mode process. Creates sessions: `csrss.exe` and `wininit.exe` in Session 0, `csrss.exe` and `winlogon.exe` in Session 1. It copies itself into each new session and the copy exits. Also sets environment variables and paging files and launches subsystems listed under `Session Manager\Subsystems`.

**Unusual:** parent not System, path outside System32, lingering extra instances, not SYSTEM, odd Subsystem entries.

---

### Sessions

Session 0 is reserved for the operating system and services and is isolated from users. Session 1 and later belong to interactive logons. `smss.exe` builds each session by copying itself, letting the copy start that session's processes, and having the copy exit. This is why several core processes appear to have no parent: it is expected, and a **living** parent on them is the anomaly.

---

### Q1: Besides csrss.exe, what does smss.exe spawn in Session 1?

winlogon.exe

---

## Task 5: csrss.exe

### Key Learning

User-mode side of the Windows subsystem: console windows, thread creation and deletion, API support, drive letters, shutdown. Terminating it crashes the system. Two or more instances; the creating smss.exe has exited.

**Unusual:** a live parent, another path, misspellings, not SYSTEM.

### Q1: What process had PIDs 384 and 488?

smss.exe

**Explanation:** Those are the exited session copies shown as the parents.

---

## Task 6: wininit.exe

### Key Learning

Starts `services.exe`, `lsass.exe` and, with Credential Guard, `lsaiso.exe`. One instance, SYSTEM, parent exited.

### Q1: Which process may be absent without Credential Guard?

lsaiso.exe

---

## Task 7: services.exe

### Key Learning

Service Control Manager: loads, starts and stops services (queried with `sc.exe`), stored in `HKLM\System\CurrentControlSet\Services`. Loads auto-start drivers, sets LastKnownGood after a successful logon, and parents svchost, spoolsv, msmpeng, dllhost. Parent is wininit.exe, one instance.

### Q1: How many instances of services.exe should run?

1

---

## Task 8: svchost.exe

### Key Learning

Hosts services implemented as DLLs, named in `Services\<name>\Parameters\ServiceDll`. Legitimate instances are launched with `-k <group>`. Since Windows 10 1703 with more than 3.5 GB of RAM, services mostly get their own host. Many instances, parent services.exe, accounts vary.

**Unusual:** other parent or path, `scvhost.exe`, missing `-k`, a malicious ServiceDll.

---

### Service Hosting

Packing several DLL-based services into one host saves memory, at the cost that one crash affects its neighbours. On newer systems with more memory each service usually gets its own host. For an investigator the chain to follow is service name, then the `-k` group on the command line, then the `ServiceDll` value in the registry, then the DLL on disk and its signature.

---

### Q1: Which single-letter parameter should always be present?

k

### Insight

A perfectly legitimate svchost can run a malicious DLL, so check ServiceDll as well as the process.

---

## Task 9: lsass.exe

### Key Learning

Enforces security policy: verifies logons, handles password changes, creates tokens, writes the Security log. Packages are listed under `Control\Lsa`. A prime target for credential dumping (mimikatz) and imitation. One instance, parent wininit.exe.

---

### Why LSASS Matters

LSASS verifies logons and creates access tokens, so it holds credential material in memory. That gives attackers two separate tricks: reading its memory, and running a lookalike under a near-identical name. They need different detections, one watching access to the process and one checking names and paths. Credential Guard, which adds `lsaiso.exe`, isolates secrets to make memory reading much less rewarding.

---

### Q1: Parent process of LSASS?

wininit.exe

### Insight

Besides fake copies, watch for processes opening a handle to the real lsass.

---

## Task 10: winlogon.exe

### Key Learning

Handles Ctrl+Alt+Del, loads the profile (NTUSER.DAT into HKCU), locks the screen; userinit.exe then loads the shell. One or more instances; parent smss.exe has exited. The registry `Winlogon\Shell` value should be `explorer.exe`.

### Q1: Non-existent parent of winlogon.exe?

smss.exe

---

## Task 11: explorer.exe

### Key Learning

Desktop, taskbar and file browsing. Path `C:\Windows\explorer.exe`, runs as the logged-in user, started by userinit.exe which exits, and has many children.

**Unusual:** a live parent, another path, unknown user, outbound TCP connections.

---

### The Logon Chain

`winlogon.exe` takes the secure attention sequence and loads the profile, `userinit.exe` runs the configured shell, then exits. Two registry values in that chain are persistence targets: anything added to `Winlogon\Shell` or run alongside userinit starts at every logon.

---

### Q1: Non-existent parent of explorer.exe?

userinit.exe

---

## Task 12: Conclusion

Also learn RuntimeBroker.exe and taskhostw.exe. No answer needed.

---

### Applying the Baseline

| Observation | Why it is suspicious | Next check |
|-------------|----------------------|------------|
| `svchost.exe` started by `explorer.exe` | Wrong parent | Command line, hash, user |
| `lsass.exe` twice | Only one is normal | Paths of both |
| `scvhost.exe` | Misspelled name | Signature and creation time |
| `explorer.exe` with outbound connections | Shell is not expected to | Loaded modules |
| `csrss.exe` run by a normal user | Should be SYSTEM | How it was launched |

---


---

# Tools / Technologies Introduced

- Task Manager, Process Explorer, Process Hacker, sc.exe, tasklist

---

# Cheat Sheet

| Process | Parent | Count | User |
|---------|--------|-------|------|
| System (PID 4) | none | 1 | SYSTEM |
| smss.exe | System | 1 master | SYSTEM |
| csrss.exe | exited smss | 2+ | SYSTEM |
| wininit.exe | exited smss | 1 | SYSTEM |
| services.exe | wininit | 1 | SYSTEM |
| svchost.exe | services | many | varies |
| lsass.exe | wininit | 1 | SYSTEM |
| winlogon.exe | exited smss | 1+ | SYSTEM |
| explorer.exe | exited userinit | 1+ per user | user |

---

# Reflection

This table is what makes Volatility and EDR process trees readable.

### From a SOC / DFIR POV

- Check path, parent, command line, user and count together
- Alert on near-miss names and system names outside System32
