<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-pre-security-legacy-02-network-fundamentals.svg" alt="Network Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Module: Network Fundamentals

**Path:** Pre Security (Legacy)  
**Module Type:** Theory + Light Hands-on  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/whatisnetworking"><img src="https://cdn-images.tryhackme.com/room-icons/presec-room-image4.png" width="56" alt="What is Networking?" title="What is Networking?"></a>
  <a href="https://tryhackme.com/room/introtolan"><img src="https://cdn-images.tryhackme.com/room-icons/presec-room-image5.png" width="56" alt="Intro to LAN" title="Intro to LAN"></a>
  <a href="https://tryhackme.com/room/osimodelzi"><img src="https://cdn-images.tryhackme.com/room-icons/presec-room-image6.png" width="56" alt="OSI Model" title="OSI Model"></a>
  <a href="https://tryhackme.com/room/packetsframes"><img src="https://cdn-images.tryhackme.com/room-icons/presec-room-image7.png" width="56" alt="Packets &amp; Frames" title="Packets &amp; Frames"></a>
  <a href="https://tryhackme.com/room/extendingyournetwork"><img src="https://cdn-images.tryhackme.com/room-icons/presec-room-image8.png" width="56" alt="Extending Your Network" title="Extending Your Network"></a>
</p>
<!-- /viz:icons -->

---

## Summary

This module builds the networking base: what a network is, how LANs work, the OSI model, how data is encapsulated into packets and frames, and how networks connect to the internet.

---

## Rooms in This Module

| Order | Room Name | Primary Focus | Status |
|-------|-----------|---------------|--------|
| 1 | What is Networking? | Core Networking Concepts | ✔ |
| 2 | Intro to LAN | Local Area Networks | ✔ |
| 3 | OSI Model | Layered Network Model | ✔ |
| 4 | Packets & Frames | Data Transmission | ✔ |
| 5 | Extending Your Network | Internet Connectivity | ✔ |

---

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Network Fundamentals))
    What is Networking?
      Core Networking Concepts
    Intro to LAN
      Local Area Networks
    OSI Model
      Layered Network Model
    Packets & Frames
      Data Transmission
    Extending Your Network
      Internet Connectivity
```

---
<!-- /viz:diagram -->

# Room Notes & Key Learnings

---

## What is Networking?

### Core Concepts

- IP Address
- Public vs Private IP
- MAC Address
- Router
- Switch
- Port numbers

### IP Address

An IP address uniquely identifies a device on a network.

- Private IP ranges:
  - 10.0.0.0/8
  - 172.16.0.0–172.31.255.255
  - 192.168.0.0/16

Public IP addresses are routable on the internet.

---

## Intro to LAN

### LAN (Local Area Network)

A LAN connects devices within a limited area such as:

- Office
- School
- Home

Key components:

- Switches (Layer 2)
- Routers (Layer 3)
- Access points

---

## OSI Model

7-Layer Model:

1. Physical – Cables, electrical signals  
2. Data Link – MAC addressing, frames  
3. Network – IP addressing, routing  
4. Transport – TCP/UDP, ports  
5. Session – Session management  
6. Presentation – Encryption, encoding  
7. Application – HTTP, FTP, DNS  

Security analysis often maps attacks to OSI layers.

Example:
- ARP spoofing → Layer 2  
- IP spoofing → Layer 3  
- Port scanning → Layer 4  

---

## Packets & Frames

### Encapsulation Process

Data moves down the OSI stack and gets wrapped in headers.

Application data → TCP header → IP header → Frame header

### TCP vs UDP

TCP:
- Connection-oriented
- Reliable
- Uses handshake (3-way handshake)

UDP:
- Connectionless
- Faster
- No reliability guarantee

---

## Extending Your Network

### Key Concepts

- NAT (Network Address Translation)
- DNS role
- Internet Service Provider (ISP)

NAT allows multiple private devices to share one public IP.

Routers connect LANs to the internet.
