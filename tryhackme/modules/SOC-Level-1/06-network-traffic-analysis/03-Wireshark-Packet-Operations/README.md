<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-06-network-traffic-analysis-03-wireshark-packet-operations.svg" alt="Wireshark: Packet Operations banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Wireshark: Packet Operations

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Packet Analysis)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/wiresharkpacketoperations"><img src="https://cdn-images.tryhackme.com/room-icons/bb24ef2ae686b98e2866cd72feac969b.png" width="110" alt="Wireshark: Packet Operations room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/wiresharkpacketoperations"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room goes deeper with Wireshark: **statistics** for the big picture and **display filters** for precision.

It covers:

- Resolved addresses, conversations, endpoints, GeoIP
- IP, DNS and HTTP statistics
- Capture vs display filters
- Operators and advanced functions

> Statistics form the hypothesis, **filters test it**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Setup | ✔ |
| 2 | Statistics: Summary | Big picture | ✔ |
| 3 | Statistics: Protocol Details | IP, DNS, HTTP | ✔ |
| 4 | Filtering Principles | Syntax | ✔ |
| 5 | Protocol Filters | IP, TCP, HTTP, DNS | ✔ |
| 6 | Advanced Filtering | Functions | ✔ |

---

# Key Concepts Covered

- Protocol hierarchy and conversations
- Comparison and logical operators
- `contains`, `matches`, `in`, `upper`, `lower`, `string`

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Statistics overview")
    n1("Protocol hierarchy")
    n2("Conversations")
    n3("Filter with operators")
    n4("Target packets")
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
  root((Wireshark Packet Operations))
    Introduction
      Setup
    Statistics Summary
      Big picture
    Statistics Protocol Details
      IP, DNS, HTTP
    Filtering Principles
      Syntax
    Protocol Filters
      IP, TCP, HTTP, DNS
    Advanced Filtering
      Functions
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Set up with `Exercise.pcapng`. Do not interact with any listed domain or IP.

---

### Key Learning

- Moves from reading packets to summarising and filtering a large capture
- Indicators in it must not be visited

---

With tens of thousands of packets, reading in order is not realistic, so statistics and filters come first.

---

### Insight

> [!TIP]
> Start with the summary, not packet one

---

### Common Struggles

> [!WARNING]
> - Interacting with a domain found in a capture

---

## Task 2: Statistics | Summary

**Room Objective:**  
Understand the scope of a capture.

---

### Key Learning

- Statistics menu: resolved addresses, protocol hierarchy, conversations, endpoints
- GeoIP databases add country, city and AS organisation

---

| Menu (Statistics) | Shows |
|------------------|------|
| Resolved Addresses | Hostnames from DNS answers |
| Protocol Hierarchy | Protocol share |
| Conversations | Pairs of endpoints |
| Endpoints | Individual addresses, MAC vendor names |

Name resolution and MaxMind GeoIP databases are enabled in Preferences.

---

Protocol hierarchy shows what the capture is made of, conversations show which pairs talk and how much, and endpoints list each host. GeoIP only appears when the databases are configured in the preferences.

---

### Q1: IP of the hostname starting with "bbc"?

`199.232.24.81`

> [!NOTE]
> **Explanation:**  
> From Resolved Addresses.

---

### Q2: How many IPv4 conversations?

`435`

> [!NOTE]
> **Explanation:**  
> From Conversations.

---

### Q3: How many kilobytes were transferred from the "Micro-St" MAC?

`7474`

> [!NOTE]
> **Explanation:**  
> From Ethernet Endpoints with name resolution.

---

### Q4: How many IPs are linked with Kansas City?

`4`

> [!NOTE]
> **Explanation:**  
> GeoIP columns in Endpoints.

---

### Q5: Which IP is linked with the Blicnet AS organisation?

`188.246.82.7`

> [!NOTE]
> **Explanation:**  
> GeoIP AS organisation column.

---

### Insight

> [!TIP]
> The biggest talker is the first host to look at

---

### Common Struggles

> [!WARNING]
> - Reading bytes when the question asks for kilobytes

---

## Task 3: Statistics | Protocol Details

**Room Objective:**  
Break down specific protocols.

---

### Key Learning

- Protocol specific statistics exist for IPv4, DNS and HTTP
- DNS statistics show response times
- HTTP statistics group requests by host

---

- IPv4 / IPv6 Statistics
- DNS: codes, types, service statistics
- HTTP: request and response codes, requests by host

---

IPv4 statistics rank addresses and ports, DNS statistics include request and response timing, and HTTP statistics group requests by host. Each answers a question that would take several filters by hand.

---

### Q1: Most used IPv4 destination address?

`10.100.1.33`

> [!NOTE]
> **Explanation:**  
> IPv4 destinations statistics.

---

### Q2: Maximum DNS request-response time?

`0.467897`

> [!NOTE]
> **Explanation:**  
> DNS service statistics.

---

### Q3: How many HTTP requests by `rad[.]msn[.]com`?

`39`

> [!NOTE]
> **Explanation:**  
> HTTP requests by host.

---

### Insight

> [!TIP]
> Unusual hosts show up quickly in a request list

---

### Common Struggles

> [!WARNING]
> - Opening the wrong statistics view for the protocol

---

## Task 4: Packet Filtering | Principles

**Room Objective:**  
Understand filter types and syntax.

---

### Key Learning

