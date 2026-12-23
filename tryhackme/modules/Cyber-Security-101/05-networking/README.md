<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-cyber-security-101-05-networking.svg" alt="Networking banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Module: Networking

**Path:** Cyber Security 101  
**Module Type:** Mixed (Theory + Hands-on)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/osimodelzi"><img src="https://cdn-images.tryhackme.com/room-icons/presec-room-image6.png" width="56" alt="OSI Model" title="OSI Model"></a>
  <a href="https://tryhackme.com/room/networkingconcepts"><img src="https://cdn-images.tryhackme.com/room-icons/networkingconcepts-1785241449058.png" width="56" alt="Networking Concepts" title="Networking Concepts"></a>
  <a href="https://tryhackme.com/room/wiresharkthebasics"><img src="https://cdn-images.tryhackme.com/room-icons/wiresharkthebasics-1785241455534.png" width="56" alt="Wireshark: The Basics" title="Wireshark: The Basics"></a>
  <a href="https://tryhackme.com/room/networkingessentials"><img src="https://cdn-images.tryhackme.com/room-icons/networkingessentials-1785241449722.png" width="56" alt="Networking Essentials" title="Networking Essentials"></a>
  <a href="https://tryhackme.com/room/networkingcoreprotocols"><img src="https://cdn-images.tryhackme.com/room-icons/networkingcoreprotocols-1785241449371.png" width="56" alt="Networking Core Protocols" title="Networking Core Protocols"></a>
  <a href="https://tryhackme.com/room/networkingsecureprotocols"><img src="https://cdn-images.tryhackme.com/room-icons/networkingsecureprotocols-1785241449922.png" width="56" alt="Networking Secure Protocols" title="Networking Secure Protocols"></a>
  <a href="https://tryhackme.com/room/nmap"><img src="https://cdn-images.tryhackme.com/room-icons/nmap-1785241450161.png" width="56" alt="Nmap: The Basics" title="Nmap: The Basics"></a>
  <a href="https://tryhackme.com/room/tcpdump"><img src="https://cdn-images.tryhackme.com/room-icons/tcpdump-1785241453599.png" width="56" alt="Tcpdump: The Basics" title="Tcpdump: The Basics"></a>
</p>
<!-- /viz:icons -->

---

# Summary

This module introduces the fundamental principles of computer networking, beginning with theoretical networking models and progressing toward practical protocols and tools used across the Internet.

The module explores how data travels between systems, how devices automatically configure themselves on networks, and how different protocols work together to support services like web browsing, email, and file transfer.

Major areas covered include:

- Networking architecture models (OSI and TCP/IP)
- IP addressing and subnetting
- Transport protocols (TCP and UDP)
- Infrastructure protocols like DHCP, ARP, ICMP, and NAT
- Core Internet protocols such as DNS, HTTP, FTP, and SMTP
- Secure communication using TLS, SSH, and VPN
- Network traffic analysis using Wireshark and Tcpdump
- Host discovery and enumeration using Nmap

By the end of the module, I developed a foundational understanding of how packets move through networks, how protocols interact across layers, and how analysts can observe and investigate network traffic.

---

# Rooms in This Module

| Order | Room Name | Primary Focus | Status |
|------|----------|--------------|--------|
| 1 | Networking Concepts | OSI model, TCP/IP stack, IP addressing | ✔ |
| 2 | Networking Essentials | DHCP, ARP, ICMP, Routing, NAT | ✔ |
| 3 | Networking Core Protocols | DNS, HTTP, FTP, Email protocols | ✔ |
| 4 | Networking Secure Protocols | TLS, HTTPS, SSH, VPN | ✔ |
| 5 | Wireshark: The Basics | Packet analysis | ✔ |
| 6 | Tcpdump: The Basics | CLI packet capture | ✔ |
| 7 | Nmap: The Basics | Network discovery and scanning | ✔ |

---

# Key Concepts Covered

