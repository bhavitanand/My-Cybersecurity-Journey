<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-06-network-traffic-analysis-02-wireshark-the-basics.svg" alt="Wireshark: The Basics banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Wireshark: The Basics

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Packet Analysis)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/wiresharkthebasics"><img src="https://cdn-images.tryhackme.com/room-icons/wiresharkthebasics-1785241455534.png" width="110" alt="Wireshark: The Basics room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/wiresharkthebasics"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **Wireshark**: its interface, dissecting packets, moving through captures and basic filtering.

It covers:

- GUI panes and capture details
- Packet dissection by layer
- Search, comments, exports and Expert Info
- Display filters and streams

> Wireshark reads packets; **the analysis is mine**. It is not an IDS.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Setup | ✔ |
| 2 | Tool Overview | Interface | ✔ |
| 3 | Packet Dissection | Layers | ✔ |
| 4 | Packet Navigation | Finding things | ✔ |
| 5 | Packet Filtering | Display filters | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Packet list, details and bytes panes
- Capture file properties
- Export objects
- Apply as filter, follow stream

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Open capture")
    n1("Packet list")
    n2("Details pane")
    n3("Follow stream")
    n4("Export objects")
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
  root((Wireshark The Basics))
    Introduction
      Setup
    Tool Overview
      Interface
    Packet Dissection
      Layers
    Packet Navigation
      Finding things
    Packet Filtering
      Display filters
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Know which capture to use.

---

### Key Learning

- Wireshark reads live traffic and capture files
- It is a **protocol analyser**, not an IDS

---

It shows packets and does not decide whether they are bad; that judgement is mine. Two files are provided, one matching the screenshots and one for the questions. My earlier notes are under [Networking](../../../Cyber-Security-101/05-networking).

---

### Q1: Which file simulates the screenshots?

`http1.pcapng`

> [!NOTE]
> **Explanation:**  
> Used to follow along.

---

### Q2: Which file answers the questions?

`Exercise.pcapng`

> [!NOTE]
> **Explanation:**  
> The task capture.

---

### Insight

> [!TIP]
> The tool shows, the analyst decides

---

### Common Struggles

> [!WARNING]
> - Answering from the screenshot file and not the exercise file

---

## Task 2: Tool Overview

**Room Objective:**  
Understand the interface and file details.

---

### Key Learning

- Three panes: **packet list, packet details, packet bytes**
- Capture File Properties gives hash, times, comments and counts

---

| Pane | Shows |
|-----|------|
| Packet List | One line per packet |
| Packet Details | Protocol breakdown |
| Packet Bytes | Hex and ASCII |

- Colouring rules highlight protocols
- **File → Merge** combines captures
- **Statistics → Capture File Properties** shows hash, times and comments

---

The list gives one line per packet, the details break the selected packet into layers and the bytes pane shows the raw hex and ASCII. Colouring rules highlight packet types so patterns stand out. Recording the file hash first shows which capture the findings came from.

---

### Q1: What is the flag in the capture file comments?

`TryHackMe_Wireshark_Demo`

> [!NOTE]
> **Explanation:**  
> Read from the capture properties.

---

### Q2: What is the total number of packets?

`58620`

> [!NOTE]
> **Explanation:**  
> Shown in the properties and status bar.

---

### Q3: What is the SHA256 of the capture?

`f446de335565fb0b0ee5e5a3266703c778b2f3dfad7efeaeccb2da5641a6d6eb`

> [!NOTE]
> **Explanation:**  
> Listed in the file properties.

---

### Insight

> [!TIP]
> Note the file hash before anything else, it is evidence

---

### Common Struggles

> [!WARNING]
> - Missing the comments stored inside the capture

---

## Task 3: Packet Dissection

**Room Objective:**  
Break packet 38 down layer by layer.

---

### Key Learning

- A packet is nested layers: frame, Ethernet, IP, TCP or UDP, application
- Clicking a field highlights its bytes

---

| Layer shown | Content |
|------------|--------|
| Frame | Arrival time, length |
| Ethernet | MAC addresses |
| IP | Addresses, TTL |
| TCP / UDP | Ports, payload |
| Application | HTTP, FTP, SMB data |

---

| Section in details pane | Typical fields |
|------------------------|----------------|
| Frame | Arrival time, length |
| Ethernet | Source and destination MAC |
| IP | Addresses, TTL |
| TCP/UDP | Ports, payload size, flags |
| HTTP/XML | Headers such as the e-tag, content |

---

### Q1: Which markup language is used under HTTP?

`eXtensible Markup Language`

> [!NOTE]
> **Explanation:**  
> Shown as the application data.

---

### Q2: What is the arrival date?

`05/13/2004`

> [!NOTE]
> **Explanation:**  
> From the Frame section.

---

