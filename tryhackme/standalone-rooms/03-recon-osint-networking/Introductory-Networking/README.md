# TryHackMe Room: Introductory Networking

**Path:** Stand-alone room (Networking)  
**Module Type:** Theory and command line practice  
**Difficulty:** Easy  
**Status:** Completed  

---

# Summary

The OSI and TCP/IP models, encapsulation, and the basic investigation tools ping, traceroute, whois and dig, including how a DNS lookup is resolved.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Scope | ✔ |
| 2 | OSI Model | Seven layers | ✔ |
| 3 | Encapsulation | Headers and names | ✔ |
| 4 | TCP/IP Model | Four layers, handshake | ✔ |
| 5-6 | Ping, Traceroute | Reachability and path | ✔ |
| 7-8 | Whois, Dig | Registration and DNS | ✔ |
| 9 | Further Reading | Close | ✔ |

---

# Key Concepts Covered (Module-Level)

- Layered models
- Encapsulation and de-encapsulation
- TCP versus UDP
- Three-way handshake
- DNS resolution chain and TTL

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Q1: Let's get started

No answer needed.

---

## Task 2: The OSI Model

**Room Objective:**  
Know what each layer does.

### Key Learning

| # | Layer | Role |
|---|-------|------|
| 7 | Application | Interface for programs |
| 6 | Presentation | Standard format, encryption, compression |
| 5 | Session | Sets up and keeps separate conversations |
| 4 | Transport | TCP or UDP; segments or datagrams |
| 3 | Network | Logical (IP) addressing and routing |
| 2 | Data Link | MAC addressing, error check, prepares for transmission |
| 1 | Physical | Signals |

TCP is connection-based and resends lost data; UDP favours speed.

---

### Following Data Down the Stack

A program hands data to the application layer; presentation standardises it; session keeps this conversation separate from others (such as two browser tabs); transport splits it and chooses TCP or UDP; network adds IP addresses and routes; data link adds MAC addresses and an error check; physical sends signals. MAC addresses are set by the manufacturer but can be spoofed.

---

### Questions

| # | Question | Answer |
|---|----------|--------|
| 1 | Layer choosing TCP or UDP | 4 |
| 2 | Layer checking for corruption | 2 |
| 3 | Layer formatting data for transmission | 2 |
| 4 | Layer that transmits and receives | 1 |
| 5 | Layer that encrypts or transforms | 6 |
| 6 | Layer tracking communications | 5 |
| 7 | Layer accepting application requests | 7 |
| 8 | Layer handling logical addressing | 3 |
| 9 | Name of TCP pieces | Segments |
| 10 | Layer FTP talks to | 7 |
| 11 | Protocol for live video | UDP |

### Insight

Layers give a troubleshooting order: cable, address, port, application.

---

## Task 3: Encapsulation

### Key Learning

Each layer adds a header; the data link layer also adds a trailer for integrity. Names: data (7-5), segment or datagram (4), packet (3), frame (2), bits (1). The receiver strips them in reverse.

| Question | Answer |
|----------|--------|
| Data at layer 2 | Frames |
| Data at layer 4 with UDP | Datagrams |
| Process on received message | De-encapsulation |
| Only layer adding a trailer | Data Link |
| Extra security from encapsulation? | Aye |

**Study note:** The trailer is an error check. It is not protection against a deliberate attacker, who can recompute it.

---

### Names Along the Way

The same payload is called data, then segment or datagram, packet, frame and bits. Using the right word locates a problem: a frame issue is on the local link, a packet issue is in routing, a segment issue is between the endpoints' transport layers.

---


---

## Task 4: The TCP/IP Model

### Key Learning

Four layers (RFC 1122): Application (OSI 5-7), Transport, Internet (OSI 3), Network Interface (OSI 1-2). Introduced by the US DoD in 1982 for interoperability; OSI mainly remains a teaching model. TCP connects with SYN, SYN/ACK, ACK.

| Question | Answer |
|----------|--------|
| Introduced first | TCP/IP |
| TCP/IP layer for OSI Transport | Transport |
| For OSI Session | Application |
| Network Interface covers Data Link and | Physical |
| For OSI Network | Internet |
| Kind of protocol TCP is | Connection-based |
| SYN is short for | Synchronise |
| Second handshake step | SYN/ACK |
| Short name for Acknowledgement | ACK |

---

### Why Standards Were Needed

Early vendors used incompatible methods. A shared model let equipment from different makers interoperate. TCP/IP is also a suite of protocols, named after its two central ones, and TCP's handshake plus retransmission is what makes delivery appear lossless.

---


---

## Task 5: Ping

### Key Learning

Uses ICMP (network layer) to test reachability and shows the resolved address.

| Question | Answer |
|----------|--------|
| Ping bbc.co.uk | `ping bbc.co.uk` |
| IPv4 of muirlandoracle.co.uk | 217.160.0.152 |
| Change interval | `-i` |
| IPv4 only | `-4` |
| Verbose | `-v` |

---

### Two Uses of One Command

Besides testing reachability, ping resolves a name and shows the address in use. It is available on almost every networked device, including many embedded ones.

---


---

## Task 6: Traceroute

### Key Learning

Shows each hop. Linux uses UDP by default, Windows `tracert` uses ICMP.

| Question | Answer |
|----------|--------|
| Trace tryhackme.com | No answer needed |
| Specify interface | `-i` |
| Use TCP SYN | `-T` |
| TCP/IP layer for Windows default | Internet |

---

## Task 7: Whois

### Key Learning

Shows registrar, dates, name servers and, where not redacted, registrant details.

| Question | Answer |
|----------|--------|
| Registrant postcode for facebook.com | 94025 |
| First registered | 29/03/1997 |
| Registrant city for microsoft.com | Redmond |
| Golf course near that address | Bellevue Golf Course |
| Registered tech email | msnhst@microsoft.com |

The two lookup prompts needed no answer.

---

### What Registrars Do

Domains are leased through registrars for a period. A lookup shows the registrar, renewal dates and name servers; European personal details are redacted, while some other records remain detailed, as the exercise's large companies show.

---


---

## Task 8: Dig

**Room Objective:**  
Follow a DNS resolution.

### Key Learning

Order: hosts file, local cache, recursive server, root server, TLD server, authoritative server. TTL is in seconds. `dig <domain> @<server>`.

| Question | Answer |
|----------|--------|
| DNS stands for | Domain Name System |
| First server type queried | Recursive |
| Server holding extension records | Top-Level Domain |
| Very first place looked | Hosts file |
| Google's other public resolver | 8.8.4.4 |
| TTL of 24 hours as shown | 86400 |

---

### Reading dig Output

The status line says whether the query succeeded, the answer section holds the records, and the number in its second column is the remaining TTL. A recursive server does the walking for you: root servers point to the TLD servers, which point to the authoritative servers that hold the real records.

---

### Insight

Because the hosts file wins, malware edits it to redirect or block domains.

---

## Task 9: Further Reading

### Q1: Read the final thoughts

No answer needed.

---

# Tools / Technologies Introduced

- ping, traceroute, tracert, whois, dig

---

# Cheat Sheet

```bash
ping -4 -v <host>
traceroute -T <host>
whois <domain>
dig <domain> @8.8.8.8
```

---

# Reflection

The layer vocabulary (packet, frame, segment) matters when reading captures and alerts.

### From a SOC / DFIR POV

- Check the hosts file on a suspect machine
- Note very low TTLs, which can indicate fast-changing infrastructure