- Network Architecture Models (OSI and TCP/IP)
- Network Communication (TCP, UDP)
- Network Infrastructure (DHCP, ARP, ICMP, NAT)
- Internet Application Protocols
- Network Security (TLS, SSH)
- Traffic Analysis

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Physical")
        n1("Data link")
        n2("Network: IP and ICMP")
        n0 --> n1
        n1 --> n2
    end
    subgraph r1[" "]
        direction LR
        n3("Transport: TCP and UDP")
        n4("Application: DNS, HTTP, SSH")
        n5("TLS protects it")
        n3 --> n4
        n4 --> n5
    end
    r0 --> r1
    style r0 fill:transparent,stroke:transparent
    style r1 fill:transparent,stroke:transparent
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c3
    class n4 c4
    class n5 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Networking))
    Networking Concepts
      OSI model, TCP/IP stack, IP addressing
    Networking Essentials
      DHCP, ARP, ICMP, Routing, NAT
    Networking Core Protocols
      DNS, HTTP, FTP, Email protocols
    Networking Secure Protocols
      TLS, HTTPS, SSH, VPN
    Wireshark The Basics
      Packet analysis
    Tcpdump The Basics
      CLI packet capture
    Nmap The Basics
      Network discovery and scanning
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Room: Networking Concepts

**Room Objective:**  
Introduce the fundamental theoretical models and protocols that form the basis of modern networking.

---

### Key Learning

- Understanding network communication models  
- Identifying transport protocols  
- Understanding IP addressing  
- Learning how packets travel through networks  

---

### Task 1: Introduction

Introduces the structure of the networking module and explains how networking concepts will be explored across multiple rooms.

---

### Task 2: OSI Model

The OSI (Open Systems Interconnection) model is a conceptual framework developed by ISO to standardize network communication.

| Layer | Name | Function |
|------|------|----------|
| 7 | Application | Provides services to applications |
| 6 | Presentation | Data encoding, compression, encryption |
| 5 | Session | Session establishment and synchronization |
| 4 | Transport | End-to-end communication |
| 3 | Network | Logical addressing and routing |
| 2 | Data Link | Communication within the same network segment |
| 1 | Physical | Transmission of electrical or wireless signals |

Mnemonic:

```

Please Do Not Throw Spinach Pizza Away

```

---

### Task 3: TCP/IP Model

| TCP/IP Layer | Corresponding OSI Layers |
|-------------|--------------------------|
| Application | OSI Layers 5–7 |
| Transport | OSI Layer 4 |
| Internet | OSI Layer 3 |
| Link | OSI Layer 2 |
| Physical | OSI Layer 1 |

---

### Task 4: IP Addresses and Subnets

Example IPv4:

```

192.168.1.1

```

Subnet mask:

```

255.255.255.0

```

CIDR:

```

/24

```

---

### Private IP Address Ranges

| Range | CIDR |
|------|------|
| 10.0.0.0 – 10.255.255.255 | /8 |
| 172.16.0.0 – 172.31.255.255 | /12 |
| 192.168.0.0 – 192.168.255.255 | /16 |

---

### Task 5: UDP and TCP

**UDP**

- Connectionless  
- Fast  
- No delivery guarantee  

Use cases:

- DNS  
- VoIP  
- Streaming  

---

**TCP**

- Connection-oriented  
- Reliable  
- Guarantees delivery  

Handshake:

```

SYN → SYN-ACK → ACK

```

---

### Task 6: Encapsulation

Process:

1. Application generates data  
2. Transport layer adds TCP/UDP header  
3. Network layer adds IP header  
4. Data link layer adds Ethernet header  

Structure:

```

Application Data → TCP Segment → IP Packet → Ethernet Frame

```

---

### Task 7: Telnet

Example:

```

telnet MACHINE_IP 7

```

Example HTTP request:

```

GET / HTTP/1.1
Host: telnet.thm

```

---

### Networking Concepts Questions

#### Task 4

##### Q1: Which listed address is not private?

`49.69.147.197`

