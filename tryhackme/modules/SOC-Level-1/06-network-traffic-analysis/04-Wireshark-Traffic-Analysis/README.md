<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-06-network-traffic-analysis-04-wireshark-traffic-analysis.svg" alt="Wireshark: Traffic Analysis banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Wireshark: Traffic Analysis

**Path:** SOC Level 1  
**Module Type:** Practical (Threat Detection in Packets)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/wiresharktrafficanalysis"><img src="https://cdn-images.tryhackme.com/room-icons/ec22eb00622388bc863f9c19e8606f0e.png" width="110" alt="Wireshark: Traffic Analysis room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/wiresharktrafficanalysis"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room applies Wireshark to **detecting attacks**: scans, ARP spoofing, host identification, tunneling, cleartext abuse and encrypted traffic.

It covers:

- Nmap scan patterns
- ARP poisoning and MITM
- DHCP, NetBIOS, Kerberos
- ICMP and DNS tunneling
- FTP, HTTP, Log4j, HTTPS decryption
- Credentials and firewall rules

> Learn what **normal** looks like, then filter for what is not

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Setup | ✔ |
| 2 | Nmap Scans | Reconnaissance | ✔ |
| 3 | ARP Poisoning | MITM | ✔ |
| 4 | Identifying Hosts | DHCP, NBNS, Kerberos | ✔ |
| 5 | Tunneling | ICMP, DNS | ✔ |
| 6 | FTP | Cleartext | ✔ |
| 7 | HTTP | User-Agents, Log4j | ✔ |
| 8 | HTTPS | Decryption | ✔ |
| 9 | Bonus: Credentials | Hunting | ✔ |
| 10 | Bonus: Actionable Results | Firewall rules | ✔ |

---

# Key Concepts Covered

- TCP flags and window size
- Duplicate ARP claims
- Identifying users and hosts
- Cleartext protocol investigation
- TLS key log files

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Scans by TCP flags")
    n1("Spoofing by ARP")
    n2("Hosts and users")
    n3("Cleartext credentials")
    n4("Decrypt with TLS keys")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c4
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Wireshark Traffic Analysis))
    Introduction
      Setup
    Nmap Scans
      Reconnaissance
    ARP Poisoning
      MITM
    Identifying Hosts
      DHCP, NBNS, Kerberos
    Tunneling
      ICMP, DNS
    FTP
      Cleartext
    HTTP
      User-Agents, Log4j
    HTTPS
      Decryption
    Bonus Credentials
      Hunting
    Bonus Actionable Results
      Firewall rules
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Correlate packet details into a picture of malicious activity.

---

### Key Learning

- Applies filters to recognise **attack patterns**
- Correlate several details before concluding

---

### Insight

> [!TIP]
> One odd packet is a clue, a pattern is a finding

---

### Common Struggles

> [!WARNING]
> - Concluding from a single packet

---

## Task 2: Nmap Scans

**Room Objective:**  
Recognise TCP connect, SYN and UDP scans.

---

### Key Learning

- **Connect** scan completes the handshake, **SYN** scan does not
- A closed UDP port replies with ICMP unreachable

---

| Scan | Pattern | Filter |
|-----|--------|-------|
| TCP connect (`-sT`) | Full handshake, window > 1024 | `tcp.flags.syn==1 and tcp.flags.ack==0 and tcp.window_size > 1024` |
| SYN (`-sS`) | No full handshake, window <= 1024 | `tcp.flags.syn==1 and tcp.flags.ack==0 and tcp.window_size <= 1024` |
| UDP (`-sU`) | Closed ports return ICMP 3/3 | `icmp.type==3 and icmp.code==3` |

---

```text
tcp.flags.syn == 1 and tcp.flags.ack == 0 and tcp.window_size > 1024    # connect style
tcp.flags.syn == 1 and tcp.flags.ack == 0 and tcp.window_size <= 1024   # SYN style
icmp.type == 3 and icmp.code == 3                                       # closed UDP port
```

