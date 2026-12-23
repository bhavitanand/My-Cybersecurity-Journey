<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-07-network-security-monitoring-06-snort.svg" alt="Snort banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Snort

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (IDS/IPS Tooling)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/snort"><img src="https://cdn-images.tryhackme.com/room-icons/232979a675e1dd0f567ea004d1996e84.png" width="110" alt="Snort room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/snort"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room goes deep into **Snort**: IDS vs IPS, each operating mode, PCAP investigation and writing rules.

It covers:

- IDS and IPS types
- Sniffer, logger, IDS/IPS and PCAP modes
- Rule structure
- Configuration and rule sets

> Test rules before **trusting** them

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Snort | ✔ |
| 2 | Interactive Material and VM | Setup | ✔ |
| 3 | IDS/IPS | Types | ✔ |
| 4 | First Interaction | Version and config test | ✔ |
| 5 | Sniffer Mode | Viewing | ✔ |
| 6 | Packet Logger Mode | Saving | ✔ |
| 7 | IDS/IPS Mode | Alerting | ✔ |
| 8 | PCAP Investigation | Offline analysis | ✔ |
| 9 | Rule Structure | Writing rules | ✔ |
| 10 | Operation Logic | Components | ✔ |
| 11 | Conclusion | Good practice | ✔ |

---

# Key Concepts Covered

- NIDS, HIDS, NIPS, HIPS, NBA
- Baselining
- Alert modes
- Rule actions and options

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Packet")
    n1("Snort rules")
    n2("Alert mode")
    n3("Drop inline as NIPS")
    n0 --> n1
    n1 --> n2
    n1 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c5
    class n3 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Snort))
    Introduction
      Snort
    Interactive Material and VM
      Setup
    IDS/IPS
      Types
    First Interaction
      Version and config test
    Sniffer Mode
      Viewing
    Packet Logger Mode
      Saving
    IDS/IPS Mode
      Alerting
    PCAP Investigation
      Offline analysis
    Rule Structure
      Writing rules
    Operation Logic
      Components
    Conclusion
      Good practice
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Interactive Material and VM

**Room Objective:**  
Set up `Task-Exercises` and the traffic generator.

---

### Key Learning

- Exercise files and a traffic generator come with the VM
- Run the generator before live tasks
- The exercise folder holds rules and captures

---

```bash
sudo ./traffic-generator.sh
./.easy.sh
```

---

The generator creates traffic so Snort has something to observe in live modes.

---

### Q1: What is the output of `./.easy.sh`?

`Too Easy!`

> [!NOTE]
> **Explanation:**  
> Confirms the exercise folder works.

---

### Insight

> [!TIP]
> Without traffic a working rule looks broken

---

### Common Struggles

> [!WARNING]
> - Forgetting to start the generator

---

## Task 3: Introduction to IDS/IPS

**Room Objective:**  
Separate detection from prevention.

---

### Key Learning

- IDS alerts, **IPS** stops
- Network and host variants of each, plus behaviour analysis

---

| Type | Scope | Action |
|-----|------|-------|
| NIDS | Network | Alert |
| HIDS | Host | Alert |
| NIPS | Network | Stop |
| HIPS | Host | Stop |
| NBA | Network | Stop anomalies, needs baselining |

---

Snort can run as either: it detects when watching a copy of the traffic and can prevent when placed inline. Behaviour analysis learns normal traffic first, which is why a poisoned training period would teach it the wrong normal.

---

### Q1: Which stops threats on a local machine?

`HIPS`

> [!NOTE]
> **Explanation:**  
> Host prevention.

---

### Q2: Which detects threats on a local network?

`NIDS`

> [!NOTE]
> **Explanation:**  
> Network detection.

---

### Q3: Which detects threats on a local machine?

`HIDS`

> [!NOTE]
> **Explanation:**  
> Host detection.

---

### Q4: Which stops threats on a local network?

`NIPS`

> [!NOTE]
> **Explanation:**  
> Network prevention.

---

### Q5: Which works by detecting anomalies?

`NBA`

> [!NOTE]
> **Explanation:**  
> Network Behaviour Analysis.

---

### Q6: According to the official description, what kind of NIPS is Snort?

`full-blown`

