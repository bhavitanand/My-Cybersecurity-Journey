<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-10-defensive-security-02-soc-fundamentals.svg" alt="SOC Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: SOC Fundamentals

**Path:** Defensive Security  
**Module Type:** Concept + Practical (SOC Operations)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/socfundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/socfundamentals-1785241452900.png" width="110" alt="SOC Fundamentals room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/socfundamentals"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces the **Security Operations Center (SOC)** and how it functions using the three pillars:

- People  
- Process  
- Technology  

It focuses on:
- Detection & Response  
- Alert triage  
- SOC roles & responsibilities  
- Real-world SOC workflow  

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | SOC fundamentals | ✔ |
| 2 | Purpose & Components | Detection & response | ✔ |
| 3 | People | SOC roles | ✔ |
| 4 | Process | Alert triage & workflow | ✔ |
| 5 | Technology | Security tools | ✔ |
| 6 | Practical | SOC investigation | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- SOC architecture  
- Detection vs Response  
- Alert triage (5 Ws)  
- SOC hierarchy (L1 → L3)  
- SIEM / EDR / Firewall roles  
- Real-world alert investigation  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Logs and alerts")
    n1("L1 triage")
    n2("L2 investigation")
    n3("L3 hunting and response")
    n0 --> n1
    n1 --> n2
    n2 --> n3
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
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((SOC Fundamentals))
    Introduction
      SOC fundamentals
    Purpose & Components
      Detection & response
    People
      SOC roles
    Process
      Alert triage & workflow
    Technology
      Security tools
    Practical
      SOC investigation
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction to SOC

**Room Objective:**  
Understand what a SOC is and why it exists.

---

### Q1: What does SOC stand for?

`Security Operations Center`

> [!NOTE]
> **Explanation:**  
> A dedicated team that monitors and protects organizational systems 24/7.

---

### Key Learning

- SOC monitors:
  - Networks  
  - Systems  
  - Security events  

---

### Insight

> [!TIP]
> SOC = continuous monitoring + rapid response

---

### Common Struggles

> [!WARNING]
> - Thinking SOC = tool (it’s a team + system)  
> - Ignoring 24/7 operational nature  

---

## Task 2: Purpose & Components

**Room Objective:**  
Understand SOC’s core function.

---

### Q1: Unauthorized login detection → which capability?

`Detection`

> [!NOTE]
> **Explanation:**  
> Identifying suspicious or unauthorized activity.

---

### Q2: Three SOC pillars?

`People, Process, Technology`

> [!NOTE]
> **Explanation:**  
> All three are required for a mature SOC.

---

### Key Learning

SOC focuses on:

- Detect vulnerabilities  
- Detect unauthorized activity  
- Detect policy violations  
- Detect intrusions  
- Support incident response  

---

### Insight

> [!TIP]
> Detection without response = failure

---

### Common Struggles

> [!WARNING]
> - Mixing vulnerability management with SOC  
> - Not understanding detection vs response  

---

## Task 3: People (SOC Roles)

**Room Objective:**  
Understand SOC team structure.

---

### Q1: Who performs alert triage?

`SOC Analyst (Level 1)`

> [!NOTE]
> **Explanation:**  
> First responders to alerts.

---

### Q2: Who builds detection rules?

`Detection Engineer`

> [!NOTE]
> **Explanation:**  
> Creates logic for identifying threats.

---

### SOC Hierarchy

| Role | Responsibility |
|------|---------------|
| L1 Analyst | Alert triage |
| L2 Analyst | Deep investigation |
| L3 Analyst | Threat hunting + IR |
| Security Engineer | Tool deployment |
| Detection Engineer | Rule creation |
| SOC Manager | Oversight |

---

### Insight

> [!TIP]
> L1 = filter noise, L2 = analyze, L3 = hunt/respond

---

### Common Struggles

> [!WARNING]
> - Underestimating L1 role  
> - Not understanding escalation flow  

