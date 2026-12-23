<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-03-recon-osint-networking-nmap-live-host-discovery.svg" alt="Nmap Live Host Discovery banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Nmap Live Host Discovery

**Path:** Stand-alone room (Network Security, first of the Nmap series)  
**Module Type:** Mixed (simulator and live network)  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/nmap01"><img src="https://cdn-images.tryhackme.com/room-icons/62a7685ca6e7ce005d3f3afe-1778939441152" width="110" alt="Nmap Live Host Discovery room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/nmap01"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

Before scanning ports you need to know which hosts exist. This room explains host discovery with ARP, ICMP, TCP and UDP probes, how privilege changes what Nmap sends, and why one probe type is never enough.

> **Any response, even a refusal, proves the host is there.**

> Note: I completed this room a long time ago and no longer have my answers to the graded questions, so the ones further down are from a referenced public walkthrough.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Why discovery first | ✔ |
| 2 | Subnetworks | ARP boundaries | ✔ |
| 3 | TCP/IP layers | Probes by layer | ✔ |
| 4 | Enumerating Targets | Target syntax | ✔ |
| 5 | ARP discovery | Local subnet | ✔ |
| 6 | ICMP discovery | Echo, timestamp, mask | ✔ |
| 7 | TCP and UDP discovery | SYN, ACK, UDP | ✔ |
| 8 | Reverse DNS | Names | ✔ |
| 9 | Summary | Reference | ✔ |

---

# Key Concepts Covered (Module-Level)

- Segment versus subnet
- ARP does not cross routers
- Default discovery behaviour by privilege and location
- Probe and expected reply
- Masscan

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Target list")
    n1("ARP on local segment")
    n2("Live hosts")
    n3("ICMP and TCP probes beyond router")
    n0 --> n1
    n1 --> n2
    n0 --> n3
    n3 --> n2
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c5
    class n3 c2
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Nmap Live Host Discovery))
    Introduction
      Why discovery first
    Subnetworks
      ARP boundaries
    TCP/IP layers
      Probes by layer
    Enumerating Targets
      Target syntax
    ARP discovery
      Local subnet
    ICMP discovery
      Echo, timestamp, mask
    TCP and UDP discovery
      SYN, ACK, UDP
    Reverse DNS
      Names
    Summary
      Reference
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Key Learning

Nmap (by Gordon Lyon, GPL) answers which systems are up and what they run. Scanning dead addresses wastes time and creates noise.

---

### Where Discovery Sits

Nmap work normally runs in stages: enumerate targets, find which are alive, then scan ports and identify services. Later stages are optional and depend on the options given. This room covers only the first question, which systems are up; the following rooms in the series cover services.

---

### Q1: Static site and AttackBox

No answer needed.

---

## Task 2: Subnetworks

### Key Learning

A segment is physical shared medium; a subnet is a logical range behind a router. A /16 holds about 65,000 hosts and a /24 about 250. ARP asks "who has this IP" by broadcast, so it only works inside your own subnet; other traffic is routed through the gateway.

---

### Why the Router Matters

An ARP query is a link-layer broadcast. A router does not forward it, so ARP can only reveal hosts in your own subnet. Traffic for other subnets goes through the default gateway. A firewall between segments may further limit what crosses.

---

### Simulator questions (ARP request visibility and replies)

See Additional Room Questions further down.

---

## Task 3: Discovery through TCP/IP Layers

### Key Learning

ARP (link), ICMP types 8 and 0 (network), TCP and UDP probes (transport). A ping on the same subnet is preceded by ARP.

---

### Layered Probing

A same-subnet ping first needs the target's hardware address, so ARP traffic precedes the echo request, and once the address is cached later pings may not repeat it. Transport probes are useful when echo is filtered, because services have to accept some traffic to be useful.

---

### Simulator questions

See Additional Room Questions further down.

---

## Task 4: Enumerating Targets

### Key Learning