> [!NOTE]
> **Explanation:**  
> Wording from the official description.

---

### Q7: What is the NBA training period called?

`baselining`

> [!NOTE]
> **Explanation:**  
> Learning what normal looks like.

---

### Insight

> [!TIP]
> Blocking raises the cost of a false positive

---

### Common Struggles

> [!WARNING]
> - Mixing up the host and network versions

---

## Task 4: First Interaction

**Room Objective:**  
Check the install and configuration.

---

### Key Learning

- Check version and **test the configuration** before using it
- `-V` shows the build
- `-T` validates configuration and rules

---

```bash
snort -V
sudo snort -c /etc/snort/snort.conf -T
```

---

`-T` loads everything and reports errors and the number of rules without processing traffic.

---

### Q1: What is the build number?

`149`

> [!NOTE]
> **Explanation:**  
> From `snort -V`.

---

### Q2: Rules loaded with snort.conf?

`4151`

> [!NOTE]
> **Explanation:**  
> From the test output.

---

### Q3: Rules loaded with snortv2.conf?

`1`

> [!NOTE]
> **Explanation:**  
> From the test output.

---

### Insight

> [!TIP]
> Test mode is the cheapest way to catch a mistake

---

### Common Struggles

> [!WARNING]
> - Editing rules and running without testing

---

## Tasks 5-6: Sniffer and Logger Modes

**Room Objective:**  
View and save traffic.

---

### Key Learning

- Sniffer shows packets, logger saves them
- Logs written by root need the right permissions to read

---

| Flag | Purpose |
|-----|--------|
| `-v` `-d` `-e` `-X` | Verbose, payload, link headers, full hex |
| `-i` | Interface |
| `-l` | Log directory |
| `-K ASCII` | Readable logs |
| `-r` | Read a log |
| `-n` | Number of packets |

Logs created with sudo belong to root.

---

```bash
sudo snort -v -i eth0
sudo snort -dev -K ASCII -l .
snort -r snort.log.<id> 'tcp port 80'
```

Binary logs can be read back with `-r` and narrowed with a BPF filter.

---

### Q1: Source port used to connect to port 53 (folder 145.254.160.237)?

`3009`

> [!NOTE]
> **Explanation:**  
> From the ASCII logs.

---

### Q2: IP ID of the 10th packet?

`49313`

> [!NOTE]
> **Explanation:**  
`snort -r snort.log.1640048004 -n 10`.

---

### Q3: Referer of the 4th packet?

`http://www.ethereal.com/development.html`

> [!NOTE]
> **Explanation:**  
> In the payload.

---

### Q4: Ack number of the 8th packet?

`0x38AFFFF3`

> [!NOTE]
> **Explanation:**  
> TCP header.

---

### Q5: Number of TCP port 80 packets?

`41`

> [!NOTE]
> **Explanation:**  
> Read with a port filter.

---

### Insight

> [!TIP]
> A saved log can be re-read many ways

---

### Common Struggles

> [!WARNING]
> - Not noticing log file ownership

---

## Task 7: IDS/IPS Mode

**Room Objective:**  
Alert on live traffic.

---

### Key Learning

- IDS mode applies rules and writes alerts
- `-A` chooses how much is shown

---

| Flag | Purpose |
|-----|--------|
| `-c` | Configuration |
| `-T` | Test |
| `-N` | No logging |
| `-D` | Background |
| `-A` | full, fast, console, cmg, none |

```text
alert icmp any any <> any any (msg: "ICMP Packet Found"; sid: 100001; rev:1;)
```

---

| Option | Output |
|-------|--------|
| `-A console` | Fast alerts on screen |
| `-A cmg` | Header with payload |
| `-A fast` | One line per alert to file |
| `-A full` | Detailed alerts to file |

---

### Q1: How many HTTP GET methods were detected?

`2`

> [!NOTE]
> **Explanation:**  
> From the exit summary.

---

### Insight

> [!TIP]
> Pick the output to match whether a person is watching

---

### Common Struggles

> [!WARNING]
> - Forgetting `-c` and getting no alerts

---

## Task 8: PCAP Investigation

**Room Objective:**  
Run rules over captures.

---

### Key Learning