---

## Task 4: Process (SOC Workflow)

**Room Objective:**  
Understand how alerts are handled.

---

### Q1: Insider data theft → which W?

`Who`

> [!NOTE]
> **Explanation:**  
> Identifies the actor.

---

### Q2: Data exfiltration → which W?

`What`

> [!NOTE]
> **Explanation:**  
> Describes the activity.

---

### Alert Triage (5 Ws)

| W | Purpose |
|--|--------|
| What | Activity |
| When | Time |
| Where | Location |
| Who | Actor |
| Why | Reason |

---

### Example

Malware detected on host:

- What → Malicious file  
- When → Timestamp  
- Where → Host  
- Who → User  
- Why → Root cause  

---

### Insight

> [!TIP]
> 5 Ws = structured investigation mindset

---

### Common Struggles

> [!WARNING]
> - Skipping structured analysis  
> - Jumping to conclusions  

---

## Task 5: Technology

**Room Objective:**  
Understand tools used in SOC.

---

### Q1: Tool monitoring network traffic?

`Firewall`

> [!NOTE]
> **Explanation:**  
> Controls incoming/outgoing traffic.

---

### Q2: Does SIEM focus on detection?

`yea`

> [!NOTE]
> **Explanation:**  
> SIEM primarily detects and alerts.

---

### Key Technologies

| Tool | Function |
|------|---------|
| SIEM | Log collection + detection |
| EDR | Endpoint monitoring + response |
| Firewall | Network filtering |
| IDS/IPS | Intrusion detection/prevention |

---

### Insight

> [!TIP]
> SIEM = detection, EDR = response

---

### Common Struggles

> [!WARNING]
> - Thinking SIEM does response  
> - Ignoring correlation logic  

---

## Task 6: Practical SOC Investigation

**Room Objective:**  
Apply SOC workflow to real alert.

---

### Scenario

Alert: Port scanning activity detected

---

### Answers

---

### Q1: What?

`Port Scan`

> [!NOTE]
> **Explanation:**  
> Detected suspicious network scanning.

---

### Q2: When?

`June 12, 2024 17:24`

> [!NOTE]
> **Explanation:**  
> Timestamp from logs.

---

### Q3: Where?

`10.0.0.3`

> [!NOTE]
> **Explanation:**  
> Target host.

---

### Q4: Who?

`Nessus`

> [!NOTE]
> **Explanation:**  
> Source host (scanner tool).

---

### Q5: Why?

`Intended`

> [!NOTE]
> **Explanation:**  
> Legitimate vulnerability scan.

---

### Q6: Response sent?

`yea`

> [!NOTE]
> **Explanation:**  
> System responded to scan.

---

### Q7: Flag?

`THM{000_INTRO_TO_SOC}`

> [!NOTE]
> **Explanation:**  
> Final validation after investigation.

---

### Insight

> [!TIP]
> Not all alerts = malicious (context matters)

---

### Common Struggles

> [!WARNING]
> - Treating all alerts as attacks  
> - Ignoring context (e.g., Nessus scan)  
> - Not correlating logs  

---

## Task 7: Conclusion

- SOC relies on:
  - People  
  - Process  
  - Technology  

---

# Tools / Technologies Introduced

- SIEM  
- EDR  
- Firewall  
- Vulnerability scanners (Nessus)  

---

# SOC Workflow Cheat Sheet

1. Alert generated  
2. L1 triage (5 Ws)  
3. Escalation (if needed)  
4. Investigation (L2/L3)  
5. Response  
6. Documentation  

---

# Reflection

This module is **directly aligned with your career path**:

> **SOC → Threat Analysis → DFIR**

Key takeaways:

- SOC is process-driven, not tool-driven  
- Alert triage is foundational  
- Context determines severity  
- Detection + response must work together

→ Deep dive into:
- SIEM (Splunk)  
- Log analysis  
- Detection engineering  
