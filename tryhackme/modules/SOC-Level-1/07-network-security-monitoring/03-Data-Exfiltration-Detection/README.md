<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-07-network-security-monitoring-03-data-exfiltration-detection.svg" alt="Data Exfiltration Detection banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Data Exfiltration Detection

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Exfiltration Detection)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/dataexfildetection"><img src="https://cdn-images.tryhackme.com/room-icons/5e8dd9a4a45e18443162feab-1759389377011" width="110" alt="Data Exfiltration Detection room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/dataexfildetection"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers how data is **stolen out of a network** and how to catch it over DNS, FTP, HTTP and ICMP.

It covers:

- Motives and techniques
- Indicators per channel
- Wireshark filters and Splunk searches

> Attackers prefer protocols **you cannot easily block**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Lab Connection | Setup | ✔ |
| 3 | Overview | Techniques and indicators | ✔ |
| 4 | DNS Tunneling | Detection | ✔ |
| 5 | FTP | Detection | ✔ |
| 6 | HTTP | Detection | ✔ |
| 7 | ICMP | Detection | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Collection, staging, transport, C2 coordination
- Network, host and cloud exfiltration
- High entropy queries and large uploads

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Collect")
    n1("Stage")
    n2("Transport out")
    n3("C2 confirms")
    n4("Network logs")
    n5("Host logs")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n2 --> n4
    n2 --> n5
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c5
    class n4 c5
    class n5 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Data Exfiltration Detection))
    Introduction
      Room goals
    Lab Connection
      Setup
    Overview
      Techniques and indicators
    DNS Tunneling
      Detection
    FTP
      Detection
    HTTP
      Detection
    ICMP
      Detection
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 3: Overview, Techniques and Indicators

**Room Objective:**  
Understand why and how data leaves.

---

### Key Learning

- Stages: collect, stage, transport, coordinate
- Channels can be network, host or cloud based

---

Motives: money, espionage, extortion, sabotage, reconnaissance.

| Type | Examples | Where to look |
|-----|---------|--------------|
| Network | HTTP/S uploads, FTP, DNS, ICMP | Proxy, firewall, flow, DNS logs |
| Host | PowerShell, rclone, curl, archiving, USB | Sysmon, EDR, auditd |
| Cloud | Object storage uploads | Cloud audit logs |

---

Data is often gathered and compressed before it moves, so a new archive in an odd folder can be the warning before any traffic. Volume, destination, time of day and the process doing the sending are the general indicators.

---

### Q1: Exfiltration over HTTP is which technique?

`Network-based`

> [!NOTE]
> **Explanation:**  
> Data leaves over network traffic.

---

### Insight

> [!TIP]
> The way out is usually a protocol the business already allows

---

### Common Struggles

> [!WARNING]
> - Having no idea what normal outbound volume looks like

---

## Task 4: DNS Tunneling

**Room Objective:**  
Detect data hidden in queries.

---

### Key Learning

- Data is encoded into **subdomain labels**
- DNS is rarely blocked

---

Indicators: very many queries to one domain, long labels, base32/64 looking names, TXT or NULL records, regular intervals.

```text
dns
dns.flags.response == 0
dns && frame.len > 70
index=data_exfil sourcetype=DNS_logs
```

---

```text
c2VjcmV0IGZpbGU.tunnel.example.com
```

Each query carries a chunk and the attacker's DNS server rebuilds it.

```spl
index=data_exfil sourcetype=DNS_logs
| eval len=len(query) | where len>40
| stats count by src_ip, query
```

Field names depend on the data, so adjust them to what the index holds.

---

### Q1: Which suspicious domain receives the traffic?

`tunnelcorp.net`

> [!NOTE]
> **Explanation:**  
> Long encoded subdomains point to it.

---

### Q2: How many suspicious tunneling logs were observed?

`315`

> [!NOTE]
> **Explanation:**  
> Count of queries to that domain.

---

### Q3: Which local IP sent the most?

`192.168.1.103`

> [!NOTE]
> **Explanation:**  
> Top source in the statistics.

---

### Insight

> [!TIP]
> Hundreds of unique long names under one domain are not browsing

---