- `-r` or `--pcap-list` replays captures through the rules
- Different configurations give different counts

---

```bash
sudo snort -c /etc/snort/snort.conf -A full -l . -r mx-1.pcap
sudo snort -c /etc/snort/snort.conf -A full -l . --pcap-list="mx-2.pcap mx-3.pcap"
```

---

The summary at the end reports alerts and protocol statistics. Comparing `snort.conf` and `snortv2.conf` on the same file shows how much the rule set decides what gets seen.

---

### Q1: Alerts for mx-1 with snort.conf?

`170`

> [!NOTE]
> **Explanation:**  
> Summary.

---

### Q2: TCP segments queued?

`18`

> [!NOTE]
> **Explanation:**  
> Summary.

---

### Q3: HTTP response headers extracted?

`3`

> [!NOTE]
> **Explanation:**  
> Summary.

---

### Q4: Alerts for mx-1 with snortv2.conf?

`68`

> [!NOTE]
> **Explanation:**  
> Different rules, different count.

---

### Q5: Alerts for mx-2?

`340`

> [!NOTE]
> **Explanation:**  
> Summary.

---

### Q6: TCP packets detected?

`82`

> [!NOTE]
> **Explanation:**  
> Summary.

---

### Q7: Alerts for mx-2 and mx-3 together?

`1020`

> [!NOTE]
> **Explanation:**  
> Summary.

---

### Insight

> [!TIP]
> No alerts may only mean no matching rule

---

### Common Struggles

> [!WARNING]
> - Reading counts from the wrong run

---

## Task 9: Rule Structure

**Room Objective:**  
Write rules against `task9.pcap`.

---

### Key Learning

- Actions: alert, log, drop, reject
- Options filter on flags, content and more

---

| Action | Effect |
|-------|-------|
| alert | Alert and log |
| log | Log |
| drop | Block and log |
| reject | Block, log, end session |

Snort 2 protocols: IP, TCP, UDP, ICMP.

---

```text
alert tcp any any <> any any (msg:"SYN"; flags:S; sid:1000001; rev:1;)
alert tcp any any <> any any (msg:"PSH ACK"; flags:PA; sid:1000002; rev:1;)
alert ip any any <> any any (msg:"Same IP"; sameip; sid:1000003; rev:1;)
```

---

### Q1: Request name of the detected packet?

`TIMESTAMP REQUEST`

> [!NOTE]
> **Explanation:**  
> Shown in the alert.

---

### Q2: Packets with the SYN flag?

`1`

> [!NOTE]
> **Explanation:**  
> Flag rule.

---

### Q3: Packets with PSH-ACK flags?

`216`

> [!NOTE]
> **Explanation:**  
> Flag rule.

---

### Q4: Packets with the same source and destination IP?

`7`

> [!NOTE]
> **Explanation:**  
`sameip` option.

---

### Q5: Which option must change after modifying a rule?

`rev`

> [!NOTE]
> **Explanation:**  
> Tracks revisions.

---

### Insight

> [!TIP]
> Small rules that do one thing are easy to trust

---

### Common Struggles

> [!WARNING]
> - Using the wrong direction operator

---

## Tasks 10-11: Operation Logic and Conclusion

### Key Learning

- Decoder, pre-processors, detection engine, logging, outputs
- Rule sets come from community and vendor sources
- Back up configuration before editing

---

Components: packet decoder, pre-processors, detection engine, logging and alerting, outputs. Rule sets: community, registered, subscriber.

- Add rule options one step at a time
- Back up configuration
- Comment out rather than delete
- Test before production

---

### Insight

> [!TIP]
> Knowing the pipeline tells me where a problem can sit

---

### Common Struggles

> [!WARNING]
> - Changing configuration without a backup

---

# Tools / Technologies Introduced

- Snort 2

---

# Snort Cheat Sheet

```bash
snort -V
sudo snort -c /etc/snort/snort.conf -T
sudo snort -v -i eth0
sudo snort -dev -l .
sudo snort -c local.rules -A full -l . -r file.pcap
```

---

# Reflection

Flags are easier to remember once grouped by mode.

> **Sniff → Log → Detect → Prevent**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Replaying PCAPs shows what a new rule would have caught
> - Rule changes should be tracked