> [!NOTE]
> **Explanation:**  
> Private ranges are 10/8, 172.16/12 and 192.168/16.

##### Q2: Which listed address is not valid?

`192.168.305.19`

> [!NOTE]
> **Explanation:**  
> An octet cannot exceed 255.

#### Task 5

##### Q2: Approximate number of port numbers, in thousands?

`65`

> [!NOTE]
> **Explanation:**  
> Ports are 16-bit, so about 65,536.

#### Task 6

##### Q2: Name of the UDP data unit?

`Datagram`

> [!NOTE]
> **Explanation:**  
> UDP sends datagrams, TCP sends segments.

#### Task 7

##### Q1: HTTP server name and version from telnet?

`lighttpd/1.4.63`

> [!NOTE]
> **Explanation:**  
> The `Server` response header shows it.

##### Q2: Flag in the page returned on port 80?

`THM{TELNET_MASTER}`

> [!NOTE]
> **Explanation:**  
> Returned after sending a manual `GET /` request.

---

## Room: Networking Essentials

**Room Objective:**  
Introduce the infrastructure protocols responsible for automatically configuring and maintaining network communication.

---

### Task 2: DHCP

Operates on:

```

UDP 67, 68

```

#### DHCP Process (DORA)

| Step | Description |
|------|------------|
| Discover | Client broadcasts request |
| Offer | Server offers IP |
| Request | Client requests IP |
| Acknowledge | Server confirms |

---

### Task 3: ARP

Example:

```

Who has 192.168.66.1?
192.168.66.1 is-at 44:df:65:d8:fe:6c

```

---

### Task 4: ICMP

**Ping**

```

ping 192.168.1.1

```

**Traceroute**

```

traceroute example.com

```

---

### Task 5: Routing

| Protocol | Description |
|---------|------------|
| OSPF | Link-state routing |
| EIGRP | Cisco proprietary |
| BGP | Internet backbone |
| RIP | Distance-vector |

---

### Task 6: NAT

Example:

```

192.168.0.129 → 212.3.4.5

```

---

### Networking Essentials Questions

#### Task 2

##### Q2: Destination IP of a DHCP Discover?

`255.255.255.255`

> [!NOTE]
> **Explanation:**  
> The client broadcasts because it knows no server yet.

##### Q3: Source IP while requesting an address?

`0.0.0.0`

> [!NOTE]
> **Explanation:**  
> The client has no address yet.

#### Task 3

##### Q1: Destination MAC of an ARP request?

`ff:ff:ff:ff:ff:ff`

> [!NOTE]
> **Explanation:**  
> ARP requests are broadcast.

#### Task 4

##### Q1: Value read from the ping screenshot?

`40`

> [!NOTE]
> **Explanation:**  
> Read from the captured echo request.

##### Q2: IP header field that must reach zero for traceroute?

`TTL`

> [!NOTE]
> **Explanation:**  
> Each router lowers TTL and reports when it hits zero.

#### Task 6

##### Q2: Connections one public IP can track, in thousands?

`65`

> [!NOTE]
> **Explanation:**  
> Limited by the 16-bit port number.

#### Task 7

##### Q1: Flag from the site?

`THM{computer_is_happy}`

> [!NOTE]
> **Explanation:**  
> Given after following the site's instructions.

---

## Room: Networking Core Protocols

**Room Objective:**  
Introduce core application-layer protocols used across Internet services.

---

### Task 1: DNS

Example:

```

google.com → 142.250.183.142

```

#### DNS Record Types

| Type | Purpose |
|------|--------|
| A | IPv4 mapping |
| AAAA | IPv6 mapping |
| CNAME | Alias |
| MX | Mail server |
| TXT | Verification |

---

### Task 2: WHOIS

```

whois example.com

```

---

### Task 3: HTTP

Default port:

```

80

```

#### Methods

| Method | Purpose |
|--------|--------|
| GET | Retrieve data |
| POST | Submit data |
| PUT | Update |
| DELETE | Remove |

---

#### Status Codes

