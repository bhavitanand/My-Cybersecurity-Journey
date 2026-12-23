<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-07-network-security-monitoring-05-ids-fundamentals.svg" alt="IDS Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: IDS Fundamentals

**Path:** SOC Level 1  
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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("HIDS on host")
    n1("Signature or anomaly match")
    n2("NIDS on wire")
    n3("Alert")
    n0 --> n1
    n2 --> n1
    n1 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c0
    class n3 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((IDS Fundamentals))
    What Is an IDS
      Purpose
    Types of IDS
      Classification
    Snort
      Modes
    Snort Usage
      Rules
    Practical Lab
      PCAP
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: What Is an IDS

**Room Objective:**  
See why a firewall is not enough.

---

### Key Learning

- A firewall controls what passes, an **IDS** watches what got through
- It detects and alerts but does not block

---

If a firewall is the gatekeeper, an IDS is the camera inside.

---

A permitted connection can still be malicious. The IDS inspects traffic or host activity after the firewall decision and raises an alert for an analyst.

---

### Q1: Can an IDS prevent a threat after detecting it? (Yea/Nay)

`Nay`

> [!NOTE]
> **Explanation:**  
> It only notifies.

---

### Insight

> [!TIP]
> Allowed is not the same as safe

---

### Common Struggles

> [!WARNING]
> - Expecting the IDS to block

---

## Task 2: Types of IDS

**Room Objective:**  
Classify by placement and method.

---

### Key Learning

- By placement: **HIDS** and **NIDS**
- By method: signature, anomaly, hybrid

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

Signature detection is precise for what it knows and blind to what it does not. Anomaly detection needs a baseline and tuning, because anything new looks unusual.

---

### Q1: Which IDS detects threats across the network?

`Network Intrusion Detection System`

> [!NOTE]
> **Explanation:**  
> It monitors all hosts' traffic.

---

### Q2: Which IDS uses both detection methods?

`Hybrid IDS`

> [!NOTE]
> **Explanation:**  
> Signature plus anomaly.

---

### Insight

> [!TIP]
> Hybrid exists because each method covers the other's weakness

---

### Common Struggles

> [!WARNING]
> - Confusing placement types with detection types

---

## Task 3: Snort

**Room Objective:**  
Know the modes.

---

### Key Learning

- Snort: sniffer, logger and **NIDS** modes
- Sniffer shows, logger saves
- NIDS mode applies rules and alerts

---

| Mode | Use |
|-----|----|
| Packet sniffer | Show packets |
| Packet logging | Save PCAP |
| NIDS | Alert on rules (primary) |

---

Sniffer mode is for looking, logger mode for keeping evidence and NIDS mode for applying rules, live or against a capture.

---

### Q1: Which mode logs traffic to PCAP?

`Packet Logging Mode`

> [!NOTE]
> **Explanation:**  
> Stored for later analysis.

---

### Q2: What is Snort's primary mode?

`Network Intrusion Detection System Mode`

> [!NOTE]
> **Explanation:**  
> Rule based detection.

---

### Insight

> [!TIP]
> The same engine serves monitoring and forensics

---

### Common Struggles

> [!WARNING]
> - Running a mode without the options it needs

---

## Task 4: Snort Usage

**Room Objective:**  
Read and write a rule.

---

### Key Learning

- Rule = header plus options
- `sid` identifies, `rev` versions
- Custom rules go in `local.rules`

---

```text
action protocol src_ip src_port -> dst_ip dst_port (msg:"..."; sid:N; rev:N;)
```

Capturing the whole network needs promiscuous mode. Custom rules go in `local.rules`.

---

```text
alert icmp any any -> 192.168.1.0/24 any (msg:"Ping Detected"; sid:1000001; rev:1;)
```

| Part | Meaning |
|-----|---------|
| `alert` | Action |
| `icmp` | Protocol |
| `any any -> ...` | Source and destination with ports |
| `msg` | Text shown in the alert |
| `sid`, `rev` | Rule ID and revision |

---

### Q1: Where are Snort's files?

`/etc/snort`

> [!NOTE]
> **Explanation:**  
> Location on the lab machine; Snort 3 installs can differ.

---

### Q2: Which field is the rule's revision number?

`rev`

> [!NOTE]
> **Explanation:**  
> Increase it when a rule changes.

---

### Q3: Which protocol is in the sample rule?

`icmp`

> [!NOTE]
> **Explanation:**  
> It detects pings.

---

### Q4: Which file holds custom rules?

`local.rules`

> [!NOTE]
> **Explanation:**  
> For user defined rules.

---

### Insight

> [!TIP]
> Writing a rule shows exactly what the sensor can and cannot see

---

### Common Struggles

> [!WARNING]
> - Small syntax errors in rules
> - Reusing a SID

---

## Task 5: Practical Lab

**Room Objective:**  
Run Snort on `Intro_to_IDS.pcap`.

---

### Key Learning

- Rules can be run against a saved capture
- Alerts show message, SID and addresses
- Custom rules go in `local.rules`

---

```bash
sudo snort -q -l /var/log/snort -r Intro_to_IDS.pcap -A console -c /etc/snort/snort.conf
```

Console alerts show the message, SID and the source and destination for each match.

---

### Q1: Which IP tried to connect over SSH?

`10.11.90.211`

> [!NOTE]
> **Explanation:**  
> Source in the SSH alert.

---

### Q2: What other rule message appears?

`Ping Detected`

> [!NOTE]
> **Explanation:**  
> ICMP rule triggered.

---

### Q3: What is the SID of the SSH rule?

`1000002`

> [!NOTE]
> **Explanation:**  
> Shown in the alert.

---

### Insight

> [!TIP]
> The alert line already holds most of the answer

---

### Common Struggles

> [!WARNING]
> - Reading the destination when the question asks for the source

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

> [!IMPORTANT]
> - PCAPs can be re-run with new rules during an investigation
