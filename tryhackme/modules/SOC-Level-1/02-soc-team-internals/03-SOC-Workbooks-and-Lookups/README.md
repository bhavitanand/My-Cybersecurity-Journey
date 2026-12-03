# TryHackMe Room: SOC Workbooks and Lookups

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Context & Playbooks)  
**Difficulty:** Beginner  
**Status:** Completed  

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

> The same action can be normal for one user and alarming for another

---

### Common Struggles

- Judging an alert from its fields alone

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

**Explanation:**  
Looked up in the identity inventory.

---

### Q2: Checking the asset inventory, what data does the HQ-FINFS-02 server store?

`Financial records`

**Explanation:**  
Looked up in the asset inventory.

---

### Q3: Does the file sharing look legitimate and expected? (Yea/Nay)

`Yea`

**Explanation:**  
The roles of the people involved fit the data on that server.

---

### Insight

> The same action can be normal or malicious depending on who did it

---

### Common Struggles

- Looking up the user but not the server involved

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

**Explanation:**  
Shown on the network diagram.

---

### Q2: Which subnet would the server behind 172.16.15.99 belong to?

`Database subnet`

**Explanation:**  
It falls inside 172.16.15.0/24.

---

### Q3: Is the scenario a True Positive (TP) or False Positive (FP)?

`TP`

**Explanation:**  
Brute force followed by internal scanning is attacker behaviour.

---

### Insight

> A network diagram turns a list of IPs into an attack path

---

### Common Struggles

- Not knowing whether an address is VPN, office or server range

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

**Explanation:**  
Workbooks guide junior analysts, who are sometimes required to follow them exactly.

---

### Q2: What is the process of gathering user, host or IP context using TI and lookups?

`Enrichment`

**Explanation:**  
It is the first stage of the workbook.

---

### Q3: In the workbook example, what platform is the identity inventory source?

`BambooHR`

**Explanation:**  
Named in the workbook diagram.

---

### Insight

> A workbook keeps the result consistent between analysts

---

### Common Struggles

- Skipping steps because the answer seems obvious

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

**Explanation:**  
Awarded once every step was in the right place.

---

### Q2: What flag did you receive after completing the second workbook?

`THM{be_vigilant_with_powershell}`

**Explanation:**  
Awarded for completing the second workflow.

---

### Q3: What flag did you receive after completing the third workbook?

`THM{asset_inventory_is_essential}`

**Explanation:**  
Awarded for completing the third workflow.

---

### Common Struggles

- Putting investigation steps before enrichment
- Following a workbook without understanding why

---

### Insight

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

> Lookups are quick, and skipping them is how mistakes happen

---

### Common Struggles

- Relying on memory for who owns what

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

- Knowing the environment shortens investigations
- Attack paths are easier to rebuild with a diagram