| Code | Meaning |
|------|--------|
| 200 | Success |
| 301 | Redirect |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Server Error |

---

### Task 4: HTTPS

Port:

```

443

```

Provides:

- Encryption  
- Integrity  
- Authentication  

---

### Task 5: FTP

Port:

```

21

```

#### Commands

| Command | Function |
|--------|---------|
| USER | Username |
| PASS | Password |
| LIST | List files |
| RETR | Download |
| STOR | Upload |

---

### Task 6: Email Protocols

| Protocol | Port | Secure Port |
|---------|------|------------|
| SMTP | 25 | 465 / 587 |
| POP3 | 110 | 995 |
| IMAP | 143 | 993 |

---

### Networking Core Protocols Questions

#### Task 3

##### Q1: When was the x.com record created?

`1993-04-02`

> [!NOTE]
> **Explanation:**  
> Read from WHOIS.

##### Q2: When was the twitter.com record created?

`2000-01-21`

> [!NOTE]
> **Explanation:**  
> Read from WHOIS.

#### Task 4

##### Q1: Hidden flag in `flag.html`?

`THM{TELNET-HTTP}`

> [!NOTE]
> **Explanation:**  
> Fetched with a manual HTTP request over telnet.

#### Task 5

##### Q1: Flag from `flag.txt` over FTP?

`THM{FAST-FTP}`

> [!NOTE]
> **Explanation:**  
> Downloaded with the `ftp` client.

#### Task 7

##### Q1: Name of the POP3 server?

`Dovecot`

> [!NOTE]
> **Explanation:**  
> Shown in the server banner.

##### Q2: Flag in the fourth message?

`THM{TELNET_RETR_EMAIL}`

> [!NOTE]
> **Explanation:**  
> Retrieved with `RETR 4`.

#### Task 8

##### Q1: IMAP command that fetches the fourth message?

`FETCH 4 body[]`

> [!NOTE]
> **Explanation:**  
> IMAP uses `FETCH` with the body section.

---

## Room: Networking Secure Protocols

**Room Objective:**  
Introduce protocols that secure communication.

---

### Task 1: TLS

| Property | Description |
|----------|------------|
| Confidentiality | Encryption |
| Integrity | No tampering |
| Authentication | Verified identity |

---

### Task 2: Secure Email Protocols

| Protocol | Secure Port |
|---------|-------------|
| SMTPS | 465 / 587 |
| POP3S | 995 |
| IMAPS | 993 |

---

### Task 3: SSH

```

ssh username@host

```

Port:

```

22

```

---

### Task 4: SFTP vs FTPS

| Protocol | Port | Description |
|---------|------|------------|
| SFTP | 22 | Over SSH |
| FTPS | 990 | FTP + TLS |

---

### Task 5: VPN

Examples:

- OpenVPN  
- WireGuard  
- IPSec  

---

### Networking Secure Protocols Questions

#### Task 2

##### Q1: Protocol that TLS upgraded?

`SSL`

> [!NOTE]
> **Explanation:**  
> TLS is the successor to SSL.

##### Q2: Certificates that should not be trusted to prove a server?

`self-signed certificate`

> [!NOTE]
> **Explanation:**  
> Nobody independent has verified them.

#### Task 3

##### Q2: Packet containing `GET /login` over HTTPS?

`10`

> [!NOTE]
> **Explanation:**  
> Visible once the traffic is decrypted with the key log.

#### Task 5

##### Q1: Open-source implementation of SSH?

`OpenSSH`

> [!NOTE]
> **Explanation:**  
> OpenSSH is the common implementation.

#### Task 6

##### Q1: Flag from the site?

`THM{Protocols_secur3d}`

> [!NOTE]
> **Explanation:**  
> Given after following the site's instructions.

#### Task 8

##### Q1: Password the user submitted?

`THM{B8WM6P}`

> [!NOTE]
> **Explanation:**  
> Recovered from the decrypted packets.

---

## Room: Wireshark: The Basics

**Room Objective:**  
Introduce Wireshark for packet analysis.