---

### Q1: How many TCP connect scans?

`1000`

> [!NOTE]
> **Explanation:**  
> Count with the connect scan filter.

---

### Q2: Which scan type hit TCP port 80?

`TCP Connect`

> [!NOTE]
> **Explanation:**  
> The full handshake is visible.

---

### Q3: How many UDP closed port messages?

`1083`

> [!NOTE]
> **Explanation:**  
> ICMP port unreachable count.

---

### Q4: Which UDP port between 55 and 70 is open?

`68`

> [!NOTE]
> **Explanation:**  
> No unreachable reply for it.

---

### Insight

> [!TIP]
> The handshake shows which kind of scan it was

---

### Common Struggles

> [!WARNING]
> - Mixing up connect and SYN scans

---

## Task 3: ARP Poisoning and MITM

**Room Objective:**  
Spot spoofing and what the attacker captured.

---

### Key Learning

- ARP has no authentication, so replies can be forged
- Two MACs claiming one IP is the key sign

---

```text
arp.opcode == 1
arp.opcode == 2
arp.duplicate-address-detected or arp.duplicate-address-frame
```

Signs: two MACs claiming one IP, ARP floods, and another host's HTTP traffic arriving at the attacker's MAC. ARP has no authentication and stays on the local network.

---

```text
arp.duplicate-address-detected
arp.opcode == 1
arp.opcode == 2
```

Once the attacker's MAC is known, filtering HTTP on it shows what passed through them, including form posts.

---

### Q1: How many ARP requests did the attacker craft?

`284`

> [!NOTE]
> **Explanation:**  
> ARP requests filtered by the attacker's MAC.

---

### Q2: How many HTTP packets did the attacker receive?

`90`

> [!NOTE]
> **Explanation:**  
> HTTP packets destined to that MAC.

---

### Q3: How many username and password entries were sniffed?

`6`

> [!NOTE]
> **Explanation:**  
> Counted in the submitted forms.

---

### Q4: What is the password of Client986?

`clientnothere!`

> [!NOTE]
> **Explanation:**  
> Visible in cleartext.

---

### Q5: What comment did Client354 leave?

`Nice work!`

> [!NOTE]
> **Explanation:**  
> Visible in cleartext.

---

### Insight

> [!TIP]
> The gateway's address answering from a new MAC is a serious sign

---

### Common Struggles

> [!WARNING]
> - Finding the spoofing and not checking what was captured

---

## Task 4: Identifying Hosts

**Room Objective:**  
Name the machines and users involved.

---

### Key Learning

- DHCP, NetBIOS (NBNS) and Kerberos reveal hostnames and users
- Kerberos computer accounts end in `$`
- DHCP requests can include the hostname

---

```text
dhcp.option.dhcp == 3          request (option 12 hostname, 50 requested IP)
dhcp.option.dhcp == 5          ACK
nbns.name contains "keyword"
kerberos.CNameString and !(kerberos.CNameString contains "$")
```

In Kerberos, names ending in `$` are hosts, others are users.

---

| Protocol | Reveals |
|---------|---------|
| DHCP | Hostname, requested IP, MAC |
| NBNS | Workstation names |
| Kerberos | Usernames, and computer accounts ending in `$` |

---

### Q1: MAC of host "Galaxy A30"?

`9a:81:41:cb:96:6c`

> [!NOTE]
> **Explanation:**  
> From its DHCP request.

---

### Q2: Registration requests by workstation LIVALJM?

`16`

> [!NOTE]
> **Explanation:**  
> Filtered NBNS.

---

### Q3: Which host requested 172.16.13.85?

`Galaxy-A12`

> [!NOTE]
> **Explanation:**  
> DHCP requested IP option.

---

### Q4: IP of user u5 (defanged)?

`10[.]1[.]12[.]2`

> [!NOTE]
> **Explanation:**  
> Kerberos CNameString.

---

### Q5: Hostname of the available host in Kerberos?

`xp1$`

