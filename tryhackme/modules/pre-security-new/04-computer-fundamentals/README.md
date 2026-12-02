# TryHackMe Module: Computer Fundamentals

**Path:** Pre Security (New)  
**Module Type:** Theory  
**Difficulty:** Beginner  
**Status:** Completed  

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