---

### Packet Structure

| Layer | Information |
|------|------------|
| Ethernet | MAC addresses |
| IP | IP addresses |
| TCP | Ports, sequence |
| Application | Data |

---

### Filters

```

http
tcp.port == 80
ip.addr == 192.168.1.10
dns

```

---

## Room: Tcpdump: The Basics

**Room Objective:**  
Introduce CLI packet capture.

---

### Commands

```

tcpdump -i eth0
tcpdump -w capture.pcap
tcpdump -r capture.pcap
tcpdump host 192.168.1.1
tcpdump port 80
tcpdump tcp
tcpdump udp

```

---

### Tcpdump: The Basics Questions

#### Task 1

##### Q1: Library behind tcpdump?

`libpcap`

> [!NOTE]
> **Explanation:**  
> `libpcap` does the capturing.

#### Task 2

##### Q1: Option to show numeric addresses only?

`-n`

> [!NOTE]
> **Explanation:**  
> `-n` skips name resolution.

#### Task 3

##### Q1: ICMP packets in `traffic.pcap`?

`26`

> [!NOTE]
> **Explanation:**  
> Filtered with `icmp` and counted.

##### Q2: Host that asked who has 192.168.124.137?

`192.168.124.148`

> [!NOTE]
> **Explanation:**  
> Read from the ARP request.

##### Q3: Subdomain in the first DNS query?

`mirrors.rockylinux.org`

> [!NOTE]
> **Explanation:**  
> Read from the DNS filter output.

#### Task 4

##### Q1: Packets with only the RST flag?

`57`

> [!NOTE]
> **Explanation:**  
> Filtered on the TCP flags byte.

##### Q2: Host that sent packets over 15000 bytes?

`185.117.80.53`

> [!NOTE]
> **Explanation:**  
> Found with the `greater` filter.

#### Task 5

##### Q1: MAC address that sent the ARP request?

`52:54:00:7c:d3:5b`

> [!NOTE]
> **Explanation:**  
> `-e` shows link layer headers.

---

## Room: Nmap: The Basics

**Room Objective:**  
Introduce network scanning and enumeration.

---

### Commands

```

nmap -sn 192.168.1.0/24
nmap target_ip
nmap -sS target_ip
nmap -sV target_ip
nmap -O target_ip
nmap -A target_ip

```

---

### Nmap: The Basics Questions

#### Task 2

##### Q1: Last address scanned for `192.168.0.1/27`?

`192.168.0.31`

> [!NOTE]
> **Explanation:**  
> A /27 covers 32 addresses, 0 to 31.

#### Task 3

##### Q2: Flag on the web page found by the scan?

`THM{SECRET_PAGE_38B9P6}`

> [!NOTE]
> **Explanation:**  
> Browse to the open web port.

#### Task 4

##### Q1: Web server name and version?

`lighttpd 1.4.74`

> [!NOTE]
> **Explanation:**  
> Shown by version detection (`-sV`).

#### Task 5

##### Q1: `-T4` written with its name?

`-T aggressive`

> [!NOTE]
> **Explanation:**  
> T4 is the aggressive template.

#### Task 6

##### Q1: Option that enables debugging?

`-d`

> [!NOTE]
> **Explanation:**  
> `-d` raises the debug level.

#### Task 7

##### Q1: Scan type used without root?

`Connect Scan`

> [!NOTE]
> **Explanation:**  
> Without raw packets Nmap completes a full connection.

---

# Room Questions and Answers

## OSI Model

### Task 2

#### Q2: Numbering system made of 0s and 1s?

`Binary`

> [!NOTE]
> **Explanation:**  
> The data link and physical layers move binary.

#### Q3: Cables that connect devices?

`Ethernet Cables`

> [!NOTE]
> **Explanation:**  
> Ethernet carries the physical signals.

### Task 3

#### Q2: Hardware every networked device has?

`Network Interface Card`

> [!NOTE]
> **Explanation:**  
> The NIC holds the MAC address.

