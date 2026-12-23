<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-11-security-solutions-03-ids-fundamentals.svg" alt="IDS Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: IDS Fundamentals

**Path:** Security Solutions  
**Module Type:** Concept + Practical (Detection / Network Security)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/idsfundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/1773417036283-idsfundamentals.png" width="110" alt="IDS Fundamentals room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/idsfundamentals"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **Intrusion Detection Systems (IDS)**, a key defensive security solution used to detect malicious activity inside a network.

It covers:
- IDS purpose and limitations  
- Types of IDS (HIDS vs NIDS)  
- Detection methods (Signature vs Anomaly)  
- Snort IDS (rules + modes)  
- Real-world traffic analysis (PCAP)  

> IDS = **Detection only (NOT prevention)**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | IDS basics | ✔ |
| 2 | Types | IDS classifications | ✔ |
| 3 | Snort | IDS example | ✔ |
| 4 | Usage | Rules & commands | ✔ |
| 5 | Lab | PCAP investigation | ✔ |

---

# Key Concepts Covered

- IDS vs Firewall  
- HIDS vs NIDS  
- Signature vs anomaly detection  
- Snort rule structure  
- PCAP analysis  
- Detection logic  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Traffic")
    n1("Sensor")
    n2("Signature match")
    n3("Alert")
    n4("Anomaly from baseline")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n1 --> n4
    n4 --> n3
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
    class n4 c3
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((IDS Fundamentals))
    Introduction
      IDS basics
    Types
      IDS classifications
    Snort
      IDS example
    Usage
      Rules & commands
    Lab
      PCAP investigation
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: What Is an IDS

**Room Objective:**  
Understand the role of IDS.

---

### Q1: Can IDS prevent threats?

`Nay`

> [!NOTE]
> **Explanation:**  
> IDS only detects and alerts — it does not block attacks.

---

### Key Learning

- Firewall = prevention  
- IDS = detection  

---

### Insight

> [!TIP]
> Firewall stops threats, IDS finds what slipped through

---

### Common Struggles

> [!WARNING]
> - Confusing IDS with IPS  
> - Expecting IDS to block traffic  

---

## Task 2: Types of IDS

**Room Objective:**  
Understand IDS classifications.

---

### Q1: Detects across network?

`Network Intrusion Detection System`

> [!NOTE]
> **Explanation:**  
> Monitors entire network traffic.

---

### Q2: Uses both detection methods?

`Hybrid IDS`

> [!NOTE]
> **Explanation:**  
> Combines signature + anomaly detection.

---

### Deployment Types

| Type | Description |
|------|------------|
| HIDS | Host-level monitoring |
| NIDS | Network-wide monitoring |

---

### Detection Types

| Type | Description |
|------|------------|
| Signature-Based | Known attack patterns |
| Anomaly-Based | Deviations from baseline |
| Hybrid | Combination |

---

### Key Learning

- Signature = fast but limited  
- Anomaly = detects unknown but noisy  
- Hybrid = balanced approach  

---

### Insight

> [!TIP]
> Detection = trade-off between accuracy and coverage

---

### Common Struggles

> [!WARNING]
> - Not understanding false positives  
> - Ignoring baseline behavior  

---

## Task 3: IDS Example — Snort

**Room Objective:**  
Understand Snort functionality.

---

### Q1: Mode for PCAP logging?

`Packet Logging Mode`

> [!NOTE]
> **Explanation:**  
> Stores traffic for later analysis.

---

### Q2: Primary mode?

`Network Intrusion Detection System Mode`

> [!NOTE]
> **Explanation:**  
> Real-time detection mode.

---

### Snort Modes

| Mode | Purpose |
|------|--------|
| Sniffer | View traffic |
| Logging | Save traffic |
| NIDS | Detect attacks |

---

### Key Learning

- Snort uses:
  - Rules  
  - Signatures  

---

### Insight

> [!TIP]
> Snort = rule-based detection engine

---

### Common Struggles

> [!WARNING]
> - Using wrong mode  
> - Not understanding rule files  

---

## Task 4: Snort Usage

**Room Objective:**  
Understand rule creation and execution.

---

### Q1: Main Snort directory?

`/etc/snort`

> [!NOTE]
> **Explanation:**  
> Stores configs and rules.

---

### Q2: Field for revision?

`rev`

> [!NOTE]
> **Explanation:**  
> Tracks rule version.

---

### Q3: Protocol in sample rule?

`icmp`

> [!NOTE]
> **Explanation:**  
> Used for ping detection.

---

### Q4: Custom rule file?

`local.rules`

> [!NOTE]
> **Explanation:**  
> Used for user-defined rules.

---

### Rule Structure

```

action protocol src_ip src_port -> dest_ip dest_port (options)

````

---

### Example Rule

```bash
alert icmp any any -> 127.0.0.1 any (msg:"Ping Detected"; sid:10001; rev:1;)
````

---

### Rule Components

| Component   | Description   |
| ----------- | ------------- |
| Action      | alert/log     |
| Protocol    | TCP/UDP/ICMP  |
| Source      | IP/port       |
| Destination | IP/port       |
| msg         | Alert message |
| sid         | Unique ID     |
| rev         | Revision      |

---

### Run Snort

```bash
sudo snort -q -l /var/log/snort -i lo -A console -c /etc/snort/snort.conf
```

---

### Run on PCAP

```bash
sudo snort -q -l /var/log/snort -r file.pcap -A console -c /etc/snort/snort.conf
```

---

### Insight

> [!TIP]
> Rules = detection logic (like SIEM queries)

---

### Common Struggles

> [!WARNING]
> * Incorrect rule syntax
> * Not understanding fields
> * Ignoring rule tuning

---

## Task 5: Practical Lab

**Room Objective:**
Analyze PCAP traffic.

---

### Q1: SSH attacker IP?

`10.11.90.211`

> [!NOTE]
> **Explanation:**
> Source of malicious SSH attempt.

---

### Q2: Other detected activity?

`Ping Detected`

> [!NOTE]
> **Explanation:**
> ICMP traffic triggered rule.

---

### Q3: SID for SSH rule?

`1000002`

> [!NOTE]
> **Explanation:**
> Unique identifier for detection rule.

---

### Key Learning

* IDS can analyze:

  * Real-time traffic
  * Historical PCAP

---

### Insight

> [!TIP]
> PCAP = goldmine for DFIR investigations

---

### Common Struggles

> [!WARNING]
> * Not correlating alerts
> * Ignoring multiple detections

---

# Tools / Technologies Introduced

* Snort IDS
* PCAP files
* Network interfaces

---

# IDS Workflow Cheat Sheet

1. Traffic captured
2. Rules applied
3. Pattern match
4. Alert generated
5. Analyst investigates

---

# Reflection

This module is **critical for SOC + DFIR path**.

You now understand:

* How detection works
* How alerts are generated
* How network traffic is analyzed

---

### From a SOC / DFIR POV

> [!IMPORTANT]
> * IDS alerts = early warning signals
> * PCAP = evidence
> * Rules = detection logic
