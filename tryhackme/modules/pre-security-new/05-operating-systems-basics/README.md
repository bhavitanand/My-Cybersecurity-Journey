<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-pre-security-new-05-operating-systems-basics.svg" alt="Operating Systems Basics banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Module: Operating Systems Basics

**Path:** Pre Security (New)  
**Module Type:** Theory + Hands-on  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/windowscommandline"><img src="https://cdn-images.tryhackme.com/room-icons/windowscommandline-1785241454442.png" width="56" alt="Windows Command Line" title="Windows Command Line"></a>
  <a href="https://tryhackme.com/room/operatingsystemsintroduction"><img src="https://cdn-images.tryhackme.com/room-icons/1773400208698-Room_Image-5.png" width="56" alt="Operating Systems: Introduction" title="Operating Systems: Introduction"></a>
  <a href="https://tryhackme.com/room/windowsbasics"><img src="https://cdn-images.tryhackme.com/room-icons/1773400216298-Room_Image-8.png" width="56" alt="Windows Basics" title="Windows Basics"></a>
  <a href="https://tryhackme.com/room/operatingsystemsecurity"><img src="https://cdn-images.tryhackme.com/room-icons/1773400267726-Room_Image-9.png" width="56" alt="Operating System Security" title="Operating System Security"></a>
  <a href="https://tryhackme.com/room/linuxclibasics"><img src="https://cdn-images.tryhackme.com/room-icons/linuxclibasics-1785241446878.png" width="56" alt="Linux CLI Basics" title="Linux CLI Basics"></a>
  <a href="https://tryhackme.com/room/windowsclibasics"><img src="https://cdn-images.tryhackme.com/room-icons/1773400260703-Room_Image-7.png" width="56" alt="Windows CLI Basics" title="Windows CLI Basics"></a>
</p>
<!-- /viz:icons -->

---

## Summary

Re-structured from the Legacy OS content. Reinforces OS fundamentals with more emphasis on command-line literacy and built-in security mechanisms.

---

## Rooms in This Module

| Order | Room Name | Primary Focus | Status |
|-------|-----------|---------------|--------|
| 1 | Operating Systems: Introduction | OS Concepts | ✔ |
| 2 | Windows Basics | Windows Overview | ✔ |
| 3 | Linux CLI Basics | Linux Command Line | ✔ |
| 4 | Windows CLI Basics | Windows Command Line | ✔ |
| 5 | Operating System Security | OS Security Controls | ✔ |

---

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Operating Systems Basics))
    Operating Systems Introduction
      OS Concepts
    Windows Basics
      Windows Overview
    Linux CLI Basics
      Linux Command Line
    Windows CLI Basics
      Windows Command Line
    Operating System Security
      OS Security Controls
```

---
<!-- /viz:diagram -->

# Room Notes & Key Learnings

### Rooms Covered:
- Operating Systems: Introduction
- Windows Basics
- Linux CLI Basics
- Windows CLI Basics
- Operating System Security

---

## Section Overview

This section consolidated OS fundamentals from the Legacy path but reinforced command-line literacy and security mechanisms more explicitly.

---

## What I Learned from Each Room

### Operating Systems: Introduction

**Focus:**
- Kernel vs user space
- Process management
- Memory handling

**Key Learning:**
- OS manages hardware resources.
- Processes run in isolation.
- Access control is enforced by OS permissions.

**Security Relevance:**
OS structure understanding is essential for:
- Privilege escalation analysis
- Process injection detection

---

### Windows Basics

**Focus:**
- File system (NTFS)
- User accounts
- System utilities

**Key Learning:**
- ACL-based permissions
- User roles and privilege levels
- Importance of Windows Event Logs

**Security Relevance:**
Enterprise environments heavily rely on Windows.
Event logs are central to investigations.

---

### Linux CLI Basics

**Focus:**
- File navigation
- Permissions
- Process inspection

**Key Learning:**
- File permission model (rwx)
- Ownership management
- Process visibility using CLI

**Security Relevance:**
Linux servers dominate cloud infrastructure.
CLI fluency is required for incident analysis.

---

### Windows CLI Basics

**Focus:**
- Command prompt usage
- Network inspection
- Process monitoring

**Key Learning:**
- `ipconfig`, `netstat`, `tasklist`
- Identifying active connections
- Understanding service states

**Security Relevance:**
Critical for:
- Detecting beaconing
- Identifying suspicious processes

---

### Operating System Security

**Focus:**
- Firewalls
- Antivirus
- OS hardening

**Key Learning:**
- Importance of patching
- Host-based firewall controls
- Built-in OS protections

**Security Relevance:**
Defense starts at endpoint level.
