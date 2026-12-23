<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-07-network-security-monitoring-01-network-security-essentials.svg" alt="Network Security Essentials banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Network Security Essentials

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Perimeter Monitoring)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/networksecurityessentials"><img src="https://cdn-images.tryhackme.com/room-icons/5e8dd9a4a45e18443162feab-1758766484482" width="110" alt="Network Security Essentials room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/networksecurityessentials"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room looks at a network from a defender's side: its components, visibility, the **perimeter** and how to investigate perimeter logs.

It covers:

- Network building blocks
- Host and network logs
- Perimeter components
- Firewall, WAF and VPN log analysis
- A full breach investigation

> The perimeter is often **where the first signs appear**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Lab Connection | Setup | ✔ |
| 3 | A Network: Overview | Components | ✔ |
| 4 | Network Visibility | Log types | ✔ |
| 5 | Network Perimeter | Boundary | ✔ |
| 6 | Monitoring and Protecting | Scenarios | ✔ |
| 7 | Investigating the Breach | Log investigation | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Endpoints, servers, Active Directory, routers, firewalls
- DMZ and VPN gateways
- Scanning, brute force and beaconing patterns
- Lateral movement and exfiltration in logs

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Internet")
    n1("VPN and DMZ")
    n2("Firewall")
    n3("Internal network")
    n4("Servers and Active Directory")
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
  root((Network Security Essentials))
    Introduction
      Room goals
    Lab Connection
      Setup
    A Network Overview
      Components
    Network Visibility
      Log types
    Network Perimeter
      Boundary
    Monitoring and Protecting
      Scenarios
    Investigating the Breach
      Log investigation
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 3: A Network: Overview

**Room Objective:**  
Know the assets and why attackers want them.

---

### Key Learning

- A network joins users, servers, devices and data
- Attackers want access, data or disruption

---

| Component | Why it matters |
|----------|---------------|
| Workstations | Common entry point through phishing |
| File and database servers | Hold the data; ransomware and theft targets |
| Web, email, VPN servers | Exposed, constantly scanned |
| Active Directory | Controls all accounts |
| Routers and switches | Compromise allows interception |
| Firewalls | Control and log traffic in and out |

---

Knowing what the assets are comes first, because the same traffic means different things depending on where it is going. A scan against a public web server is routine noise, the same scan against a database server from inside is not.

---

### Insight

> [!TIP]
> I cannot judge traffic without knowing what it is talking to

---

### Common Struggles

> [!WARNING]
> - Monitoring everything with equal priority

---

## Task 4: Network Visibility

**Room Objective:**  
Understand the two log families.

---

### Key Learning

- **Host** logs describe a machine, **network** logs describe traffic
- Each fills gaps in the other

---

| Host-centric | Network-centric |
|-------------|----------------|
| OS, application and security tool logs | Firewall, IDS/IPS, flow, proxy, VPN logs |
| What happened on the machine | What moved between machines |

---

### Insight

> [!TIP]
> Host logs show inside the room, network logs show who came and went

---

| Source | Examples | Answers |
|-------|----------|--------|
| Host | OS, application and security logs | What ran and who logged in |
| Network | Firewall, IDS, VPN, proxy, WAF, flow | Who connected to whom |

---

### Common Struggles

> [!WARNING]
> - Relying on only one family

---

## Task 5: Network Perimeter

**Room Objective:**  
Understand the boundary between trusted and untrusted networks.

---

### Key Learning

- The **perimeter** separates trusted from untrusted
- Firewalls, VPN gateways, WAFs and IDS sit there

---

Components: firewalls, routers/gateways, a **DMZ** for public servers, VPN gateways. A weak perimeter allows exposed RDP, SMB or databases, scanning, brute force and exfiltration.

---

Perimeter devices see everything crossing the boundary, so they record reconnaissance and initial access attempts. Cloud services and remote work have made the boundary less clear, which is why identity and endpoint logs matter too.

---

### Insight

> [!TIP]
> The perimeter log is often where an incident is first visible

---

### Common Struggles

> [!WARNING]
> - Assuming anything inside is safe

---

## Task 6: Monitoring and Protecting

**Room Objective:**  
Recognise attacks in logs under `Perimeter_logs/task6/`.

---

### Key Learning

- Firewall: port scans. WAF: web attacks. VPN: brute force
- Count by source to find the actor

---

| Pattern | Meaning |
|--------|--------|
| One source, many ports or hosts | Scanning |
| One source, one service, many failures | Brute force |
| Perfectly regular intervals | Beaconing |

