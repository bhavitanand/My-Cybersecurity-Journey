# TryHackMe Module: Operating Systems Basics

**Path:** Pre Security (New)  
**Module Type:** Theory + Hands-on  
**Difficulty:** Beginner  
**Status:** Completed  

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
