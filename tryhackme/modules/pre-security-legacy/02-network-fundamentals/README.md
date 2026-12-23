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

---

# Room Questions and Answers

## Extending Your Network

### Task 2

#### Q1: OSI layers that firewalls work at?

`3 & 4`

> [!NOTE]
> **Explanation:**  
> Network and transport.

#### Q2: Firewall that tracks the whole connection?

`stateful`

> [!NOTE]
> **Explanation:**  
> Stateful inspection.

#### Q3: Firewall that checks single packets?

`stateless`

> [!NOTE]
> **Explanation:**  
> Stateless filtering.

### Task 3

#### Q1: Flag from the firewall exercise?

`THM{FIREWALLS_RULE}`

> [!NOTE]
> **Explanation:**  
> Awarded once the rule blocks the attack.

### Task 4

#### Q1: VPN technology listed for authenticating data?

`PPP`

> [!NOTE]
> **Explanation:**  
> The room's answer for Point-to-Point Protocol.

#### Q2: VPN technology that uses the IP framework?

`IPSec`

> [!NOTE]
> **Explanation:**  
> IPSec secures IP traffic.

### Task 5

#### Q2: Two layers that switches work at?

`Layer 2,Layer 3`

> [!NOTE]
> **Explanation:**  
> Layer 2 switches frames, layer 3 also routes.

### Task 6

#### Q1: Flag from the network simulator?

`THM{YOU'VE_GOT_DATA}`

> [!NOTE]
> **Explanation:**  
> Awarded once the data is delivered.

---

## Intro to LAN

### Task 1

#### Q4: Cost-efficient topology to set up?

`Bus Topology`

> [!NOTE]
> **Explanation:**  
> A bus uses one shared cable.

#### Q5: Expensive topology to set up and maintain?

`Star Topology`

> [!NOTE]
> **Explanation:**  
> A star needs a cable per device and central hardware.

#### Q6: Flag from the topology lab?

`THM{TOPOLOGY_FLAWS}`

> [!NOTE]
> **Explanation:**  
> Awarded at the end of the lab.

### Task 2

#### Q1: Term for splitting a network into smaller pieces?

`Subnetting`

> [!NOTE]
> **Explanation:**  
> Subnetting separates a network into parts.

#### Q2: Bits in a subnet mask?

`32`

> [!NOTE]
> **Explanation:**  
> An IPv4 mask is 32 bits.

#### Q3: Range of one octet?

`0-255`

> [!NOTE]
> **Explanation:**  
> Eight bits cover 0 to 255.

#### Q5: Address that identifies a device within a network?

`Host Address`

> [!NOTE]
> **Explanation:**  
> The host address.

#### Q6: Device that sends data to another network?

`Default Gateway`

> [!NOTE]
> **Explanation:**  
> The default gateway.

### Task 3

#### Q1: What does ARP stand for?

`Address Resolution Protocol`

> [!NOTE]
> **Explanation:**  
> It maps IP addresses to MAC addresses.

#### Q2: ARP message that asks who has an address?

`Request`

> [!NOTE]
> **Explanation:**  
> A request is answered by a reply.

### Task 4

#### Q1: DHCP message used to find an address?

`DHCP Discover`

> [!NOTE]
> **Explanation:**  
> The client broadcasts a Discover.

#### Q2: DHCP message sent after an offer?

`DHCP Request`

> [!NOTE]
> **Explanation:**  
> The client requests the offered address.

#### Q3: Last DHCP message from the server?

`DHCP ACK`

> [!NOTE]
> **Explanation:**  
> The acknowledgement confirms the lease.

---

## Packets & Frames

### Task 2

#### Q1: TCP header field that protects integrity?

`checksum`

> [!NOTE]
> **Explanation:**  
> The checksum detects corruption.

#### Q2: Order of the three-way handshake?

`SYN,SYN/ACK,ACK`

> [!NOTE]
> **Explanation:**  
> It opens a TCP connection.

### Task 3

#### Q1: Flag at the end of the conversation?

`THM{TCP_CHATTER}`

> [!NOTE]
> **Explanation:**  
> Awarded for ordering the handshake.

### Task 4

#### Q1: What does UDP stand for?

`User Datagram Protocol`

> [!NOTE]
> **Explanation:**  
> Connectionless transport.

#### Q2: Type of connection UDP is?

`stateless`

> [!NOTE]
> **Explanation:**  
> No state is kept between packets.

### Task 5

#### Q1: Flag from the port challenge?

`THM{YOU_CONNECTED_TO_A_PORT}`

> [!NOTE]
> **Explanation:**  
> Awarded for connecting to the right port.

---

# Additional Room Questions

> [!NOTE]
> I completed the room a long time ago and no longer have access to it or to my answers for these questions, so these particular answers are taken from the walkthroughs referenced here, with credit to their authors. All other answers in this writeup are my own.

## What is Networking?

References: [THM Flags](https://thmflags.gitbook.io/thm-walkthroughs/difficulty-info/what-is-networking)

### Task 1

#### Q1: Key term for connected devices?

`Network`

> [!NOTE]
> **Explanation:**  
> Devices linked to share data.

### Task 2

#### Q1: Who invented the World Wide Web?

`Tim Berners-Lee`

> [!NOTE]
> **Explanation:**  
> The web runs on top of the internet.

### Task 3

#### Q1: What does IP stand for?

`Internet Protocol`

> [!NOTE]
> **Explanation:**  
> It addresses and routes packets.

#### Q2: Name of each section of an IP address?

`Octet`

> [!NOTE]
> **Explanation:**  
> Each is eight bits.

#### Q3: Sections in an IPv4 address?

`4`

> [!NOTE]
> **Explanation:**  
> Four octets make 32 bits.

#### Q4: What does MAC stand for?

`Media Access Control`

> [!NOTE]
> **Explanation:**  
> The hardware address of an interface.

#### Q5: Flag after spoofing the MAC address?

`THM{YOU_GOT_ON_TRYHACKME}`

> [!NOTE]
> **Explanation:**  
> The lab trusts the MAC address, which can be changed.

### Task 4

#### Q1: Protocol that ping uses?

`ICMP`

> [!NOTE]
> **Explanation:**  
> Echo request and echo reply.

#### Q2: Command to ping 10.10.10.10?

`ping 10.10.10.10`

> [!NOTE]
> **Explanation:**  
> `ping` followed by the address.

#### Q3: Flag from pinging 8.8.8.8?

`THM{I_PINGED_THE_SERVER}`

> [!NOTE]
> **Explanation:**  
> Shown by the lab after the ping.

### Task 5

#### Q1: Join the Intro to LAN room

No answer needed.
