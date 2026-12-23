<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-07-network-security-monitoring-02-network-discovery-detection.svg" alt="Network Discovery Detection banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Network Discovery Detection

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Scan Detection)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/networkdiscoverydetection"><img src="https://cdn-images.tryhackme.com/room-icons/61306d87a330ed00419e22e7-1757355846285" width="110" alt="Network Discovery Detection room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/networkdiscoverydetection"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers how attackers **discover** a network and how to detect it in logs.

It covers:

- Why discovery happens
- External vs internal scanning
- Horizontal vs vertical scans
- Ping sweep, SYN and UDP scans

> The same scan can be an attacker or your own team: **context decides**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Network Discovery | Purpose | ✔ |
| 3 | External vs Internal | Severity | ✔ |
| 4 | Horizontal vs Vertical | Patterns | ✔ |
| 5 | Mechanics of Scanning | Techniques | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Attack surface
- Allowlisting and threat intelligence for scanners
- Zeek connection states

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Scanner")
    n1("Port and host probes")
    n2("Zeek connection states")
    n3("Allowlist check")
    n4("Alert")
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
  root((Network Discovery Detection))
    Introduction
      Room goals
    Network Discovery
      Purpose
    External vs Internal
      Severity
    Horizontal vs Vertical
      Patterns
    Mechanics of Scanning
      Techniques
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Network Discovery

**Room Objective:**  
Understand what is being looked for.

---

### Key Learning

- Attackers map IPs, ports, OS versions and **services**
- Defenders use the same scanning to check their own exposure

---

Attackers want reachable assets, IPs, ports, OS, services and versions. Defenders scan too, to inventory and reduce exposure. To cut noise, SOCs allowlist known scanners and use threat intelligence to set severity.

---

Each answer narrows the options: which hosts are alive, which ports answer, which software and version sits behind them and therefore which weaknesses apply.

---

### Q1: Besides IPs, ports and OS version, what do attackers scan to find vulnerabilities?

`Services`

> [!NOTE]
> **Explanation:**  
> Running services and their versions reveal weaknesses.

---

### Insight

> [!TIP]
> Every open service is something an attacker will list

---

### Common Struggles

> [!WARNING]
> - Not knowing which services should be open

---

## Task 3: External vs Internal Scanning

**Room Objective:**  
Judge severity from direction.

---

### Key Learning

- **External** scans come from the internet and are constant
- **Internal** scans mean something inside is already looking around

---

| | External | Internal |
|--|---------|---------|
| Source | Outside | Private IP |
| Stage | Reconnaissance | Discovery |
| Severity | Low | High |
| Response | Block at the perimeter | Verify, escalate, start incident response |

```bash
head -n2 log-session-1.csv
```

---

| Direction | Typical meaning | Priority |
|----------|----------------|----------|
| External to internal | Background reconnaissance | Block, watch for follow up |
| Internal to internal | Compromised host or unauthorised tool | Investigate now |

Authorised vulnerability scanners also scan internally, so the source should be checked against the asset list.

---

### Q1: Which file shows internal scanning?

`log-session-2.csv`

> [!NOTE]
> **Explanation:**  
> Its source is a private address.

---

### Q2: How many log entries belong to the internal scanning IP?

`2276`

> [!NOTE]
> **Explanation:**  
> Count of its entries.

---

### Q3: Which external IP is performing external scanning?

`203.0.113.25`

> [!NOTE]
> **Explanation:**  
> External source against internal hosts.

---

### Insight

> [!TIP]
> Same technique, very different severity

---

### Common Struggles

> [!WARNING]
> - Escalating every internet scan

---

## Task 4: Horizontal vs Vertical Scanning

**Room Objective:**  
Recognise the two shapes.

---

### Key Learning

- **Horizontal:** one port across many hosts
- **Vertical:** many ports on one host

---

| Scan | Pattern |
|-----|--------|
| Horizontal | Same source and port, many hosts (WannaCry on 445) |
| Vertical | Same source and host, many ports |

---

```text
Horizontal:  src -> 10.0.0.1:445, 10.0.0.2:445, 10.0.0.3:445
Vertical:    src -> 10.0.0.5:21, 22, 80, 445, 3389
```

Horizontal suggests looking for a particular weakness anywhere, vertical suggests interest in one target.

---

### Q1: Which range was scanned horizontally?

`203.0.113.0/24`

> [!NOTE]
> **Explanation:**  
> One port across the range.

---

### Q2: Which IP was scanned vertically?

`192.168.230.145`

> [!NOTE]
> **Explanation:**  
> Many ports on one host.

---

### Q3: Which common service ports were scanned on one IP?

`80, 445, 3389`

> [!NOTE]
> **Explanation:**  
> HTTP, SMB and RDP.

---

### Insight

> [!TIP]
> The shape of the scan hints at the intent

---

### Common Struggles

> [!WARNING]
> - Mixing up the two names

---

## Task 5: The Mechanics of Scanning

**Room Objective:**  
Understand the packet behaviour.

---

### Key Learning

- Ping sweep finds live hosts, SYN and UDP scans find ports
- SYN scans leave handshakes unfinished
- UDP closed ports answer with ICMP

---

| Technique | Behaviour |
|----------|----------|
| Ping sweep | ICMP to find live hosts, often blocked |
| TCP SYN | SYN-ACK means open, handshake not needed to finish |
| UDP | ICMP unreachable means closed; silence is uncertain |

Kibana: Discover → All logs → entire time range. `zeek.conn.conn_state` shows the connection state.

---

| Technique | On the wire |
|----------|-------------|
| Ping sweep | ICMP echo requests across a range |
| TCP SYN scan | SYN sent, SYN-ACK received, handshake not completed |
| TCP connect | Full handshake then close |
| UDP scan | UDP probes, ICMP unreachable from closed ports |

---

### Q1: Which source IP performs a ping sweep?

`192.168.230.127`

> [!NOTE]
> **Explanation:**  
> ICMP to a whole subnet.

---

### Q2: What scan is 203.0.113.25 running against 192.168.230.145?

`TCP SYN Scan`

> [!NOTE]
> **Explanation:**  
> The connection state shows unfinished handshakes.

---

### Q3: Is there any UDP scanning? (Y/N)

`N`

> [!NOTE]
> **Explanation:**  
> No UDP scan pattern in the logs.

---

### Common Struggles

> [!WARNING]
> - Escalating every external scan
> - Ignoring internal scans because "it might be IT"

---

### Insight

> [!TIP]
> Many unfinished handshakes from one source is a SYN scan

---

# Tools / Technologies Introduced

- Kibana, Zeek logs
- Linux `head`

---

# Scan Triage Cheat Sheet

1. Internal or external source?
2. Known authorised scanner?
3. Horizontal or vertical?
4. Which ports?
5. Escalate internal unknown scans

---

# Reflection

Direction changes everything about how urgent a scan is.

> **Outside = probing, inside = already in**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Keep a schedule of authorised scans
> - An internal scanner needs root cause analysis, not just a block
