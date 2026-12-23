<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-pre-security-new-04-computer-fundamentals.svg" alt="Computer Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Module: Computer Fundamentals

**Path:** Pre Security (New)  
**Module Type:** Theory  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/virtualisationbasics"><img src="https://cdn-images.tryhackme.com/room-icons/1773400177898-Room_Image-2.png" width="56" alt="Virtualisation Basics" title="Virtualisation Basics"></a>
  <a href="https://tryhackme.com/room/cloudcomputingfundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/1773400183488-Room_Image-4.png" width="56" alt="Cloud Computing Fundamentals" title="Cloud Computing Fundamentals"></a>
  <a href="https://tryhackme.com/room/clientserverbasics"><img src="https://cdn-images.tryhackme.com/room-icons/1773400170483-Room_Image-1.png" width="56" alt="Client-Server Basics" title="Client-Server Basics"></a>
  <a href="https://tryhackme.com/room/computertypesDt"><img src="https://cdn-images.tryhackme.com/room-icons/1773400161307-Room_Image-3.png" width="56" alt="Computer Types" title="Computer Types"></a>
</p>
<!-- /viz:icons -->

---

## Summary

New in this path. Covers how computers work internally and how modern infrastructure (servers, virtual machines, cloud) is structured, before moving into operating systems.

---

## Rooms in This Module

| Order | Room Name | Primary Focus | Status |
|-------|-----------|---------------|--------|
| 1 | Inside a Computer System | Hardware Basics | ✔ |
| 2 | Computer Types | System Classifications | ✔ |
| 3 | Client-Server Basics | Infrastructure Model | ✔ |
| 4 | Virtualisation Basics | Hypervisors & VMs | ✔ |
| 5 | Cloud Computing Fundamentals | Cloud Models | ✔ |

---

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Computer Fundamentals))
    Inside a Computer System
      Hardware Basics
    Computer Types
      System Classifications
    Client-Server Basics
      Infrastructure Model
    Virtualisation Basics
      Hypervisors & VMs
    Cloud Computing Fundamentals
      Cloud Models
```

---
<!-- /viz:diagram -->

# Room Notes & Key Learnings

### Rooms Covered:
- Inside a Computer System
- Computer Types
- Client-Server Basics
- Virtualisation Basics
- Cloud Computing Fundamentals

---

## Section Overview

This section introduced foundational infrastructure knowledge that was not present in the Legacy path. Instead of jumping directly into operating systems, this module focused on how computers function internally and how modern infrastructure is structured.

---

## What I Learned from Each Room

### Inside a Computer System

**Focus:**
- CPU, RAM, storage roles
- Input/output devices
- How data flows through hardware

**Key Learning:**
- CPU executes instructions.
- RAM stores temporary working data.
- Storage retains persistent data.
- Performance bottlenecks often stem from resource limitations.

**Security Relevance:**
Understanding system internals is critical when analyzing:
- Memory-based malware
- Disk artifacts in forensics
- Resource exhaustion attacks

---

### Computer Types

**Focus:**
- Desktops, servers, embedded systems
- Differences between personal and enterprise systems

**Key Learning:**
- Servers prioritize availability and reliability.
- Embedded systems may lack security hardening.
- Infrastructure diversity affects attack surface.

**Security Relevance:**
Different device classes require different security strategies.

---

### Client-Server Basics

**Focus:**
- Client requests
- Server responses
- Centralized service architecture

**Key Learning:**
- Servers host resources.
- Clients consume services.
- Authentication and authorization typically occur server-side.

**Security Relevance:**
Most attacks target the server side.
Understanding this model helps in:
- Log correlation
- Identifying lateral movement
- Authentication abuse detection

---

### Virtualisation Basics

**Focus:**
- Hypervisors
- Virtual machines
- Resource abstraction

**Key Learning:**
- Type 1 vs Type 2 hypervisors
- Multiple VMs can run on one physical host
- Isolation depends on hypervisor security

**Security Relevance:**
- VM escape risks
- Snapshot misuse
- Virtual network misconfiguration

---

### Cloud Computing Fundamentals

**Focus:**
- IaaS, PaaS, SaaS
- Public vs Private vs Hybrid cloud

**Key Learning:**
- Shared responsibility model
- Cloud misconfiguration is a major risk
- Identity management is critical in cloud environments

**Security Relevance:**
Modern SOC & DFIR investigations often involve:
- Cloud audit logs
- Identity misuse
- Misconfigured storage buckets