| Form | Example |
|------|---------|
| List | several addresses or names |
| Range | `10.11.12.15-20` (ranges allowed in any octet) |
| CIDR | `10.0.0.0/30` |
| File | `-iL hosts.txt` |

`-sL` lists targets without scanning them (still doing reverse DNS unless `-n`).

---

### Checking the List Before Scanning

Listing targets first catches a wrong mask or range before packets are sent, which matters for staying inside scope. Reverse lookups during listing can already reveal names that suggest a host's purpose.

---

### Q1-Q2: First address of a /29 target, and size of a range

See Additional Room Questions further down.

---

## Task 5: ARP Discovery

### Key Learning

With no discovery options: a privileged user on the local network uses ARP; a privileged user off-net uses ICMP echo, TCP SYN to 443, ACK to 80 and ICMP timestamp; an unprivileged user off-net connects to ports 80 and 443. Defaults can miss hosts, which are then never port scanned.

```bash
sudo nmap -PR -sn <subnet>
```

ARP is rarely filtered, which is why it is used after an attacker gains a foothold.

---

### Why Not Trust the Defaults

A host firewall may drop echo and a perimeter firewall may pass only certain ports. If Nmap judges a host down, it skips its port scan and the host never appears. Choosing probes to suit what the network allows avoids that blind spot. In captures, a local ARP sweep shows one source asking for each address in turn with a broadcast destination.

---

### Q1: Hosts alive on the connection subnet

See Additional Room Questions further down.

---

## Task 6: ICMP Discovery

### Key Learning

| Option | Request / reply type | Note |
|--------|----------------------|------|
| `-PE` | 8 / 0 | Often blocked, Windows by default |
| `-PP` | 13 / 14 | Timestamp |
| `-PM` | 17 / 18 | Address mask, deprecated; returned nothing in the lab |

Administrators who block echo sometimes forget the other ICMP types.

---

### Why the Less Common ICMP Types

Administrators who block echo sometimes forget timestamp or address mask requests. The address mask request was defined to let a host learn its mask, was replaced in practice by DHCP and has been deprecated, so most systems ignore it. A scan that returns nothing with it therefore says little about whether hosts exist.

---

### Q1-Q3: Option names

See Additional Room Questions further down.

---

## Task 7: TCP and UDP Discovery

### Key Learning

| Probe | Option | Alive if |
|-------|--------|----------|
| TCP SYN | `-PS<ports>` (default 80) | SYN/ACK or RST |
| TCP ACK | `-PA<ports>` | RST; raw ACK needs privilege |
| UDP | `-PU<ports>` | ICMP port unreachable from a closed port |

A privileged SYN probe never completes the handshake; an unprivileged one uses `connect()` and does. Masscan is similar but much more aggressive.

---

### Reading the Replies

A SYN probe is answered by SYN/ACK from an open port or a reset from a closed one, and either proves presence. An unsolicited ACK should draw a reset because it belongs to no connection. A UDP probe to an open port often draws nothing, so the useful signal is the unreachable message from a closed one, which is why an uncommon port is chosen. Port lists can be given as one port, a range or a comma list.

---

### Q1-Q3

See Additional Room Questions further down.

---

## Task 8: Reverse-DNS Lookup

### Key Learning

`-R` resolves all targets, `-n` resolves none, `--dns-servers` picks the server. Names can reveal roles.

---

### Names as Clues

Names such as a mail server or domain controller identify roles quickly. Records can be missing or out of date, and the extra lookups slow the scan slightly.

---

### Q1

See Additional Room Questions further down.

---

## Task 9: Summary

---

### Choosing a Probe

| Situation | Reasonable first choice |
|-----------|------------------------|
| Same subnet | ARP |
| Routed, ICMP allowed | Echo |
| Echo blocked | TCP SYN or ACK to likely ports, timestamp |
| Mostly UDP services | UDP |

Comparing the host counts from several probes shows what a filter on the path drops.

---

### Q1: Note the options

No answer needed.

---

# Additional Room Questions

