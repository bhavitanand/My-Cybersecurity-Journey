# TryHackMe Room: Network Traffic Basics

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Network Analysis)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room explains **Network Traffic Analysis (NTA)**: why logs are not enough, what can be observed and how traffic is captured.

It covers:

- Purpose of NTA
- What each TCP/IP layer reveals
- Traffic sources and flows
- Logs, full packet capture and flow statistics

> Logs say that something happened, **packets show what was said**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | What NTA is | ✔ |
| 2 | Purpose of NTA | Why | ✔ |
| 3 | What Can We Observe? | TCP/IP layers | ✔ |
| 4 | Sources and Flows | Where traffic comes from | ✔ |
| 5 | How Can We Observe It? | Collection methods | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- DNS tunneling and beaconing
- Session hijacking, fragmentation, ARP poisoning
- North-South and East-West traffic
- Network TAP and port mirroring
- NetFlow and IPFIX

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand NTA as more than using Wireshark: it combines logs, deep packet inspection and flow statistics.

---

## Task 2: What is the Purpose of Network Traffic Analysis?

**Room Objective:**  
See what logs cannot tell.

---

### Scenario

Host WIN-016 sends many DNS queries to one domain with changing subdomains. Logs show names and types, but not the **content**. Packet inspection shows TXT replies carrying encoded C2 commands.

### SOC Uses

- Detect suspicious activity
- Reconstruct attacks
- Verify alerts

---

### Q1: What technique smuggles C2 commands via DNS?

`DNS tunneling`

**Explanation:**  
Data hides inside queries and replies that are normally trusted.

---

## Task 3: What Network Traffic Can We Observe?

**Room Objective:**  
Know what each layer adds beyond logs.

---

| Layer | Usually logged | Needs packets for |
|------|---------------|------------------|
| Application | Headers, e.g. HTTP request and status | Payload, such as a ZIP's contents |
| Transport | Ports, flags | Sequence numbers (session hijacking) |
| Internet | IPs, TTL | Fragment offsets (fragmentation attacks) |
| Link | MAC addresses | Conflicting or gratuitous ARP (poisoning) |

---

### Q1: What is the size in bytes of the ZIP attachment in the HTTP response?

`10485760`

**Explanation:**  
The `Content-Length` header.

---

### Q2: Which attack is used to try to evade an IDS?

`fragmentation`

**Explanation:**  
Tiny or overlapping fragments confuse reassembly.

---

### Q3: Which TCP header field helps detect session hijacking?

`sequence number`

**Explanation:**  
A large unexplained jump suggests injected packets.

---

### Insight

> The fields nobody logs are often the ones that prove the attack

---

## Task 4: Network Traffic Sources and Flows

**Room Objective:**  
Know where traffic originates and which direction it moves.

---

| Sources | Examples |
|--------|---------|
| Intermediary | Firewalls, switches, proxies, IDS/IPS, routers |
| Endpoint | Servers, hosts, IoT, printers, cloud, phones |

| Flow | Meaning |
|-----|--------|
| North-South | Enters or leaves the LAN through the firewall |
| East-West | Stays inside, often less monitored, used for lateral movement |

Flow examples: HTTPS through an inspecting proxy, DNS through an internal resolver, SMB after Kerberos authentication.

---

### Q1: Which category of devices generates the most traffic?

`endpoint`

**Explanation:**  
Traffic mostly starts and ends there.

---

### Q2: Which service is contacted first before an SMB session?

`kerberos`

**Explanation:**  
It issues the service ticket.

---

### Q3: What does TLS stand for?

`Transport Layer Security`

**Explanation:**  
The protocol securing HTTPS.

---

## Task 5: How Can We Observe Network Traffic?

**Room Objective:**  
Learn the three collection methods.

---

| Method | Notes |
|-------|------|
| Logs | No universal format; Syslog and SNMP standardise transport |
| Full packet capture | Network TAP or port mirroring |
| Flow statistics | NetFlow (Cisco), IPFIX (vendor neutral) |

```text
Switch(config)# monitor session 1 source interface fastEthernet0/1
Switch(config)# monitor session 1 destination interface fastEthernet0/2
```

Plan for placement, storage (about 10.8 TB a day at 1 Gbps) and the performance cost of mirroring.

---

### Q1: What is the flag in the HTTP traffic in scenario 1?

`THM{FoundTheMalware}`

**Explanation:**  
Found after placing the tap correctly.

---

### Q2: What is the flag in the DNS traffic in scenario 2?

`THM{C2CommandFound}`

**Explanation:**  
Hidden in the captured DNS data.

---

### Common Struggles

- Capturing in the wrong place and missing East-West traffic
- Expecting logs to hold payloads

---

## Task 6: Conclusion

- Next: hands-on analysis with Wireshark

---

# Tools / Technologies Introduced

- Wireshark, tcpdump
- Snort, Suricata, Zeek
- NetFlow / IPFIX

---

# NTA Cheat Sheet

| Question | Source |
|---------|-------|
| Who talked to whom? | Flow data, firewall logs |
| What was sent? | Packet capture |
| Was it normal? | Baseline |

---

# Reflection

NTA is how an alert gets proven or dismissed.

> **Log → Packet → Proof**

### From a SOC / DFIR POV

- Know where capture exists before an incident
- DNS deserves attention precisely because it is trusted
