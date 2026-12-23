<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-pre-security-legacy-05-windows-fundamentals.svg" alt="Windows Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Module: Windows Fundamentals

**Path:** Pre Security (Legacy)  
**Module Type:** Hands-on (VM)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/windowsfundamentals1xbx"><img src="https://cdn-images.tryhackme.com/room-icons/windowsfundamentals1xbx-1785241454665.png" width="56" alt="Windows Fundamentals 1" title="Windows Fundamentals 1"></a>
  <a href="https://tryhackme.com/room/windowsfundamentals2x0x"><img src="https://cdn-images.tryhackme.com/room-icons/windowsfundamentals2x0x-1785241454868.png" width="56" alt="Windows Fundamentals 2" title="Windows Fundamentals 2"></a>
  <a href="https://tryhackme.com/room/windowsfundamentals3xzx"><img src="https://cdn-images.tryhackme.com/room-icons/windowsfundamentals3xzx-1785241455111.png" width="56" alt="Windows Fundamentals 3" title="Windows Fundamentals 3"></a>
</p>
<!-- /viz:icons -->

---

## Summary

This module covers Windows structure (NTFS, users, UAC), the built-in system utilities, and the OS security mechanisms (Defender, firewall, BitLocker, VSS).

---

## Rooms in This Module

| Order | Room Name | Primary Focus | Status |
|-------|-----------|---------------|--------|
| 1 | Windows Fundamentals 1 | OS Structure | ✔ |
| 2 | Windows Fundamentals 2 | System Utilities | ✔ |
| 3 | Windows Fundamentals 3 | Windows Security | ✔ |

---

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Windows Fundamentals))
    Windows Fundamentals 1
      OS Structure
    Windows Fundamentals 2
      System Utilities
    Windows Fundamentals 3
      Windows Security
```

---
<!-- /viz:diagram -->

# Room Notes & Key Learnings

Windows dominates enterprise environments. Understanding its structure is essential for endpoint monitoring and incident response.

---

## Windows Fundamentals 1 – Core OS Structure

---

### Windows Editions

- Home
- Pro
- Server Editions

Pro includes BitLocker (not available in Home).

---

### Desktop & GUI

Key components:

- Start Menu
- Taskbar
- Notification Area
- Action Center

GUI provides user interaction layer over system processes.

---

### NTFS (New Technology File System)

Features:

- File permissions (ACLs)
- Encryption (EFS)
- Journaling
- Alternate Data Streams (ADS)

ADS allows hidden data storage:

file.txt:hiddenstream

Malware may hide payloads in ADS.

---

### System32 Folder

Path:

C:\Windows\System32

Contains critical system files and executables.

Environment variable:

%windir%

System32 is commonly abused in:
- Living Off The Land attacks
- DLL hijacking
- Persistence mechanisms

---

### User Accounts & Groups

Account types:

- Administrator
- Standard User
- Guest

Management tool:

lusrmgr.msc

User profiles located at:

C:\Users<username>

---

### UAC (User Account Control)

Purpose:
Prevent unauthorized privilege escalation.

Security levels:
- Always notify
- Default notify
- Notify without dimming
- Never notify

UAC bypass attempts are common in malware campaigns.

---

### Task Manager

Shortcut:

Ctrl + Shift + Esc

Functions:
- View running processes
- Monitor CPU, Memory
- Startup programs

Critical for:
- Process anomaly detection
- Identifying suspicious executables

---

## Windows Fundamentals 2 – System Utilities

---

### MSConfig (System Configuration)

Command:

msconfig

Tabs:
- General
- Boot
- Services
- Startup
- Tools

Startup items may indicate persistence.

---

### Computer Management

Command:

compmgmt.msc

Includes:

- Task Scheduler
- Event Viewer
- Shared Folders
- Device Manager
- Services

---

### Task Scheduler

Persistence method:
Malware creates scheduled tasks.

Investigate triggers:
- At startup
- At logon
- Specific time

---

### Event Viewer

Command:

eventvwr.msc

Log categories:

- Application
- Security
- System
- Setup
- Forwarded Events

Security log is essential for:
- Logon attempts
- Privilege escalation
- Account modifications

---

### Resource Monitor

Command:

resmon.exe

Monitors:
- CPU
- Memory
- Disk
- Network

Useful for identifying:
- Beaconing malware
- Resource spikes

---

### Command Prompt

Commands:

| Command | Purpose |
|----------|-----------|
| `hostname` | Machine name |
| `whoami` | Current user |
| `ipconfig` | Network config |
| `ipconfig /all` | Detailed config |
| `netstat -ano` | Active connections |
| `net user` | User accounts |
| `cls` | Clear screen |

Netstat reveals C2 communication attempts.

---

### System Information

Command:

msinfo32.exe

Displays:
- Hardware
- Components
- Software environment
- Environment variables

Example variable:

ComSpec = %SystemRoot%\system32\cmd.exe

---

## Windows Fundamentals 3 – Security Mechanisms

---

### Windows Update

Command:

control /name Microsoft.WindowsUpdate

Patch Tuesday releases.

Unpatched systems are high-risk.

---

### Windows Security

Protection areas:

- Virus & threat protection
- Firewall & network protection
- App & browser control
- Device security

Status indicators:
- Green → Protected
- Yellow → Warning
- Red → Immediate action required

---

### Microsoft Defender

Features:

- Real-time protection
- Cloud-delivered protection
- Controlled folder access
- Exclusions list
- Threat history

Security concern:
Defender exclusions can hide malware.

---

### Firewall

Host-based firewall.
Controls inbound/outbound traffic.

Misconfigurations can allow lateral movement.

---

### TPM (Trusted Platform Module)

Hardware crypto-processor.

Used for:
- BitLocker
- Secure boot

Provides hardware-based protection.

---

### BitLocker

Full disk encryption.

Without TPM:
Requires startup key.

Protects data at rest.

---

### Volume Shadow Copy Service (VSS)

Creates restore snapshots.

Command often abused by ransomware:

vssadmin delete shadows

Deleting shadow copies prevents recovery.
