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

---

# Room Questions and Answers

## Client-Server Basics

### Task 2

#### Q1: What identifies a service on a server?

`Port`

> [!NOTE]
> **Explanation:**  
> The port number.

#### Q2: What is a server's address called?

`Internet protocol address`

> [!NOTE]
> **Explanation:**  
> Its IP address.

### Task 3

#### Q1: Host in the example URL?

`www.iamlearning.thm`

> [!NOTE]
> **Explanation:**  
> The domain between the scheme and the path.

#### Q2: Scheme in the example URL?

`https`

> [!NOTE]
> **Explanation:**  
> The part before `://`.

---

## Cloud Computing Fundamentals

### Task 2

#### Q1: Cloud trait that handles a sudden rise in use?

`Scalability`

> [!NOTE]
> **Explanation:**  
> Capacity grows with demand.

#### Q2: Most common deployment type?

`Public Cloud`

> [!NOTE]
> **Explanation:**  
> The public cloud.

#### Q3: Service model where you only develop the application?

`PaaS`

> [!NOTE]
> **Explanation:**  
> Platform as a Service manages the infrastructure.

### Task 3

#### Q1: Total cost with two study machines stopped?

`30`

> [!NOTE]
> **Explanation:**  
> Stopped machines stop adding cost.

#### Q2: Monthly cost of an m5.large?

`70`

> [!NOTE]
> **Explanation:**  
> Read from the lab's price list.

#### Q3: Cost with only the new instances running?

`150`

> [!NOTE]
> **Explanation:**  
> Summed from the running instances.

#### Q4: Cost after adding a third t3a.small?

`188`

> [!NOTE]
> **Explanation:**  
> The new machine is added to the total.

---

## Virtualisation Basics

### Task 2

#### Q1: What do multiple applications share with virtualisation?

`physical server`

> [!NOTE]
> **Explanation:**  
> One physical server.

### Task 3

#### Q2: What suits many small applications on one machine?

`containers`

> [!NOTE]
> **Explanation:**  
> Containers share the host kernel and stay light.

### Task 4

#### Q1: Longest running lab machine?

`Monitoring-SYS`

> [!NOTE]
> **Explanation:**  
> Compared by uptime.

#### Q2: Machine using the most memory?

`DB-Cluster-01`

> [!NOTE]
> **Explanation:**  
> Compared by memory use.

#### Q3: Running VMs after fixing Mail-SERVER?

`8`

> [!NOTE]
> **Explanation:**  
> Counted after the fix.

#### Q4: Physical host with most VMs?

`HV-PROD-02`

> [!NOTE]
> **Explanation:**  
> Counted per host.

---

# Additional Room Questions

> [!NOTE]
> I completed these rooms a long time ago and no longer have my answers to these questions, so these particular answers are taken from the sources referenced here, with credit to their authors. All other answers in this writeup are my own.

## Inside a Computer System

References: the room's [Cold Boot lab](https://labs.tryhackme.com/rooms/coldboot)

### Task 1

#### Q1: Code for completing stage 1, the processor?

`cpu`

> [!NOTE]
> **Explanation:**  
> Stage 1 fits the CPU.

#### Q2: Code for completing stage 2, the memory?

`ram`

> [!NOTE]
> **Explanation:**  
> Stage 2 fits the RAM.

#### Q3: Code for completing stage 3, the storage?

`ssd`

> [!NOTE]
> **Explanation:**  
> Stage 3 fits the SSD.

#### Q4: Code for completing stage 4, the graphics card?

`gpu`

> [!NOTE]
> **Explanation:**  
> Stage 4 fits the GPU.

#### Q5: Code for completing stage 5, the power supply?

`psu`

> [!NOTE]
> **Explanation:**  
> Stage 5 fits the PSU.

#### Q6: Code for completing stage 6, networking?

`network-adapter`

> [!NOTE]
> **Explanation:**  
> Stage 6 fits the network adapter.

#### Q7: Code for completing stage 7, the external ports?

`io-panel`

> [!NOTE]
> **Explanation:**  
> Stage 7 fits the I/O panel.

#### Q8: Primary function of the GPU?

`Renders images and visual output to the screen`

> [!NOTE]
> **Explanation:**  
> The GPU handles visual output.

#### Q9: What does the PSU do?

`Converts mains electricity into the voltages each component needs`

> [!NOTE]
> **Explanation:**  
> Components cannot use mains power directly.

#### Q10: What happens if the CPU is missing?

`Nothing executes — the machine cannot function at all`

> [!NOTE]
> **Explanation:**  
> The CPU runs every instruction.

#### Q11: Role of the motherboard?

`It connects and routes communication between all components`

> [!NOTE]
> **Explanation:**  
> Every part plugs into it.

#### Q12: Code for completing the room?

`flag`

> [!NOTE]
> **Explanation:**  
> The lab's final step after the boot.

## Computer Types

References: the room's [Data Trail lab](https://labs.tryhackme.com/rooms/datatrail)

### Task 1

#### Q1: Machine that processed the surveillance footage?

`workstation`

> [!NOTE]
> **Explanation:**  
> Heavy video work suits a workstation.

#### Q2: Machine that holds the network log?

`server`

> [!NOTE]
> **Explanation:**  
> The log is searched on the server.

#### Q3: Machine that holds the recovered browser profile?

`laptop`

> [!NOTE]
> **Explanation:**  
> A portable everyday computer.

#### Q4: Machine that scanned the archive?

`desktop`

> [!NOTE]
> **Explanation:**  
> The everyday office machine.

#### Q5: Device that received the location SMS?

`mobile`

> [!NOTE]
> **Explanation:**  
> A handheld device with a camera scans the QR code.

#### Q6: Class of device disabled to stop the intrusion?

`iot-devices`

> [!NOTE]
> **Explanation:**  
> Connected single-purpose devices widen the attack surface.
