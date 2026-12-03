# TryHackMe Room: Nmap Live Host Discovery

**Path:** Stand-alone room (Network Security, first of the Nmap series)  
**Module Type:** Mixed (simulator and live network)  
**Difficulty:** Medium  
**Status:** Completed  

---

# Summary

Before scanning ports you need to know which hosts exist. This room explains host discovery with ARP, ICMP, TCP and UDP probes, how privilege changes what Nmap sends, and why one probe type is never enough.

> **Any response, even a refusal, proves the host is there.**

> Note: TryHackMe returned no saved answers for the graded questions in this room, so they are listed as not saved.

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

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Key Learning

Nmap (by Gordon Lyon, GPL) answers which systems are up and what they run. Scanning dead addresses wastes time and creates noise.

### Q1: Static site and AttackBox

No answer needed.

---

## Task 2: Subnetworks

### Key Learning

A segment is physical shared medium; a subnet is a logical range behind a router. A /16 holds about 65,000 hosts and a /24 about 250. ARP asks "who has this IP" by broadcast, so it only works inside your own subnet; other traffic is routed through the gateway.

### Simulator questions (ARP request visibility and replies)

Answers not saved.

---

## Task 3: Discovery through TCP/IP Layers

### Key Learning

ARP (link), ICMP types 8 and 0 (network), TCP and UDP probes (transport). A ping on the same subnet is preceded by ARP.

### Simulator questions

Answers not saved.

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

### Q1-Q2: First address of a /29 target, and size of a range

Answers not saved.

---

## Task 5: ARP Discovery

### Key Learning

With no discovery options: a privileged user on the local network uses ARP; a privileged user off-net uses ICMP echo, TCP SYN to 443, ACK to 80 and ICMP timestamp; an unprivileged user off-net connects to ports 80 and 443. Defaults can miss hosts, which are then never port scanned.

```bash
sudo nmap -PR -sn <subnet>
```

ARP is rarely filtered, which is why it is used after an attacker gains a foothold.

### Q1: Hosts alive on the connection subnet

Answer not saved.

---

## Task 6: ICMP Discovery

### Key Learning

| Option | Request / reply type | Note |
|--------|----------------------|------|
| `-PE` | 8 / 0 | Often blocked, Windows by default |
| `-PP` | 13 / 14 | Timestamp |
| `-PM` | 17 / 18 | Address mask, deprecated; returned nothing in the lab |

Administrators who block echo sometimes forget the other ICMP types.

### Q1-Q3: Option names

Answers not saved (the table above is from the task text).

---

## Task 7: TCP and UDP Discovery

### Key Learning

| Probe | Option | Alive if |
|-------|--------|----------|
| TCP SYN | `-PS<ports>` (default 80) | SYN/ACK or RST |
| TCP ACK | `-PA<ports>` | RST; raw ACK needs privilege |
| UDP | `-PU<ports>` | ICMP port unreachable from a closed port |

A privileged SYN probe never completes the handshake; an unprivileged one uses `connect()` and does. Masscan is similar but much more aggressive.

### Q1-Q3

Answers not saved.

---

## Task 8: Reverse-DNS Lookup

### Key Learning

`-R` resolves all targets, `-n` resolves none, `--dns-servers` picks the server. Names can reveal roles.

### Q1

Answer not saved.

---

## Task 9: Summary

### Q1: Note the options

No answer needed.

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

- A burst of sequential ARP requests from one host suggests internal scanning
- ACK or timestamp probes with no related connections are unusual