### Common Struggles

> [!WARNING]
> - Counting queries without looking at their length or uniqueness

---

## Task 5: FTP

**Room Objective:**  
Find uploads and stolen files.

---

### Key Learning

- FTP is cleartext, so streams reveal users, commands and file contents
- `STOR` means upload

---

```text
ftp || ftp-data
ftp.request.command == "USER" || ftp.request.command == "PASS"
ftp contains "STOR"
ftp contains "csv"
ftp && frame.len > 90
```

Follow the TCP stream to read contents.

---

Because nothing is encrypted, following the data stream shows exactly what left. That is helpful for impact assessment and a reason FTP should be replaced.

---

### Q1: How many connections came from the guest account?

`5`

> [!NOTE]
> **Explanation:**  
> Count of guest sessions.

---

### Q2: Which customer file did the root account exfiltrate?

`customer_data.xlsx`

> [!NOTE]
> **Explanation:**  
> Seen in the transfer.

---

### Q3: Which internal IP sent the largest payload outside?

`192.168.1.105`

> [!NOTE]
> **Explanation:**  
> Largest frames to an external IP.

---

### Q4: What flag is in the CSV transfer stream?

`THM{ftp_exfil_hidden_flag}`

> [!NOTE]
> **Explanation:**  
> Read by following the stream.

---

### Insight

> [!TIP]
> Cleartext protocols make evidence easy, for both sides

---

### Common Struggles

> [!WARNING]
> - Reading the control channel and not the data channel

---

## Task 6: HTTP

**Room Objective:**  
Spot large or unusual POSTs.

---

### Key Learning

- Large or unusual **POST** requests to rare domains
- HTTPS hides content, not volume or destination

---

Methods: bulk POST, data in GET parameters or headers, chunking, cloud staging, HTTPS.

```spl
index="data_exfil" sourcetype="http_logs" method=POST
| stats count avg(bytes_sent) max(bytes_sent) by domain | sort - count

index="data_exfil" sourcetype="http_logs" method=POST bytes_sent > 600
| table _time src_ip uri domain dst_ip bytes_sent | sort - bytes_sent
```

---

Start with statistics per domain, then list the individual requests above a size threshold. The proxy log gives who and how much, and the capture shows what was inside when the traffic is not encrypted.

---

### Q1: Which internal host exfiltrated the data?

`192.168.1.103`

> [!NOTE]
> **Explanation:**  
> Source of the large POST.

---

### Q2: What flag is in the exfiltrated data?

`THM{http_raw_3xf1ltr4t10n_succ3ss}`

> [!NOTE]
> **Explanation:**  
> Found in the matching PCAP stream.

---

### Insight

> [!TIP]
> A rare domain receiving big uploads deserves attention

---

### Common Struggles

> [!WARNING]
> - Filtering only on size and missing many small uploads

---

## Task 7: ICMP

**Room Objective:**  
Spot data in ping payloads.

---

### Key Learning

- Echo requests have a data field that can carry anything
- Oversized or frequent pings stand out

---

```text
icmp
icmp.type == 8
icmp.type == 8 and frame.len > 100
```

A normal ping is about 74 bytes.

---

A normal ping repeats a fixed pattern of padding. Readable or encoded text there, or payloads much larger than usual, means ICMP is being used as a transport.

---

### Q1: What flag is in the ICMP data?

`THM{1cmp_3ch0_3xf1ltr4t10n_succ3ss}`

> [!NOTE]
> **Explanation:**  
> Recovered from the large echo payloads.

---

### Insight

> [!TIP]
> Check what a ping is carrying

---

### Common Struggles

> [!WARNING]
> - Treating ICMP as only diagnostics

---

# Tools / Technologies Introduced

- Wireshark, tshark
- Splunk

---

# Exfiltration Cheat Sheet

| Channel | Signal |
|--------|-------|
| DNS | Long, many, one domain |
| FTP | STOR to external |
| HTTP | Large POST to rare domain |
| ICMP | Oversized echo |

---

# Reflection

By this stage the attacker is at their goal, so speed matters.

> **Who sent, how much, to where**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Record volume and files for impact assessment
> - Correlate process, user and network evidence