> [!NOTE]
> **Explanation:**  
> The `$` marks a machine account.

---

### Insight

> [!TIP]
> An IP means little until it has a hostname and user

---

### Common Struggles

> [!WARNING]
> - Treating computer accounts as human users

---

## Task 5: Tunneling Traffic

**Room Objective:**  
Spot data hidden in ICMP and DNS.

---

### Key Learning

- Tunnelling hides one protocol inside another
- Look for large ICMP payloads and long DNS names

---

```text
data.len > 64 and icmp
dns.qry.name.len > 15 and !mdns
dns contains "dnscat"
```

Signs: unusual volume or size, long encoded subdomains. Attackers may keep ICMP at normal size to hide.

---

```text
data.len > 64 and icmp
dns.qry.name.len > 15 and !mdns
```

---

### Q1: Which protocol is tunnelled inside ICMP?

`SSH`

> [!NOTE]
> **Explanation:**  
> Visible in the ICMP payload.

---

### Q2: Which domain receives the anomalous DNS queries?

`dataexfil[.]com`

> [!NOTE]
> **Explanation:**  
> Long encoded subdomains point to it.

---

### Insight

> [!TIP]
> A ping carrying SSH is not a ping

---

### Common Struggles

> [!WARNING]
> - Allowing ICMP and never inspecting it

---

## Task 6: FTP

**Room Objective:**  
Investigate a cleartext file transfer.

---

### Key Learning

- FTP sends credentials and commands in **cleartext**
- Response codes show success and failure

---

| Filter | Meaning |
|-------|--------|
| `ftp.response.code == 530` | Failed login |
| `ftp.response.code == 230` | Successful login |
| `ftp.response.code == 213` | File status |
| `ftp.request.command == "PASS"` | Passwords sent |

---

```text
ftp.response.code == 530     # failed login
ftp.request.command == "STOR"
ftp.request.arg
```

---

### Q1: How many incorrect login attempts?

`737`

> [!NOTE]
> **Explanation:**  
> Code 530 count.

---

### Q2: Size of the file accessed by the ftp account?

`39424`

> [!NOTE]
> **Explanation:**  
> From the 213 response.

---

### Q3: What document was uploaded?

`resume.doc`

> [!NOTE]
> **Explanation:**  
> Seen in the transfer commands.

---

### Q4: What permission command was used?

`CHMOD 777`

> [!NOTE]
> **Explanation:**  
> Makes it readable, writable and executable by all.

---

### Insight

> [!TIP]
> Many failures followed by success deserves escalation

---

### Common Struggles

> [!WARNING]
> - Counting server prompts as failed logins

---

## Task 7: HTTP

**Room Objective:**  
Find odd User-Agents and a Log4j attempt.

---

### Key Learning

- User-Agents expose tools and sometimes injection
- Log4j attempts carry a `jndi` string

---

- Look for tool names, spelling errors (`Mozlila`), payloads in the field
- Never whitelist a User-Agent
- Log4j: starts with a POST, patterns `jndi:ldap`, `Exploit.class`

```text
http.user_agent contains "sqlmap"
http.request.method == "POST"
(frame contains "jndi") or (frame contains "Exploit")
```

---

```text
http.user_agent
http.request.method == "POST"
frame contains "jndi"
```

Look for tool names, tiny spelling changes in browser strings, and encoded content, then decode it to find where it points.

---

### Q1: How many anomalous User-Agent types?

`6`

> [!NOTE]
> **Explanation:**  
> Reviewed the User-Agent column.

---

### Q2: Which packet has the subtle spelling difference?

`52`

> [!NOTE]
> **Explanation:**  
> Found by comparing values.

---

### Q3: Which packet starts the Log4j attack?

`444`

> [!NOTE]
> **Explanation:**  
> The POST carrying the payload.

---

### Q4: Which IP does the decoded command contact? (defanged)

`62[.]210[.]130[.]250`

> [!NOTE]
> **Explanation:**  
> Decoded from base64.

---

