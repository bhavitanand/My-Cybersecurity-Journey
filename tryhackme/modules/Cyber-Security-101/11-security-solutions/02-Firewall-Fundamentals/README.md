<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-11-security-solutions-02-firewall-fundamentals.svg" alt="Firewall Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Firewall Fundamentals

**Path:** Security Solutions  
**Module Type:** Concept + Practical (Network Security)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/firewallfundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/firewallfundamentals-1785241445035.png" width="110" alt="Firewall Fundamentals room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/firewallfundamentals"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **Firewalls**, a core defensive security solution used to control network traffic.

It covers:
- Firewall purpose  
- Types of firewalls  
- Rule structure and logic  
- Windows Defender Firewall  
- Linux firewall (iptables / ufw)  

> Firewall = **Traffic Control → Allow / Deny / Forward**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Purpose | Firewall basics | ✔ |
| 2 | Types | Firewall types | ✔ |
| 3 | Rules | Rule structure | ✔ |
| 4 | Windows | Defender Firewall | ✔ |
| 5 | Linux | iptables / ufw | ✔ |

---

# Key Concepts Covered

- Packet filtering  
- OSI layer-based firewalls  
- Stateful vs stateless filtering  
- Firewall rule components  
- Traffic direction (inbound/outbound)  
- Practical firewall configuration  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Packet arrives")
    n1("Match rules in order")
    n2("Allow")
    n3("Deny")
    n4("Forward")
    n0 --> n1
    n1 --> n2
    n1 --> n3
    n1 --> n4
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
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Firewall Fundamentals))
    Purpose
      Firewall basics
    Types
      Firewall types
    Rules
      Rule structure
    Windows
      Defender Firewall
    Linux
      iptables / ufw
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Purpose of Firewall

**Room Objective:**  
Understand what a firewall does.

---

### Q1: Which solution inspects traffic?

`Firewall`

> [!NOTE]
> **Explanation:**  
> Controls incoming and outgoing network traffic based on rules.

---

### Key Learning

- Firewall acts like:
  - Security guard for network  
- Controls:
  - Incoming traffic  
  - Outgoing traffic  

---

### Insight

> [!TIP]
> Firewall = first line of defense

---

### Common Struggles

> [!WARNING]
> - Thinking firewall = antivirus  
> - Ignoring outbound traffic control  

---

## Task 2: Types of Firewalls

**Room Objective:**  
Understand different firewall types.

---

### Q1: Tracks connection state?

`stateful firewall`

> [!NOTE]
> **Explanation:**  
> Maintains session information.

---

### Q2: Uses heuristic analysis?

`next-generation firewall`

> [!NOTE]
> **Explanation:**  
> Detects advanced threats.

---

### Q3: Inspects application-level traffic?

`proxy firewall`

> [!NOTE]
> **Explanation:**  
> Works at Layer 7.

---

### Firewall Types

| Type | Characteristics |
|------|---------------|
| Stateless | Fast, no memory |
| Stateful | Tracks connections |
| Proxy | Inspects content |
| NGFW | Advanced detection |

---

### Key Learning

- Stateless = fast but limited  
- Stateful = smarter filtering  
- Proxy = deep inspection  
- NGFW = enterprise-level security  

---

### Insight

> [!TIP]
> More inspection = more security (but slower)

---

### Common Struggles

> [!WARNING]
> - Confusing stateless vs stateful  
> - Ignoring OSI layer differences  

---

## Task 3: Firewall Rules

**Room Objective:**  
Understand how rules work.

---

### Q1: Action to permit traffic?

`allow`

> [!NOTE]
> **Explanation:**  
> Permits defined traffic.

---

### Q2: Rule for outgoing traffic?

`outbound`

> [!NOTE]
> **Explanation:**  
> Applies to traffic leaving network.

---

### Rule Components

| Component | Description |
|----------|------------|
| Source | Sender IP |
| Destination | Receiver IP |
| Port | Service port |
| Protocol | TCP/UDP |
| Action | Allow / Deny / Forward |
| Direction | Inbound / Outbound |

---

### Rule Actions

| Action | Meaning |
|--------|--------|
| Allow | Permit traffic |
| Deny | Block traffic |
| Forward | Redirect traffic |

---

### Example Rule

Allow HTTP traffic:

| Action | Source | Destination | Port | Direction |
|--------|--------|------------|------|----------|
| Allow | Internal | Any | 80 | Outbound |

---

### Insight

> [!TIP]
> Misconfigured rules = security failure

---

### Common Struggles

> [!WARNING]
> - Not understanding rule priority  
> - Over-permissive configurations  

---

## Task 4: Windows Defender Firewall

**Room Objective:**  
Understand Windows firewall configuration.

---

### Key Concepts

- Built-in firewall in Windows  
- Uses:
  - Inbound rules  
  - Outbound rules  

---

### Network Profiles

| Profile | Usage |
|--------|------|
| Private | Home network |
| Public | Untrusted network |

---

### Lab Answers

---

### Q1: Rule blocking SSH?

`Core Op`

> [!NOTE]
> **Explanation:**  
> Blocks incoming SSH traffic.

---

### Q2: Rule allowing SSH?

`Infra team`

> [!NOTE]
> **Explanation:**  
> Allows SSH from specific IP.

---

### Q3: Allowed IP?

`192.168.13.7`

> [!NOTE]
> **Explanation:**  
> Whitelisted source.

---

### Key Learning

- Rules can:
  - Block all traffic  
  - Allow specific exceptions  

---

### Insight

> [!TIP]
> Default deny + allow exceptions = best practice

---

### Common Struggles

> [!WARNING]
> - Allowing too much traffic  
> - Not using profiles properly  

---

## Task 5: Linux Firewall (iptables / ufw)

**Room Objective:**  
Understand Linux firewall basics.

---

### Q1: Successor of iptables?

`nftables`

> [!NOTE]
> **Explanation:**  
> Modern firewall utility.

---

### Q2: Deny all outgoing rule?

`ufw default deny outgoing`

> [!NOTE]
> **Explanation:**  
> Blocks all outbound traffic by default.

---

### Key Tools

| Tool | Description |
|------|------------|
| Netfilter | Core framework |
| iptables | Advanced control |
| nftables | Improved version |
| ufw | Beginner-friendly |

---

### Common Commands

Enable firewall:

```bash
sudo ufw enable
````

Check status:

```bash
sudo ufw status
```

Deny SSH:

```bash
sudo ufw deny 22/tcp
```

Allow outgoing:

```bash
sudo ufw default allow outgoing
```

---

### Insight

> [!TIP]
> ufw = simplified iptables

---

### Common Struggles

> [!WARNING]
> * Misconfiguring default policies
> * Locking yourself out (SSH rules)

---

# Tools / Technologies Introduced

* Windows Defender Firewall
* Netfilter
* iptables
* nftables
* ufw

---

# Firewall Workflow Cheat Sheet

1. Traffic arrives
2. Firewall checks rules
3. Match found
4. Action applied:

   * Allow
   * Deny
   * Forward

---

# Reflection

This module strengthens your **network-level defensive understanding**.

You now understand:

* How traffic is controlled
* How rules are structured
* How real systems enforce security

---

### From a SOC / DFIR POV

> [!IMPORTANT]
> * Firewall logs = network evidence
> * Blocked traffic = potential attack
> * Allowed traffic = must be monitored