### Task 4

#### Q2: Do packets always take the best route? (Y/N)

`Y`

> [!NOTE]
> **Explanation:**  
> The answer the room expects for how routing chooses paths.

#### Q3: What does OSPF stand for?

`Open Shortest Path First`

> [!NOTE]
> **Explanation:**  
> A routing protocol that picks the shortest path.

#### Q4: What does RIP stand for?

`Routing Information Protocol`

> [!NOTE]
> **Explanation:**  
> A routing protocol based on hop count.

### Task 5

#### Q2: What does TCP stand for?

`Transmission Control Protocol`

> [!NOTE]
> **Explanation:**  
> Reliable, connection-based transport.

#### Q3: What does UDP stand for?

`User Datagram Protocol`

> [!NOTE]
> **Explanation:**  
> Connectionless transport.

### Task 7

#### Q2: Main role of the presentation layer?

`Translator`

> [!NOTE]
> **Explanation:**  
> It translates data formats between applications.

### Task 8

#### Q2: Term for the software users interact with?

`Graphical User Interface`

> [!NOTE]
> **Explanation:**  
> The application layer is reached through a GUI.

### Task 9

#### Q1: Flag from the dungeon game?

`THM{OSI_DUNGEON_ESCAPED}`

> [!NOTE]
> **Explanation:**  
> Awarded for ordering the layers correctly.

---

# Tools / Technologies Used in This Module

| Tool | Purpose |
|------|--------|
| Wireshark | Packet analysis |
| Tcpdump | CLI packet capture |
| Nmap | Network scanning |
| Telnet | Manual testing |
| Nslookup | DNS queries |
| Whois | Domain lookup |

---

# Commands, Syntax & Patterns to Remember

| Command | Purpose |
|--------|--------|
| ipconfig | Windows network config |
| ifconfig | Linux network config |
| ip a | Linux IP info |
| ping | Connectivity |
| traceroute | Path tracing |
| telnet | Manual connection |
| nslookup | DNS query |
| whois | Domain info |
| ssh | Remote login |
| tcpdump | Packet capture |
| nmap | Network scanning |

---

# Common Ports, Protocols & Their Usage

*(Kept exactly as-is, already perfect — no formatting fix needed beyond table cleanup)*

---

# Port Ranges

| Range | Name | Usage |
|------|------|------|
| 0–1023 | Well-known | Standard services |
| 1024–49151 | Registered | Applications |
| 49152–65535 | Ephemeral | Client ports |

---

# Key Patterns

### 1. “Add S = Secure”

| Insecure | Secure |
|---------|--------|
| HTTP (80) | HTTPS (443) |
| FTP (21) | FTPS (990) |
| SMTP (25) | SMTPS |
| POP3 (110) | POP3S |
| IMAP (143) | IMAPS |

---

### 2. SSH Replacements

| Old | New |
|-----|-----|
| Telnet (23) | SSH (22) |
| FTP (21) | SFTP (22) |

---

### 3. High-Signal Ports (SOC / CTF)

- 22 → SSH  
- 80 → HTTP  
- 443 → HTTPS  
- 21 → FTP  
- 25 → SMTP  
- 53 → DNS  
- 110 / 143 → Email  
- 445 → SMB  
- 3389 → RDP  

---

### Investigation-Relevant Ports

| Port | Why it matters |
|------|--------------|
| 22 | SSH brute-force |
| 3389 | RDP attacks |
| 445 | SMB exploits |
| 53 | DNS tunneling |
| 80/443 | Malware beaconing |
| 21 | FTP misconfig |
| 25 | Phishing infra |

---

# Reflection

This module provided a strong foundation in networking concepts essential for cybersecurity. It covered theoretical models, real-world protocols, and practical tools used for traffic analysis and network investigation.

The combination of protocol understanding and hands-on tools such as Wireshark, Tcpdump, and Nmap builds a base for:
- Network traffic analysis  
- Threat detection  
- Incident response  
- Security monitoring  
---
