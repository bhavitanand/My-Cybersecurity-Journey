<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-13-siem-triage-for-soc-04-itsybitsy.svg" alt="ItsyBitsy banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: ItsyBitsy

**Path:** SOC Level 1  
**Module Type:** Challenge + Practical (C2 Investigation)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/itsybitsy"><img src="https://cdn-images.tryhackme.com/room-icons/be84f26c22e5a051fc003dba5ed3dcd4.png" width="110" alt="ItsyBitsy room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/itsybitsy"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Alert")
    n1("connection_logs")
    n2("Odd user agent")
    n3("Built-in downloader")
    n4("Legitimate site as C2")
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
  root((ItsyBitsy))
    Introduction
      Lab setup
    Scenario
      C2 investigation
```

---
<!-- /viz:diagram -->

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

> [!NOTE]
> **Explanation:**  
> Hit count with the month selected.

---

### Q2: What is the IP associated with the suspected user?

`192[.]166[.]65[.]54`

> [!NOTE]
> **Explanation:**  
> The source with the unusual requests.

---

### Q3: Which legitimate Windows binary was used to download a file from the C2 server?

`bitsadmin`

> [!NOTE]
> **Explanation:**  
> Visible in the user agent.

---

### Q4: What is the name of the filesharing site acting as C2?

`pastebin[.]com`

> [!NOTE]
> **Explanation:**  
> Host in the same requests.

---

### Q5: What is the full URL of the C2?

`pastebin[.]com/yTg0Ah6a`

> [!NOTE]
> **Explanation:**  
> Host plus URI.

---

### Q6: What is the name of the file accessed on the filesharing site?

`secret.txt`

> [!NOTE]
> **Explanation:**  
> Shown on the page at that address.

---

### Q7: What is the secret code in the file?

`THM{SECRET__CODE}`

> [!NOTE]
> **Explanation:**  
> The file's content.

---

### Insight

> [!TIP]
> Blocking by domain reputation would miss this, so the client program mattered more than the site

---

### Common Struggles

> [!WARNING]
> - Leaving the default time range and seeing nothing
> - Focusing on the busiest source instead of the odd one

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

> [!IMPORTANT]
> - Ask for endpoint logs to see what started BITSAdmin
> - Isolate the host while that is checked