### Insight

> [!TIP]
> `Mozlila` is easy to read straight past

---

### Common Struggles

> [!WARNING]
> - Skimming User-Agent strings

---

## Task 8: Decrypting HTTPS

**Room Objective:**  
Use a TLS key log file.

---

### Key Learning

- A **TLS key log file** lets Wireshark decrypt the session
- Client Hello shows the requested server before decryption

---

```text
tls.handshake.type == 1    Client Hello
tls.handshake.type == 2    Server Hello
```

Keys must be logged during capture (`SSLKEYLOGFILE`), then added under Preferences → Protocols → TLS.

---

Add the key file under Preferences → Protocols → TLS. Without keys I still see addresses, timing and the server name in the handshake.

```text
tls.handshake.type == 1
http2
```

---

### Q1: Frame of the Client Hello to accounts.google.com?

`16`

> [!NOTE]
> **Explanation:**  
> Handshake filter.

---

### Q2: After decrypting, how many HTTP2 packets?

`115`

> [!NOTE]
> **Explanation:**  
> Filter `http2`.

---

### Q3: Authority header in frame 322? (defanged)

`safebrowsing[.]googleapis[.]com`

> [!NOTE]
> **Explanation:**  
> In the decompressed headers.

---

### Q4: What is the flag?

`FLAG{THM-PACKETMASTER}`

> [!NOTE]
> **Explanation:**  
> Found in the decrypted data.

---

### Insight

> [!TIP]
> Encrypted does not mean invisible

---

### Common Struggles

> [!WARNING]
> - Expecting to decrypt without keys

---

## Task 9: Bonus: Cleartext Credentials

**Room Objective:**  
Use **Tools → Credentials** (Wireshark 3.1+), then verify manually.

---

### Key Learning

- The Credentials tool lists cleartext logins it recognises
- Verify results manually

---

It supports a limited set of protocols, so an empty list does not prove no credentials were sent.

---

### Q1: Packet with HTTP Basic Auth credentials?

`237`

> [!NOTE]
> **Explanation:**  
> Listed in the Credentials window.

---

### Q2: Packet where an empty password was submitted?

`170`

> [!NOTE]
> **Explanation:**  
> Found in the same list.

---

### Insight

> [!TIP]
> A tool's list is a starting point

---

### Common Struggles

> [!WARNING]
> - Not opening the packet the tool points to

---

## Task 10: Bonus: Actionable Results

**Room Objective:**  
Generate rules with **Tools → Firewall ACL Rules**.

---

### Key Learning

- Wireshark can write firewall rules from a selected packet
- Review before applying

---

The generated rule turns a finding into containment, in the syntax of products such as ipfw or iptables.

---

### Q1: ipfw rule denying packet 99's source IPv4?

`add deny ip from 10.121.70.151 to any in`

> [!NOTE]
> **Explanation:**  
> Generated by Wireshark.

---

### Q2: ipfw rule allowing packet 231's destination MAC?

`add allow MAC 00:d0:59:aa:af:80 any in`

> [!NOTE]
> **Explanation:**  
> Generated by Wireshark.

---

### Common Struggles

> [!WARNING]
> - Following the first filter result without checking context
> - Applying generated rules without reviewing them

---

### Insight

> [!TIP]
> Investigation should end in something that blocks or detects

---

# Tools / Technologies Introduced

- Wireshark
- Nmap patterns
- TLS key log file

---

# Detection Cheat Sheet

| Threat | First filter |
|-------|-------------|
| Port scan | SYN without ACK |
| ARP spoofing | `arp.duplicate-address-detected` |
| ICMP tunnel | `data.len > 64 and icmp` |
| DNS tunnel | Long query names |
| FTP brute force | `ftp.response.code == 530` |
| Log4j | `frame contains "jndi"` |

---

# Reflection

This is the room that felt most like real hunting.

> **Pattern → Filter → Evidence → Action**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Host and user identification anchors an incident
> - Cleartext protocols are a finding in themselves