### Q3: What is the TTL?

`47`

> [!NOTE]
> **Explanation:**  
> From the IP header.

---

### Q4: What is the TCP payload size?

`424`

> [!NOTE]
> **Explanation:**  
> From the TCP section.

---

### Q5: What is the e-tag value?

`9a01a-4696-7e354b00`

> [!NOTE]
> **Explanation:**  
> From the HTTP headers.

---

### Insight

> [!TIP]
> Every layer answers a different question about the same packet

---

### Common Struggles

> [!WARNING]
> - Looking for a field in the wrong layer

---

## Task 4: Packet Navigation

**Room Objective:**  
Find specific information in a large capture.

---

### Key Learning

- Go to packet, find packet, mark, comment, export objects, Expert Info
- Find Packet can search the list, details or bytes

---

| Feature | Use |
|--------|----|
| Go menu | Jump to a packet |
| Edit → Find Packet | Search by filter, hex, string or regex, in the right pane |
| Mark | Temporary highlight |
| Packet comments | Stay in the file |
| Export packets / objects | Share a subset or extract files |
| Expert Info | Suggested problems by severity |

---

Search needs both the right input type (string, hex, regex) and the right pane, otherwise nothing is found even though the text is there. Export Objects rebuilds files carried over protocols such as HTTP, and Expert Info summarises warnings and errors by severity.

---

### Q1: Search "r4w" in packet details. What is artist 1's name?

`r4w8173`

> [!NOTE]
> **Explanation:**  
> Found with a string search.

---

### Q2: What is the answer from packet 12's comment?

`911cd574a42865a956ccde2d04495ebf`

> [!NOTE]
> **Explanation:**  
> The comment leads to exporting data and taking its `md5sum`.

---

### Q3: What is the alien's name in the .txt file?

`PACKETMASTER`

> [!NOTE]
> **Explanation:**  
> Exported from the capture and read.

---

### Q4: How many warnings does Expert Info show?

`1636`

> [!NOTE]
> **Explanation:**  
> From the Warn category.

---

### Common Struggles

> [!WARNING]
> - Searching the wrong pane and finding nothing
> - Treating Expert Info as proof

---

### Insight

> [!TIP]
> A packet comment is a good place to leave my reasoning

---

## Task 5: Packet Filtering

**Room Objective:**  
Narrow traffic to what matters.

---

### Key Learning

- **Apply as filter**, prepare as filter, conversation filter, follow stream
- Display filters hide packets, they do not delete them

---

| Option | Effect |
|-------|-------|
| Apply as Filter | Filter on the clicked value |
| Prepare as Filter | Build without running |
| Conversation Filter | Related packets only |
| Colourise Conversation | Highlight without hiding |
| Apply as Column | Compare a field across packets |
| Follow Stream | Rebuild the conversation |

```text
http
tcp.port == 80
ip.addr == 192.168.1.2
```

> If you can click on it, you can filter it

---

Right clicking a field builds the filter for me, which avoids syntax mistakes. Follow Stream reassembles both sides of a conversation into readable text. It sets a filter that has to be cleared to see everything again.

---

### Q1: Packet 4: apply HTTP as a filter. What is the query?

`http`

> [!NOTE]
> **Explanation:**  
> Wireshark writes the protocol name.

---

### Q2: How many packets are displayed?

`1089`

> [!NOTE]
> **Explanation:**  
> Read from the status bar.

---

### Q3: Follow the HTTP stream of packet 33790. How many artists are there?

`3`

> [!NOTE]
> **Explanation:**  
> Counted in the server response.

---

### Q4: What is the second artist's name?

`Blad3`

> [!NOTE]
> **Explanation:**  
> From the same response.

---

### Insight

> [!TIP]
> Follow Stream turns packets back into a conversation

---

### Common Struggles

> [!WARNING]
> - Forgetting to clear a filter after following a stream

---

## Task 6: Conclusion

### Key Learning

- Navigate, filter, follow, record
- Check file properties first
- Mark and comment important packets

---

- Next: statistics and advanced filtering

---

These basics are what the next two Wireshark rooms build on.

---

### Insight

> [!TIP]
> Being quick at filtering matters more than knowing every menu

---

### Common Struggles

> [!WARNING]
> - Forgetting a filter is still applied

---

# Tools / Technologies Introduced

- Wireshark
- `md5sum`

---

# Wireshark Cheat Sheet

| Goal | Where |
|-----|------|
| File hash and comments | Statistics → Capture File Properties |
| Find a string | Edit → Find Packet |
| Extract files | File → Export Objects |
| Rebuild a session | Follow Stream |

---

# Reflection

Knowing where each feature lives saves time under pressure.

> **Overview → Search → Filter → Follow**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Record the capture hash for evidence integrity
> - Exported objects should be handled as potentially malicious
