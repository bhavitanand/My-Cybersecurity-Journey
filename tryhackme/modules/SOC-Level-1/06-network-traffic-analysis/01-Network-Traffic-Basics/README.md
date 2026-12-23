<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-06-network-traffic-analysis-01-network-traffic-basics.svg" alt="Network Traffic Basics banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Network Traffic Basics

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Network Analysis)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/networktrafficbasics"><img src="https://cdn-images.tryhackme.com/room-icons/66c44fd9733427ea1181ad58-1759484406222" width="110" alt="Network Traffic Basics room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/networktrafficbasics"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Tap or mirror port")
    n1("Full packet capture")
    n2("Routers")
    n3("NetFlow and IPFIX")
    n4("Analyst")
    n0 --> n1
    n2 --> n3
    n1 --> n4
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c0
    class n3 c2
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Network Traffic Basics))
    Introduction
      What NTA is
    Purpose of NTA
      Why
    What Can We Observe?
      TCP/IP layers
    Sources and Flows
      Where traffic comes from
    How Can We Observe It?
      Collection methods
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand NTA as more than using Wireshark: it combines logs, deep packet inspection and flow statistics.

---

### Key Learning

- NTA = collecting and reading network data to understand **what is really communicating**
- Combines logs, deep packet inspection and flow statistics

---

Wireshark is one tool used for NTA, not the definition of it. An analyst moves between summary data, which shows who talked to whom and how much, and packet data, which shows what was said.

---

### Insight

> [!TIP]
> Logs tell me something happened, traffic can show what was in it

---

### Common Struggles

> [!WARNING]
> - Treating NTA and Wireshark as the same thing

---

## Task 2: What is the Purpose of Network Traffic Analysis?

**Room Objective:**  
See what logs cannot tell.

---

### Key Learning

- Logs often record only a summary of a request
- Traffic exposes the content, such as data hidden in DNS

---

### Scenario

Host WIN-016 sends many DNS queries to one domain with changing subdomains. Logs show names and types, but not the **content**. Packet inspection shows TXT replies carrying encoded C2 commands.

### SOC Uses

- Detect suspicious activity
- Reconstruct attacks
- Verify alerts

---

A DNS server log might show a long, odd query name. The traffic around it shows how often it repeats, how large the answers are and whether they carry commands. NTA is used for monitoring performance, spotting unusual downloads and transfers, and rebuilding an incident.

---

### Q1: What technique smuggles C2 commands via DNS?

`DNS tunneling`

> [!NOTE]
> **Explanation:**  
> Data hides inside queries and replies that are normally trusted.

---

### Insight

> [!TIP]
> Allowed protocols are where attackers hide

---

### Common Struggles

> [!WARNING]
> - Ignoring DNS because it is normal everywhere

---

## Task 3: What Network Traffic Can We Observe?

**Room Objective:**  
Know what each layer adds beyond logs.

---

### Key Learning

- Each layer of the stack adds fields a log may drop
- Useful ones: fragmentation fields, TCP sequence numbers, application payloads

---

| Layer | Usually logged | Needs packets for |
|------|---------------|------------------|
| Application | Headers, e.g. HTTP request and status | Payload, such as a ZIP's contents |
| Transport | Ports, flags | Sequence numbers (session hijacking) |
| Internet | IPs, TTL | Fragment offsets (fragmentation attacks) |
| Link | MAC addresses | Conflicting or gratuitous ARP (poisoning) |

---

| Layer | Examples of what to inspect |
|------|-----------------------------|
| Application | HTTP headers, bodies and transferred files, DNS names |
| Transport | Ports, flags, sequence numbers |
| Internet | Addresses, TTL, fragmentation |
| Link | MAC addresses, ARP |

Fragmentation splits data so that a sensor which does not reassemble it may miss the pattern, and unexpected jumps in sequence numbers can indicate an injected or hijacked session.

---

### Q1: What is the size in bytes of the ZIP attachment in the HTTP response?

`10485760`

> [!NOTE]
> **Explanation:**  
> The `Content-Length` header.

---

### Q2: Which attack is used to try to evade an IDS?

`fragmentation`

> [!NOTE]
> **Explanation:**  
> Tiny or overlapping fragments confuse reassembly.

---

### Q3: Which TCP header field helps detect session hijacking?

`sequence number`

> [!NOTE]
> **Explanation:**  
> A large unexplained jump suggests injected packets.

---

### Insight

> [!TIP]
> The fields nobody logs are often the ones that prove the attack

---

### Common Struggles

> [!WARNING]
> - Looking only at the application layer

---

## Task 4: Network Traffic Sources and Flows

**Room Objective:**  
Know where traffic originates and which direction it moves.

---

### Key Learning

- Sources are **endpoint** devices and **intermediary** devices
- Flows are **North-South** (in and out of the network) or **East-West** (inside it)
- Endpoints generate most of the traffic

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

North-South traffic passes the perimeter and is usually watched. East-West traffic stays inside, which is where lateral movement happens and where visibility is often weakest. Protocols also depend on each other: Kerberos authentication comes before an SMB session in a Windows domain.

---

### Q1: Which category of devices generates the most traffic?

`endpoint`

> [!NOTE]
> **Explanation:**  
> Traffic mostly starts and ends there.

---

### Q2: Which service is contacted first before an SMB session?

`kerberos`

> [!NOTE]
> **Explanation:**  
> It issues the service ticket.

---

### Q3: What does TLS stand for?

`Transport Layer Security`

> [!NOTE]
> **Explanation:**  
> The protocol securing HTTPS.

---

### Insight

> [!TIP]
> If I only watch the perimeter, lateral movement is invisible

---

### Common Struggles

> [!WARNING]
> - Mixing up which direction is East-West

---

## Task 5: How Can We Observe Network Traffic?

**Room Objective:**  
Learn the three collection methods.

---

### Key Learning

- Three ways to collect: **logs, full packet capture, flow statistics**
- Taps and port mirroring copy traffic for capture
- Flows (NetFlow, IPFIX) record metadata only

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

| Method | Gives | Cost |
|-------|-------|------|
| Logs | Events as devices describe them | Cheap, limited detail |
| Full capture | Everything on the wire | Large storage, privacy concerns |
| Flow data | Who, when, how much | Small, no content |

---

### Q1: What is the flag in the HTTP traffic in scenario 1?

`THM{FoundTheMalware}`

> [!NOTE]
> **Explanation:**  
> Found after placing the tap correctly.

---

### Q2: What is the flag in the DNS traffic in scenario 2?

`THM{C2CommandFound}`

> [!NOTE]
> **Explanation:**  
> Hidden in the captured DNS data.

---

### Insight

> [!TIP]
> Flow data finds the strange conversation, packets explain it

---

### Common Struggles

> [!WARNING]
> - Expecting to read file contents from flow records

---

## Task 6: Conclusion

### Key Learning

- Choose the data source to fit the question
- Logs and flows give breadth
- Packets give depth

---

- Next: hands-on analysis with Wireshark

---

Start broad with logs and flows, then go to packets for the time window and hosts that matter.

---

### Insight

> [!TIP]
> Narrow first, then dig

---

### Common Struggles

> [!WARNING]
> - Opening a huge capture with no question in mind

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

> [!IMPORTANT]
> - Know where capture exists before an incident
> - DNS deserves attention precisely because it is trusted
