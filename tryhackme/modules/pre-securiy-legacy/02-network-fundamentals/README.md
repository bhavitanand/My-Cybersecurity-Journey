# TryHackMe Module: Network Fundamentals

**Path:** Pre Security (Legacy)  
**Module Type:** Theory + Light Hands-on  
**Difficulty:** Beginner  
**Status:** Completed  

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

# Room Notes & Key Learnings

---

## 🔹 What is Networking?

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

## 🔹 Intro to LAN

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

## 🔹 OSI Model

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

## 🔹 Packets & Frames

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

## 🔹 Extending Your Network

### Key Concepts

- NAT (Network Address Translation)
- DNS role
- Internet Service Provider (ISP)

NAT allows multiple private devices to share one public IP.

Routers connect LANs to the internet.
