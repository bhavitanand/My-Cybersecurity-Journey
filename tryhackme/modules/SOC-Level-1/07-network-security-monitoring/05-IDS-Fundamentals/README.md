# TryHackMe Room: IDS Fundamentals

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Detection / Network Security)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room introduces **Intrusion Detection Systems** and Snort.

It covers:

- IDS vs firewall
- Deployment and detection types
- Snort modes and rules
- PCAP analysis

> IDS = **detects and alerts, does not block**

My earlier notes on this topic are under [Cyber Security 101](../../../Cyber-Security-101/11-security-solutions/03-IDS-Fundamentals).

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | What Is an IDS | Purpose | ✔ |
| 2 | Types of IDS | Classification | ✔ |
| 3 | Snort | Modes | ✔ |
| 4 | Snort Usage | Rules | ✔ |
| 5 | Practical Lab | PCAP | ✔ |

---

# Key Concepts Covered

- HIDS and NIDS
- Signature, anomaly and hybrid detection
- Snort rule fields

---

# Room Notes & Task Breakdown

---

## Task 1: What Is an IDS

**Room Objective:**  
See why a firewall is not enough.

---

If a firewall is the gatekeeper, an IDS is the camera inside.

---

### Q1: Can an IDS prevent a threat after detecting it? (Yea/Nay)

`Nay`

**Explanation:**  
It only notifies.

---

## Task 2: Types of IDS

**Room Objective:**  
Classify by placement and method.

---

| Deployment | Scope |
|-----------|------|
| HIDS | One host, detailed, harder to manage |
| NIDS | Whole network, central view |

| Detection | Strength | Weakness |
|----------|---------|---------|
| Signature | Known attacks | Misses zero-days |
| Anomaly | Can catch unknown | False positives |
| Hybrid | Both | |

---

### Q1: Which IDS detects threats across the network?

`Network Intrusion Detection System`

**Explanation:**  
It monitors all hosts' traffic.

---

### Q2: Which IDS uses both detection methods?

`Hybrid IDS`

**Explanation:**  
Signature plus anomaly.

---

## Task 3: Snort

**Room Objective:**  
Know the modes.

---

| Mode | Use |
|-----|----|
| Packet sniffer | Show packets |
| Packet logging | Save PCAP |
| NIDS | Alert on rules (primary) |

---

### Q1: Which mode logs traffic to PCAP?

`Packet Logging Mode`

**Explanation:**  
Stored for later analysis.

---

### Q2: What is Snort's primary mode?

`Network Intrusion Detection System Mode`

**Explanation:**  
Rule based detection.

---

## Task 4: Snort Usage

**Room Objective:**  
Read and write a rule.

---

```text
action protocol src_ip src_port -> dst_ip dst_port (msg:"..."; sid:N; rev:N;)
```

Capturing the whole network needs promiscuous mode. Custom rules go in `local.rules`.

---

### Q1: Where are Snort's files?

`/etc/snort`

**Explanation:**  
Location on the lab machine; Snort 3 installs can differ.

---

### Q2: Which field is the rule's revision number?

`rev`

**Explanation:**  
Increase it when a rule changes.

---

### Q3: Which protocol is in the sample rule?

`icmp`

**Explanation:**  
It detects pings.

---

### Q4: Which file holds custom rules?

`local.rules`

**Explanation:**  
For user defined rules.

---

## Task 5: Practical Lab

**Room Objective:**  
Run Snort on `Intro_to_IDS.pcap`.

---

### Q1: Which IP tried to connect over SSH?

`10.11.90.211`

**Explanation:**  
Source in the SSH alert.

---

### Q2: What other rule message appears?

`Ping Detected`

**Explanation:**  
ICMP rule triggered.

---

### Q3: What is the SID of the SSH rule?

`1000002`

**Explanation:**  
Shown in the alert.

---

### Common Struggles

- Expecting the IDS to block
- Small syntax errors in rules

---

# Tools / Technologies Introduced

- Snort

---

# IDS Cheat Sheet

1. Place the sensor where traffic passes
2. Enable relevant rules
3. Add custom rules
4. Tune false positives

---

# Reflection

Writing a rule makes clear what an alert really means.

> **Traffic → Rule → Alert → Analyst**

### From a SOC / DFIR POV

- PCAPs can be re-run with new rules during an investigation
