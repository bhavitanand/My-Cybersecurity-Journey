# TryHackMe Room: ItsyBitsy

**Path:** SOC Level 1  
**Module Type:** Challenge + Practical (C2 Investigation)  
**Difficulty:** Intermediate  
**Status:** Completed  

---

# Summary

An IDS flags possible **C2 communication** from an HR user. Only a week of HTTP connection logs is available.

It covers:

- Filtering by time and source in Kibana
- Spotting a Windows binary used to download
- C2 over a file sharing site
- Retrieving the accessed file

> A trusted website can still be a **command channel**

Indicators are defanged.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Lab setup | ✔ |
| 2 | Scenario | C2 investigation | ✔ |

---

# Key Concepts Covered

- `connection_logs` index
- User agents as evidence
- LOLBins
- Legitimate services as C2

---

# Room Notes & Task Breakdown

---

## Task 2: Investigate a Potential C2 Communication Alert

**Room Objective:**  
Find the connection and the file for the user Browne.

---

### Key Learning

- Rare sources and odd user agents lead to the answer
- `bitsadmin` in a user agent is unusual for a user
- Check the URI for the file

---

Set the time range to March 2022, look at the top values for source IP, then examine the rarer source's requests, user agent, host and URI.

---

### Q1: How many events were returned for the month of March 2022?

`1482`

**Explanation:**  
Hit count with the month selected.

---

### Q2: What is the IP associated with the suspected user?

`192[.]166[.]65[.]54`

**Explanation:**  
The source with the unusual requests.

---

### Q3: Which legitimate Windows binary was used to download a file from the C2 server?

`bitsadmin`

**Explanation:**  
Visible in the user agent.

---

### Q4: What is the name of the filesharing site acting as C2?

`pastebin[.]com`

**Explanation:**  
Host in the same requests.

---

### Q5: What is the full URL of the C2?

`pastebin[.]com/yTg0Ah6a`

**Explanation:**  
Host plus URI.

---

### Q6: What is the name of the file accessed on the filesharing site?

`secret.txt`

**Explanation:**  
Shown on the page at that address.

---

### Q7: What is the secret code in the file?

`THM{SECRET__CODE}`

**Explanation:**  
The file's content.

---

### Insight

> Blocking by domain reputation would miss this, so the client program mattered more than the site

---

### Common Struggles

- Leaving the default time range and seeing nothing
- Focusing on the busiest source instead of the odd one

---

# Tools / Technologies Introduced

- Elastic, Kibana
- BITSAdmin (as abused by the attacker)

---

# C2 Hunting Cheat Sheet

1. Set the time range
2. Top values for source, host and user agent
3. Investigate the outliers
4. Build the full URL
5. Check what was transferred

---

# Reflection

With only connection logs, a single user agent still told most of the story.

> **Source → User Agent → Host → URI**

### From a SOC / DFIR POV

- Ask for endpoint logs to see what started BITSAdmin
- Isolate the host while that is checked
