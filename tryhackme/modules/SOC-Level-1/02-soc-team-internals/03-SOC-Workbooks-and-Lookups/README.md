<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-02-soc-team-internals-03-soc-workbooks-and-lookups.svg" alt="SOC Workbooks and Lookups banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: SOC Workbooks and Lookups

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Context & Playbooks)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/socworkbookslookups"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1743518808955" width="110" alt="SOC Workbooks and Lookups room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/socworkbookslookups"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room shows how analysts get **context** about users, hosts and networks, and how **workbooks** keep investigations consistent.

It covers:

- Identity and asset inventories
- Network diagrams
- SOC workbooks
- Building workbooks in practice

> Context turns an odd-looking event into a **verdict**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Why context matters | ✔ |
| 2 | Assets & Identities | Who and what | ✔ |
| 3 | Network Diagrams | Where | ✔ |
| 4 | Workbooks Theory | Structured investigation | ✔ |
| 5 | Workbooks Practice | Building workflows | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Identity inventory
- Asset inventory
- Network diagrams and subnets
- Workbook / playbook / runbook
- Enrichment, investigation, escalation

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Alert")
    n1("Look up identity and asset")
    n2("Check network diagram")
    n3("Follow workbook")
    n4("Decide")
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
  root((SOC Workbooks and Lookups))
    Introduction
      Why context matters
    Assets & Identities
      Who and what
    Network Diagrams
      Where
    Workbooks Theory
      Structured investigation
    Workbooks Practice
      Building workflows
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand that triage often needs information that is not in the alert.

---

### Key Learning

- Alerts rarely contain enough context on their own
- Identity, asset and network information add meaning
- Workbooks say which lookups to make

---

### Insight

> [!TIP]
> The same action can be normal for one user and alarming for another

---

### Common Struggles

> [!WARNING]
> - Judging an alert from its fields alone

---

## Task 2: Assets & Identities

**Room Objective:**  
Find out who the user is and what the server is for.

---

### Key Learning

- **Identity inventory** says who a user is, **asset inventory** what a machine does
- Roles show whether an action fits the user
- Server purpose shows how serious access is

---

### Scenario

G.Baker logs into **HQ-FINFS-02**, downloads a US financial report and shares it with R.Lund. Is that expected?

---

### Identity Inventory

A catalogue of employees and service accounts with their privileges, contacts and roles.

| Source | Examples |
|-------|---------|
| Active Directory | On-prem AD, Entra ID |
| SSO providers | Okta, Google Workspace |
| HR systems | BambooHR, SAP, HiBob |
| Custom | CSV or Excel sheets |

---

### Asset Inventory

A list of computing resources (here, servers and workstations).

| Source | Examples |
|-------|---------|
| Active Directory | On-prem AD, Entra ID |
| SIEM or EDR agents | Elastic, CrowdStrike |
| MDM | MS Intune, Jamf |
| Custom | CSV or Excel sheets |

---

### Q1: Looking at the identity inventory, what is the role of R.Lund?

`US Financial Adviser`

> [!NOTE]
> **Explanation:**  
> Looked up in the identity inventory.

---

### Q2: Checking the asset inventory, what data does the HQ-FINFS-02 server store?

`Financial records`

> [!NOTE]
> **Explanation:**  
> Looked up in the asset inventory.

---

### Q3: Does the file sharing look legitimate and expected? (Yea/Nay)

`Yea`

> [!NOTE]
> **Explanation:**  
> The roles of the people involved fit the data on that server.

---

### Insight

> [!TIP]
> The same action can be normal or malicious depending on who did it

---

### Common Struggles

> [!WARNING]
> - Looking up the user but not the server involved

---

## Task 3: Network Diagrams

**Room Objective:**  
Give IP addresses a meaning.

---

### Key Learning

- Diagrams turn IPs and ports into zones and services
- Subnets indicate user, server and database zones
- An exposed port can be matched to a service

---

### Scenario

| Time | Firewall observation |
|-----|---------------------|
| 08:00 | 103.61.240.174 repeatedly connects on TCP/10443 |
| 08:23 | That IP is translated to internal 10.10.0.53 |
| 08:25 | 10.10.0.53 scans 172.16.15.0/24, finds nothing |
| 08:32 | It scans 172.16.23.0/24 |

---

### Reconstructed with the Diagram