- **Capture filters** limit what is recorded, **display filters** limit what is shown
- Their syntax is different
- Operators: `==`, `!=`, `>`, `<`, `and`, `or`, `not`

---

| Capture filter | Display filter |
|---------------|---------------|
| Decides what is saved | Decides what is shown |
| Set before capture | Changeable any time |
| `tcp port 80` | `tcp.port == 80` |

| Operator | Symbol |
|---------|-------|
| eq, ne | `==`, `!=` |
| gt, lt, ge, le | `>`, `<`, `>=`, `<=` |
| and, or, not | `&&`, `\|\|`, `!` |

Prefer `!(ip.src == x)` over `ip.src != x`. Filter bar: green valid, red invalid, yellow unreliable.

---

```text
Capture filter:  tcp port 80
Display filter:  tcp.port == 80
```

A capture filter cannot be undone after the fact, so during an investigation I would rather capture more and filter on display.

---

### Insight

> [!TIP]
> What a capture filter drops is gone

---

### Common Struggles

> [!WARNING]
> - Typing capture filter syntax into the display bar

---

## Task 5: Packet Filtering | Protocol Filters

**Room Objective:**  
Filter by protocol fields.

---

### Key Learning

- Filter by protocol and then by field
- `ip`, `tcp`, `udp`, `dns` and `http` fields can be combined
- Count shown in the status bar answers how many

---

```text
ip.addr == 10.10.10.0/24
ip.ttl < 10
tcp.port == 4444
udp.dstport == 53
http.request.method == "GET" && tcp.port == 80
http.response.code == 200
dns.flags.response == 0
dns.qry.type == 1
```

`ip.addr` ignores direction; `ip.src` and `ip.dst` do not.

---

```text
ip
ip.ttl < 10
tcp.port == 4444
http.request.method == "GET" and tcp.dstport == 80
dns.qry.type == 1
```

---

### Q1: How many IP packets?

`81420`

> [!NOTE]
> **Explanation:**  
> Filter `ip`.

---

### Q2: Packets with TTL less than 10?

`66`

> [!NOTE]
> **Explanation:**  
> Filter `ip.ttl < 10`.

---

### Q3: Packets using TCP port 4444?

`632`

> [!NOTE]
> **Explanation:**  
> Filter `tcp.port == 4444`.

---

### Q4: HTTP GET requests to port 80?

`527`

> [!NOTE]
> **Explanation:**  
> Method filter combined with the port.

---

### Q5: Type A DNS queries?

`51`

> [!NOTE]
> **Explanation:**  
> Filtered on query type 1 requests.

---

### Insight

> [!TIP]
> Port 4444 is a common default for attack tools, so it earns a look

---

### Common Struggles

> [!WARNING]
> - Using `tcp.port` when only the destination port is meant

---

## Task 6: Advanced Filtering

**Room Objective:**  
Search inside fields and use functions.

---

### Key Learning

- `contains` and `matches` search inside values
- `in {}` tests a set, `upper()`, `lower()` and `string()` transform fields
- Profiles and filter buttons save work

---

| Filter | Example |
|-------|--------|
| contains (case sensitive) | `http.server contains "Apache"` |
| matches (regex) | `http.host matches "\.(php\|html)"` |
| in | `tcp.port in {80 443 8080}` |
| upper / lower | `lower(http.server) contains "apache"` |
| string | `string(frame.number) matches "[13579]$"` |

Wireshark also supports filter bookmarks, buttons and profiles.

---

```text
http.server contains "Microsoft-IIS" and !(tcp.srcport == 80)
tcp.port in {3333 4444 9999}
string(ip.ttl) matches "[02468]$"
```

These show the technique behind the questions. A profile stores columns, colours and settings, which is how the checksum question changes its answer.

---

### Q1: Microsoft IIS packets that did not originate from port 80?

`21`

> [!NOTE]
> **Explanation:**  
> Matched the server string and excluded source port 80.

---

### Q2: IIS packets with version 7.5?

`71`

> [!NOTE]
> **Explanation:**  
> Matched the version in the server field.

---

### Q3: Total packets using ports 3333, 4444 or 9999?

`2235`

> [!NOTE]
> **Explanation:**  
> Set membership with `in`.

---

### Q4: Packets with even TTL numbers?

`77289`

> [!NOTE]
> **Explanation:**  
> Converted TTL to a string and matched even endings.

---

### Q5: In the "Checksum Control" profile, how many bad TCP checksum packets?

`34185`

> [!NOTE]
> **Explanation:**  
> Switched profile and counted.

---

### Q6: How many packets does the existing filter button show?

`261`

> [!NOTE]
> **Explanation:**  
> Applied the saved button.

---

### Insight

> [!TIP]
> Converting a field to text opens up pattern matching on numbers

---

### Common Struggles

> [!WARNING]
> - Using display syntax as a capture filter
> - Forgetting that `contains` is case sensitive

---

# Tools / Technologies Introduced

- Wireshark statistics and profiles
- MaxMind GeoIP

---

# Filter Cheat Sheet

```text
ip.src == 10.0.0.1
tcp.port in {80 443}
http.server contains "Apache"
http.request.uri matches "\.php"
```

---

# Reflection

Statistics first stops me scrolling through thousands of packets.

> **Summarise → Hypothesise → Filter**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Unusual ports and geographies are quick leads
> - Saved filters make investigations repeatable
