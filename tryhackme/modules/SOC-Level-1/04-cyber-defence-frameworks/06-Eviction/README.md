# TryHackMe Room: Eviction

**Path:** SOC Level 1  
**Module Type:** Practical (Threat Intelligence Challenge)  
**Difficulty:** Beginner  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 1: Understand the Adversary

**Room Objective:**  
Map APT28 behaviour stage by stage.

---

### Q1: Which technique is used for both reconnaissance and initial access?

`Spearphishing link`

**Explanation:**  
It appears under both tactics in the layer.

---

### Q2: Which accounts might be compromised while developing resources?

`Email accounts`

**Explanation:**  
Highlighted under Resource Development.

---

### Q3: Which two user execution techniques should Sunny look for?

`Malicious file and malicious link`

**Explanation:**  
Both rely on the user acting.

---

### Q4: Which scripting interpreters should be searched?

`Powershell and Windows Command shell`

**Explanation:**  
Highlighted under command and scripting interpreters.

---

### Q5: Which registry keys should be watched for persistence?

`Registry run keys`

**Explanation:**  
Entries there start at logon.

---

### Q6: Which system binary should be checked for proxy execution?

`Rundll32`

**Explanation:**  
A legitimate binary used to run malicious code.

---

### Q7: tcpdump on a host suggests which discovery technique?

`Network sniffing`

**Explanation:**  
tcpdump captures network traffic.

---

### Q8: Which remote services should be observed for lateral movement?

`SMB/Windows Admin shares`

**Explanation:**  
Highlighted under remote services.

---

### Q9: Which information repository is a likely target?

`Sharepoint`

**Explanation:**  
Highlighted under data from information repositories.

---

### Q10: Which proxy types might be used for C2 and exfiltration?

`external proxy and multi-hop proxy`

**Explanation:**  
They hide where the traffic really goes.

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

- Check logging exists for each highlighted technique
- Work through the stages in order to find how far an intruder got