1. VPN brute force against `vpn.tryhatme.thm`
2. Successful login, attacker gets a VPN subnet address
3. Scan of the Database subnet, likely blocked by firewall rules
4. Pivot to the Office subnet

---

### Q1: Which service is exposed on the TCP/10443 port?

`VPN`

> [!NOTE]
> **Explanation:**  
> Shown on the network diagram.

---

### Q2: Which subnet would the server behind 172.16.15.99 belong to?

`Database subnet`

> [!NOTE]
> **Explanation:**  
> It falls inside 172.16.15.0/24.

---

### Q3: Is the scenario a True Positive (TP) or False Positive (FP)?

`TP`

> [!NOTE]
> **Explanation:**  
> Brute force followed by internal scanning is attacker behaviour.

---

### Insight

> [!TIP]
> A network diagram turns a list of IPs into an attack path

---

### Common Struggles

> [!WARNING]
> - Not knowing whether an address is VPN, office or server range

---

## Task 4: Workbooks Theory

**Room Objective:**  
Understand how workbooks standardise investigations.

---

### Key Learning

- A **workbook** is a documented set of triage steps
- **Enrichment** comes before the verdict

---

A **SOC workbook** (playbook, runbook or workflow) is a structured document defining how to investigate and remediate a specific threat. Senior analysts often write them to support L1.

### Example: Unusual Login Location

| Stage | Action |
|------|--------|
| Enrichment | Threat intel and identity inventory on the user |
| Investigation | Use that context and SIEM logs to decide if the login was expected |
| Escalation | Escalate to L2 or confirm with the user |

---

### Q1: Which SOC role would use workbooks the most?

`SOC L1 Analyst`

> [!NOTE]
> **Explanation:**  
> Workbooks guide junior analysts, who are sometimes required to follow them exactly.

---

### Q2: What is the process of gathering user, host or IP context using TI and lookups?

`Enrichment`

> [!NOTE]
> **Explanation:**  
> It is the first stage of the workbook.

---

### Q3: In the workbook example, what platform is the identity inventory source?

`BambooHR`

> [!NOTE]
> **Explanation:**  
> Named in the workbook diagram.

---

### Insight

> [!TIP]
> A workbook keeps the result consistent between analysts

---

### Common Struggles

> [!WARNING]
> - Skipping steps because the answer seems obvious

---

## Task 5: Workbooks Practice

**Room Objective:**  
Fill missing steps into three workbooks.

---

### Key Learning

- Order matters: enrich, investigate, then decide
- A missing step changes the verdict
- Enrichment comes before decision

---

### Q1: What flag did you receive after completing the first workbook?

`THM{the_most_common_soc_workbook}`

> [!NOTE]
> **Explanation:**  
> Awarded once every step was in the right place.

---

### Q2: What flag did you receive after completing the second workbook?

`THM{be_vigilant_with_powershell}`

> [!NOTE]
> **Explanation:**  
> Awarded for completing the second workflow.

---

### Q3: What flag did you receive after completing the third workbook?

`THM{asset_inventory_is_essential}`

> [!NOTE]
> **Explanation:**  
> Awarded for completing the third workflow.

---

### Common Struggles

> [!WARNING]
> - Putting investigation steps before enrichment
> - Following a workbook without understanding why

---

### Insight

> [!TIP]
> Building a workbook shows where my own process had gaps

---

## Task 6: Conclusion

### Key Learning

- Context plus procedure gives a defensible verdict
- Use inventories and diagrams for context
- Use workbooks for consistency

---

- Use inventories and network maps to understand alerts
- Push for workbooks to be written and maintained

---

### Insight

> [!TIP]
> Lookups are quick, and skipping them is how mistakes happen

---

### Common Struggles

> [!WARNING]
> - Relying on memory for who owns what

---

# Tools / Technologies Introduced

- Active Directory / Entra ID
- Okta, Google Workspace
- BambooHR
- MS Intune, Jamf

---

# Lookup Cheat Sheet

| Question | Where to look |
|---------|--------------|
| Who is this user? | Identity inventory |
| What is this host? | Asset inventory |
| Where is this IP? | Network diagram |
| What do I do next? | Workbook |

---

# Reflection

Many False Positives can only be proven with context.

> **Enrich → Investigate → Escalate**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Knowing the environment shortens investigations
> - Attack paths are easier to rebuild with a diagram
