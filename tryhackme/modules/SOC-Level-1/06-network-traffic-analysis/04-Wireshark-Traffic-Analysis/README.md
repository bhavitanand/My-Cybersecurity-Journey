# TryHackMe Room: Wireshark: Traffic Analysis

**Path:** SOC Level 1  
**Module Type:** Practical (Threat Detection in Packets)  
**Difficulty:** Intermediate  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Correlate packet details into a picture of malicious activity.

---

## Task 2: Nmap Scans

**Room Objective:**  
Recognise TCP connect, SYN and UDP scans.

---

| Scan | Pattern | Filter |
|-----|--------|-------|
| TCP connect (`-sT`) | Full handshake, window > 1024 | `tcp.flags.syn==1 and tcp.flags.ack==0 and tcp.window_size > 1024` |
| SYN (`-sS`) | No full handshake, window <= 1024 | `tcp.flags.syn==1 and tcp.flags.ack==0 and tcp.window_size <= 1024` |
| UDP (`-sU`) | Closed ports return ICMP 3/3 | `icmp.type==3 and icmp.code==3` |

---

### Q1: How many TCP connect scans?

`1000`

**Explanation:**  
Count with the connect scan filter.

---

### Q2: Which scan type hit TCP port 80?

`TCP Connect`

**Explanation:**  
The full handshake is visible.

---

### Q3: How many UDP closed port messages?

`1083`

**Explanation:**  
ICMP port unreachable count.

---

### Q4: Which UDP port between 55 and 70 is open?

`68`

**Explanation:**  
No unreachable reply for it.

---

## Task 3: ARP Poisoning and MITM

**Room Objective:**  
Spot spoofing and what the attacker captured.

---

```text
arp.opcode == 1
arp.opcode == 2
arp.duplicate-address-detected or arp.duplicate-address-frame
```

Signs: two MACs claiming one IP, ARP floods, and another host's HTTP traffic arriving at the attacker's MAC. ARP has no authentication and stays on the local network.

---

### Q1: How many ARP requests did the attacker craft?

`284`

**Explanation:**  
ARP requests filtered by the attacker's MAC.

---

### Q2: How many HTTP packets did the attacker receive?

`90`

**Explanation:**  
HTTP packets destined to that MAC.

---

### Q3: How many username and password entries were sniffed?

`6`

**Explanation:**  
Counted in the submitted forms.

---

### Q4: What is the password of Client986?

`clientnothere!`

**Explanation:**  
Visible in cleartext.

---

### Q5: What comment did Client354 leave?

`Nice work!`

**Explanation:**  
Visible in cleartext.

---

## Task 4: Identifying Hosts

**Room Objective:**  
Name the machines and users involved.

---

```text
dhcp.option.dhcp == 3          request (option 12 hostname, 50 requested IP)
dhcp.option.dhcp == 5          ACK
nbns.name contains "keyword"
kerberos.CNameString and !(kerberos.CNameString contains "$")
```

In Kerberos, names ending in `$` are hosts, others are users.

---

### Q1: MAC of host "Galaxy A30"?

`9a:81:41:cb:96:6c`

**Explanation:**  
From its DHCP request.

---

### Q2: Registration requests by workstation LIVALJM?

`16`

**Explanation:**  
Filtered NBNS.

---

### Q3: Which host requested 172.16.13.85?

`Galaxy-A12`

**Explanation:**  
DHCP requested IP option.

---

### Q4: IP of user u5 (defanged)?

`10[.]1[.]12[.]2`

**Explanation:**  
Kerberos CNameString.

---

### Q5: Hostname of the available host in Kerberos?

`xp1$`

**Explanation:**  
The `$` marks a machine account.

---

## Task 5: Tunneling Traffic

**Room Objective:**  
Spot data hidden in ICMP and DNS.

---

```text
data.len > 64 and icmp
dns.qry.name.len > 15 and !mdns
dns contains "dnscat"
```

Signs: unusual volume or size, long encoded subdomains. Attackers may keep ICMP at normal size to hide.

---

### Q1: Which protocol is tunnelled inside ICMP?

`SSH`

**Explanation:**  
Visible in the ICMP payload.

---

### Q2: Which domain receives the anomalous DNS queries?

`dataexfil[.]com`

**Explanation:**  
Long encoded subdomains point to it.

---

## Task 6: FTP

**Room Objective:**  
Investigate a cleartext file transfer.

---

| Filter | Meaning |
|-------|--------|
| `ftp.response.code == 530` | Failed login |
| `ftp.response.code == 230` | Successful login |
| `ftp.response.code == 213` | File status |
| `ftp.request.command == "PASS"` | Passwords sent |

---

### Q1: How many incorrect login attempts?

`737`

**Explanation:**  
Code 530 count.

---

### Q2: Size of the file accessed by the ftp account?

`39424`

**Explanation:**  
From the 213 response.

---

### Q3: What document was uploaded?

`resume.doc`

**Explanation:**  
Seen in the transfer commands.

---

### Q4: What permission command was used?

`CHMOD 777`

**Explanation:**  
Makes it readable, writable and executable by all.

---

### Insight

> Many failures followed by success deserves escalation

---

## Task 7: HTTP

**Room Objective:**  
Find odd User-Agents and a Log4j attempt.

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

### Q1: How many anomalous User-Agent types?

`6`

**Explanation:**  
Reviewed the User-Agent column.

---

### Q2: Which packet has the subtle spelling difference?

`52`

**Explanation:**  
Found by comparing values.

---

### Q3: Which packet starts the Log4j attack?

`444`

**Explanation:**  
The POST carrying the payload.

---

### Q4: Which IP does the decoded command contact? (defanged)

`62[.]210[.]130[.]250`

**Explanation:**  
Decoded from base64.

---

## Task 8: Decrypting HTTPS

**Room Objective:**  
Use a TLS key log file.

---

```text
tls.handshake.type == 1    Client Hello
tls.handshake.type == 2    Server Hello
```

Keys must be logged during capture (`SSLKEYLOGFILE`), then added under Preferences → Protocols → TLS.

---

### Q1: Frame of the Client Hello to accounts.google.com?

`16`

**Explanation:**  
Handshake filter.

---

### Q2: After decrypting, how many HTTP2 packets?

`115`

**Explanation:**  
Filter `http2`.

---

### Q3: Authority header in frame 322? (defanged)

`safebrowsing[.]googleapis[.]com`

**Explanation:**  
In the decompressed headers.

---

### Q4: What is the flag?

`FLAG{THM-PACKETMASTER}`

**Explanation:**  
Found in the decrypted data.

---

## Task 9: Bonus: Cleartext Credentials

**Room Objective:**  
Use **Tools → Credentials** (Wireshark 3.1+), then verify manually.

---

### Q1: Packet with HTTP Basic Auth credentials?

`237`

**Explanation:**  
Listed in the Credentials window.

---

### Q2: Packet where an empty password was submitted?

`170`

**Explanation:**  
Found in the same list.

---

## Task 10: Bonus: Actionable Results

**Room Objective:**  
Generate rules with **Tools → Firewall ACL Rules**.

---

### Q1: ipfw rule denying packet 99's source IPv4?

`add deny ip from 10.121.70.151 to any in`

**Explanation:**  
Generated by Wireshark.

---

### Q2: ipfw rule allowing packet 231's destination MAC?

`add allow MAC 00:d0:59:aa:af:80 any in`

**Explanation:**  
Generated by Wireshark.

---

### Common Struggles

- Following the first filter result without checking context
- Applying generated rules without reviewing them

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

- Host and user identification anchors an incident
- Cleartext protocols are a finding in themselves