> [!NOTE]
> I completed the room a long time ago and no longer have access to it or to my answers for these questions, so these particular answers are taken from the walkthroughs referenced here, with credit to their authors. All other answers in this writeup are my own.

References: [George Nadejde](https://georgenadejde.github.io/tryhackme/NetworkSecurity/NmapLiveHostDiscovery/README.html)

## Task 2

### Q1: Devices that see the ARP request from computer1?

`4`

> [!NOTE]
> **Explanation:**  
> A broadcast stays inside its subnet.

### Q2: Did computer6 receive it? (yea/nay)

`nay`

> [!NOTE]
> **Explanation:**  
> computer6 is on another subnet.

### Q3: Devices that see the ARP request from computer4?

`4`

> [!NOTE]
> **Explanation:**  
> The broadcast reaches that subnet only.

### Q4: Did computer6 reply? (yea/nay)

`yea`

> [!NOTE]
> **Explanation:**  
> It shares a subnet with the sender.

## Task 3

### Q1: Packet computer1 sent before the ping?

`ARP Request`

> [!NOTE]
> **Explanation:**  
> It needs the target's hardware address.

### Q2: Packet computer1 received before it could ping?

`ARP Response`

> [!NOTE]
> **Explanation:**  
> The reply supplies that address.

### Q3: Computers that answered the ping?

`1`

> [!NOTE]
> **Explanation:**  
> Only the target replies to an echo request.

### Q4: First device to answer the first ARP request?

`Router`

> [!NOTE]
> **Explanation:**  
> Traffic to another subnet goes through the router.

### Q5: First device to answer the second ARP request?

`computer5`

> [!NOTE]
> **Explanation:**  
> The router then resolves the target.

### Q6: Did a second ping need new ARP requests? (yea/nay)

`nay`

> [!NOTE]
> **Explanation:**  
> Addresses stay in the ARP cache.

## Task 4

### Q1: First address scanned for `10.10.12.13/29`?

`10.10.12.8`

> [!NOTE]
> **Explanation:**  
> A /29 block holds eight addresses.

### Q2: Addresses scanned for `10.10.0-255.101-125`?

`6400`

> [!NOTE]
> **Explanation:**  
> 256 times 25.

## Task 5

### Q1: Hosts alive on the connection subnet?

`3`

> [!NOTE]
> **Explanation:**  
> Found with a ping scan of the /24.

## Task 6

### Q1: Option for ICMP timestamp discovery?

`-PP`

> [!NOTE]
> **Explanation:**  
> Timestamp request.

### Q2: Option for ICMP address mask discovery?

`-PM`

> [!NOTE]
> **Explanation:**  
> Address mask request.

### Q3: Option for ICMP echo discovery?

`-PE`

> [!NOTE]
> **Explanation:**  
> Echo request.

## Task 7

### Q1: TCP ping that still sends its named packet without privileges?

`TCP SYN ping`

> [!NOTE]
> **Explanation:**  
> A normal connection attempt starts with a SYN.

### Q2: TCP ping that needs privileges to send its named packet?

`TCP ACK Ping`

> [!NOTE]
> **Explanation:**  
> A bare ACK needs raw sockets.

### Q3: Option for a SYN ping on the telnet port?

`-PS23`

> [!NOTE]
> **Explanation:**  
> Telnet uses port 23.

## Task 8

### Q1: Option for reverse DNS on every address?

`-R`

> [!NOTE]
> **Explanation:**  
> It includes hosts that do not respond.

---

# Tools / Technologies Introduced

- Nmap, Masscan, Wireshark

---

# Cheat Sheet

```bash
sudo nmap -sn -PR <subnet>
sudo nmap -sn -PE <subnet>
sudo nmap -sn -PS22,80,443 <subnet>
sudo nmap -sn -PA80 <subnet>
sudo nmap -sn -PU53,161 <subnet>
nmap -sL -n <targets>
```

---

# Reflection

Comparing probe results shows what a filter allows, which is useful information in itself.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - A burst of sequential ARP requests from one host suggests internal scanning
> - ACK or timestamp probes with no related connections are unusual