---

```bash
grep -i "block\|deny" <log> | awk '{print $<src field>}' | sort | uniq -c | sort -nr
grep -ic "fail" <vpn log>
```

Field positions differ between files, so look at a few lines first. These are ways to do the counting, not a record of the commands I used.

---

### Q1: Which IP is performing the port scan?

`203.0.113.10`

> [!NOTE]
> **Explanation:**  
> It was blocked on many ports of one host in seconds.

---

### Q2: Which source IP is responsible for all blocked web attacks?

`198.51.100.12`

> [!NOTE]
> **Explanation:**  
> Filtering WAF logs on BLOCK points to it.

---

### Q3: How many VPN brute-force attempts failed?

`90`

> [!NOTE]
> **Explanation:**  
> Count of failed authentications.

---

### Q4: Which IP was brute forcing the VPN gateway?

`45.137.22.13`

> [!NOTE]
> **Explanation:**  
> The source behind the failures.

---

### Insight

> [!TIP]
> Blocked is good news, but it still shows who is trying

---

### Common Struggles

> [!WARNING]
> - Ignoring denied traffic entirely

---

## Task 7: Investigating the Breach

**Room Objective:**  
Follow one month of Initech Corp logs through the attack.

---

### Key Learning

- Follow one actor across log types: recon, VPN login, internal movement, C2, exfiltration
- The assigned VPN address links outside activity to inside activity

---

### Assets

| IP | Host | Criticality |
|----|------|------------|
| 10.0.0.20 | FINANCE-SRV1 | High |
| 10.0.0.50 | VPN-GW | Critical |
| 10.0.0.51 | APP-WEB-01 | High |
| 10.0.0.60 | WORKSTATION-60 | Medium |
| 10.0.1.10 | DMZ-WEB | Medium |

### Commands

```bash
cat firewall.log | grep "BLOCK" | cut -d' ' -f5 | cut -d: -f1 | sort -nr | uniq -c
cat vpn_auth.log | grep FAIL | cut -d' ' -f3 | sort -nr | uniq -c
cat ids_alerts.log | grep C2 | head
```

Splunk alternative: `index="network_logs"`.

---

| Stage | Where it shows |
|------|---------------|
| Reconnaissance | Firewall |
| Access | VPN |
| Lateral movement | Internal firewall, port 445 |
| Command and control | Repeated outbound connections |
| Exfiltration | Outbound transfer logs |

Once the login succeeds, the external IP stops appearing and the **internal VPN address** takes over, so the search has to follow it.

---

### Q1: Which external IP performed the most reconnaissance?

`203.0.113.45`

> [!NOTE]
> **Explanation:**  
> Most blocked probes in the firewall log.

---

### Q2: Which internal host was targeted by scans?

`10.0.0.20`

> [!NOTE]
> **Explanation:**  
> The finance server.

---

### Q3: Which username was targeted in VPN logs?

`svc_backup`

> [!NOTE]
> **Explanation:**  
> Repeated failures then success.

---

### Q4: What internal IP was assigned after the successful login?

`10.8.0.23`

> [!NOTE]
> **Explanation:**  
> The attacker's VPN address.

---

### Q5: Which port was used for lateral SMB attempts?

`445`

> [!NOTE]
> **Explanation:**  
> The SMB port.

---

### Q6: Which host beaconed to the C2?

`10.0.0.60`

> [!NOTE]
> **Explanation:**  
> Seen in C2 beaconing alerts.

---

### Q7: Which IP was associated with C2?

`198.51.100.77`

> [!NOTE]
> **Explanation:**  
> Destination of the beacons.

---

### Q8: Which host showed exfiltration attempts?

`10.0.0.51`

> [!NOTE]
> **Explanation:**  
> Large outbound uploads from it.

---

### Insight

> [!TIP]
> The pivot point is the address the VPN handed out

---

### Common Struggles

> [!WARNING]
> - Continuing to search for the external IP after it has logged in

---

# Tools / Technologies Introduced

- grep, cut, sort, uniq
- Splunk
- Firewall, IDS/WAF and VPN logs

---

# Perimeter Triage Cheat Sheet

1. Top blocked sources
2. Did any request from them get allowed?
3. VPN failures then success
4. Activity from the assigned IP
5. C2 and upload alerts

---

# Reflection

A good example of why one alert is rarely the whole incident.

> **Probe → Access → Move → Call home → Steal**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Pivot on one indicator across every log source
> - Service accounts need strong authentication
