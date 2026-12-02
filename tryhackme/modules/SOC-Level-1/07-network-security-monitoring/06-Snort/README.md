# TryHackMe Room: Snort

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (IDS/IPS Tooling)  
**Difficulty:** Intermediate  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 2: Interactive Material and VM

**Room Objective:**  
Set up `Task-Exercises` and the traffic generator.

---

```bash
sudo ./traffic-generator.sh
./.easy.sh
```

---

### Q1: What is the output of `./.easy.sh`?

`Too Easy!`

**Explanation:**  
Confirms the exercise folder works.

---

## Task 3: Introduction to IDS/IPS

**Room Objective:**  
Separate detection from prevention.

---

| Type | Scope | Action |
|-----|------|-------|
| NIDS | Network | Alert |
| HIDS | Host | Alert |
| NIPS | Network | Stop |
| HIPS | Host | Stop |
| NBA | Network | Stop anomalies, needs baselining |

---

### Q1: Which stops threats on a local machine?

`HIPS`

**Explanation:**  
Host prevention.

---

### Q2: Which detects threats on a local network?

`NIDS`

**Explanation:**  
Network detection.

---

### Q3: Which detects threats on a local machine?

`HIDS`

**Explanation:**  
Host detection.

---

### Q4: Which stops threats on a local network?

`NIPS`

**Explanation:**  
Network prevention.

---

### Q5: Which works by detecting anomalies?

`NBA`

**Explanation:**  
Network Behaviour Analysis.

---

### Q6: According to the official description, what kind of NIPS is Snort?

`full-blown`

**Explanation:**  
Wording from the official description.

---

### Q7: What is the NBA training period called?

`baselining`

**Explanation:**  
Learning what normal looks like.

---

## Task 4: First Interaction

**Room Objective:**  
Check the install and configuration.

---

```bash
snort -V
sudo snort -c /etc/snort/snort.conf -T
```

---

### Q1: What is the build number?

`149`

**Explanation:**  
From `snort -V`.

---

### Q2: Rules loaded with snort.conf?

`4151`

**Explanation:**  
From the test output.

---

### Q3: Rules loaded with snortv2.conf?

`1`

**Explanation:**  
From the test output.

---

## Tasks 5-6: Sniffer and Logger Modes

**Room Objective:**  
View and save traffic.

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

### Q1: Source port used to connect to port 53 (folder 145.254.160.237)?

`3009`

**Explanation:**  
From the ASCII logs.

---

### Q2: IP ID of the 10th packet?

`49313`

**Explanation:**  
`snort -r snort.log.1640048004 -n 10`.

---

### Q3: Referer of the 4th packet?

`http://www.ethereal.com/development.html`

**Explanation:**  
In the payload.

---

### Q4: Ack number of the 8th packet?

`0x38AFFFF3`

**Explanation:**  
TCP header.

---

### Q5: Number of TCP port 80 packets?

`41`

**Explanation:**  
Read with a port filter.

---

## Task 7: IDS/IPS Mode

**Room Objective:**  
Alert on live traffic.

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

### Q1: How many HTTP GET methods were detected?

`2`

**Explanation:**  
From the exit summary.

---

## Task 8: PCAP Investigation

**Room Objective:**  
Run rules over captures.

---

```bash
sudo snort -c /etc/snort/snort.conf -A full -l . -r mx-1.pcap
sudo snort -c /etc/snort/snort.conf -A full -l . --pcap-list="mx-2.pcap mx-3.pcap"
```

---

### Q1: Alerts for mx-1 with snort.conf?

`170`

**Explanation:**  
Summary.

---

### Q2: TCP segments queued?

`18`

**Explanation:**  
Summary.

---

### Q3: HTTP response headers extracted?

`3`

**Explanation:**  
Summary.

---

### Q4: Alerts for mx-1 with snortv2.conf?

`68`

**Explanation:**  
Different rules, different count.

---

### Q5: Alerts for mx-2?

`340`

**Explanation:**  
Summary.

---

### Q6: TCP packets detected?

`82`

**Explanation:**  
Summary.

---

### Q7: Alerts for mx-2 and mx-3 together?

`1020`

**Explanation:**  
Summary.

---

## Task 9: Rule Structure

**Room Objective:**  
Write rules against `task9.pcap`.

---

| Action | Effect |
|-------|-------|
| alert | Alert and log |
| log | Log |
| drop | Block and log |
| reject | Block, log, end session |

Snort 2 protocols: IP, TCP, UDP, ICMP.

---

### Q1: Request name of the detected packet?

`TIMESTAMP REQUEST`

**Explanation:**  
Shown in the alert.

---

### Q2: Packets with the SYN flag?

`1`

**Explanation:**  
Flag rule.

---

### Q3: Packets with PSH-ACK flags?

`216`

**Explanation:**  
Flag rule.

---

### Q4: Packets with the same source and destination IP?

`7`

**Explanation:**  
`sameip` option.

---

### Q5: Which option must change after modifying a rule?

`rev`

**Explanation:**  
Tracks revisions.

---

## Tasks 10-11: Operation Logic and Conclusion

Components: packet decoder, pre-processors, detection engine, logging and alerting, outputs. Rule sets: community, registered, subscriber.

- Add rule options one step at a time
- Back up configuration
- Comment out rather than delete
- Test before production

---

### Common Struggles

- Forgetting `-c` and getting no alerts
- Not noticing log file ownership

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

- Replaying PCAPs shows what a new rule would have caught
- Rule changes should be tracked
