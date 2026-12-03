# TryHackMe Room: Network Discovery Detection

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Scan Detection)  
**Difficulty:** Beginner  
**Status:** Completed  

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

**Explanation:**  
Running services and their versions reveal weaknesses.

---

### Insight

> Every open service is something an attacker will list

---

### Common Struggles

- Not knowing which services should be open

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

**Explanation:**  
Its source is a private address.

---

### Q2: How many log entries belong to the internal scanning IP?

`2276`

**Explanation:**  
Count of its entries.

---

### Q3: Which external IP is performing external scanning?

`203.0.113.25`

**Explanation:**  
External source against internal hosts.

---

### Insight

> Same technique, very different severity

---

### Common Struggles

- Escalating every internet scan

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

**Explanation:**  
One port across the range.

---

### Q2: Which IP was scanned vertically?

`192.168.230.145`

**Explanation:**  
Many ports on one host.

---

### Q3: Which common service ports were scanned on one IP?

`80, 445, 3389`

**Explanation:**  
HTTP, SMB and RDP.

---

### Insight

> The shape of the scan hints at the intent

---

### Common Struggles

- Mixing up the two names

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

**Explanation:**  
ICMP to a whole subnet.

---

### Q2: What scan is 203.0.113.25 running against 192.168.230.145?

`TCP SYN Scan`

**Explanation:**  
The connection state shows unfinished handshakes.

---

### Q3: Is there any UDP scanning? (Y/N)

`N`

**Explanation:**  
No UDP scan pattern in the logs.

---

### Common Struggles

- Escalating every external scan
- Ignoring internal scans because "it might be IT"

---

### Insight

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

- Keep a schedule of authorised scans
- An internal scanner needs root cause analysis, not just a block
