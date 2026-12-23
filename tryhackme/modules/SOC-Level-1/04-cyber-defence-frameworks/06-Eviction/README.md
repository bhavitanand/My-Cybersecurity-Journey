<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-04-cyber-defence-frameworks-06-eviction.svg" alt="Eviction banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Eviction

**Path:** SOC Level 1  
**Module Type:** Practical (Threat Intelligence Challenge)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/eviction"><img src="https://cdn-images.tryhackme.com/room-icons/3876cf0f59c5cf8a0b2aca32aef074da.png" width="110" alt="Eviction room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/eviction"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Sunny, a SOC analyst at **E-corp** (rare earth metals), receives intelligence that **APT28** may target similar organisations. The task is to use the ATT&CK Navigator to find the group's TTPs and work out what to look for.

It covers:

- Reading a Navigator layer
- Following techniques across the attack lifecycle
- Turning intelligence into hunting points

> Know the adversary's moves **before looking for them**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Understand the adversary | APT28 techniques | ✔ |

---

# Key Concepts Covered

- ATT&CK Navigator layers
- APT group profiling
- Persistence, evasion, lateral movement, exfiltration techniques

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Threat intel on group")
    n1("Navigator layer")
    n2("Likely techniques")
    n3("Check our detections")
    n4("Close gaps")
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

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Understand the Adversary

**Room Objective:**  
Map APT28 behaviour stage by stage.

---

### Key Learning

- Use an **ATT&CK Navigator layer** to predict APT28's moves
- Work stage by stage, from reconnaissance to exfiltration
- Each highlighted technique becomes something to hunt

---

The scenario follows Sunny, an analyst at an organisation that APT28 is reported to target. Instead of waiting for alerts, the highlighted layer tells the defender where to look.

| Stage | What to watch from the answers below |
|------|--------------------------------------|
| Initial access | Spearphishing links, compromised email accounts |
| Execution | User opened files and links, PowerShell and cmd |
| Persistence | Registry run keys |
| Evasion | Rundll32 proxy execution |
| Discovery | Network sniffing |
| Movement | SMB and admin shares |
| Collection | SharePoint |
| C2 and exfiltration | External and multi-hop proxies |

---

### Q1: Which technique is used for both reconnaissance and initial access?

`Spearphishing link`

> [!NOTE]
> **Explanation:**  
> It appears under both tactics in the layer.

---

### Q2: Which accounts might be compromised while developing resources?

`Email accounts`

> [!NOTE]
> **Explanation:**  
> Highlighted under Resource Development.

---

### Q3: Which two user execution techniques should Sunny look for?

`Malicious file and malicious link`

> [!NOTE]
> **Explanation:**  
> Both rely on the user acting.

---

### Q4: Which scripting interpreters should be searched?

`Powershell and Windows Command shell`

> [!NOTE]
> **Explanation:**  
> Highlighted under command and scripting interpreters.

---

### Q5: Which registry keys should be watched for persistence?

`Registry run keys`

> [!NOTE]
> **Explanation:**  
> Entries there start at logon.

---

### Q6: Which system binary should be checked for proxy execution?

`Rundll32`

> [!NOTE]
> **Explanation:**  
> A legitimate binary used to run malicious code.

---

### Q7: tcpdump on a host suggests which discovery technique?

`Network sniffing`

> [!NOTE]
> **Explanation:**  
> tcpdump captures network traffic.

---

### Q8: Which remote services should be observed for lateral movement?

`SMB/Windows Admin shares`

> [!NOTE]
> **Explanation:**  
> Highlighted under remote services.

---

### Q9: Which information repository is a likely target?

`Sharepoint`

> [!NOTE]
> **Explanation:**  
> Highlighted under data from information repositories.

---

### Q10: Which proxy types might be used for C2 and exfiltration?

`external proxy and multi-hop proxy`

> [!NOTE]
> **Explanation:**  
> They hide where the traffic really goes.

---

### Insight

> [!TIP]
> Threat intelligence turns into a hunt list when it is mapped to techniques

---

### Common Struggles

> [!WARNING]
> - Reading the layer colours without checking which tactic column I am in
> - Naming a technique when the question asks for sub-techniques

---

# Tools / Technologies Introduced

- MITRE ATT&CK Navigator

---

# Hunting Cheat Sheet

| Stage | Look for |
|------|---------|
| Initial access | Spearphishing links |
| Execution | PowerShell, cmd |
| Persistence | Run keys |
| Evasion | rundll32 misuse |
| Discovery | Packet capture tools |
| Lateral movement | SMB admin shares |
| Collection | SharePoint access |
| C2 | Proxy chains |

---

# Reflection

A Navigator layer is effectively a hunting checklist.

> **Intelligence → Hypothesis → Hunt**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Check logging exists for each highlighted technique
> - Work through the stages in order to find how far an intruder got
