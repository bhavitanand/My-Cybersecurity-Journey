<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-06-network-traffic-analysis-05-networkminer.svg" alt="NetworkMiner banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: NetworkMiner

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Network Forensics)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/networkminer"><img src="https://cdn-images.tryhackme.com/room-icons/12c08a0eb8d125e22e5f93f59fdb01ea.png" width="110" alt="NetworkMiner room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/networkminer"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **NetworkMiner**, a Network Forensic Analysis Tool by Netresec for quick overviews and extraction from captures.

It covers:

- Uses and limits
- Host, session, DNS and credential views
- Files, images, parameters, messages and anomalies
- Version differences

> Overview in NetworkMiner, **depth in Wireshark**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Room Introduction | Setup | ✔ |
| 2 | NetworkMiner in Forensics | Role | ✔ |
| 3 | What is NetworkMiner? | Capabilities | ✔ |
| 4 | Tool Overview 1 | Hosts, sessions, credentials | ✔ |
| 5 | Tool Overview 2 | Files, messages | ✔ |
| 6 | Version Differences | 1.6 vs 2.7 | ✔ |
| 7 | Exercises | Practice | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Passive OS fingerprinting
- File and credential extraction
- PCAP triage

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("PCAP")
    n1("Parse")
    n2("Hosts and OS guess")
    n3("Files")
    n4("Credentials")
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
  root((NetworkMiner))
    Room Introduction
      Setup
    NetworkMiner in Forensics
      Role
    What is NetworkMiner?
      Capabilities
    Tool Overview 1
      Hosts, sessions, credentials
    Tool Overview 2
      Files, messages
    Version Differences
      1.6 vs 2.7
    Exercises
      Practice
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Tasks 1-3: Overview

**Room Objective:**  
Know what the tool is good and bad at.

---

### Key Learning

- NetworkMiner is a passive **network forensics** tool
- Strong at quick overviews and extracting artefacts
- Weak for large captures and detailed filtering

---

| Strengths | Weaknesses |
|----------|-----------|
| OS fingerprinting (Satori, p0f) | Not a good primary sniffer |
| File extraction | Poor with large captures |
| Credential grabbing | Limited filtering |
| Keyword parsing | Not built for manual packet study |

| Feature | NetworkMiner | Wireshark |
|--------|-------------|----------|
| Purpose | Quick overview and extraction | In-depth analysis |
| OS fingerprinting | Yes | No |
| Protocol and payload analysis | No | Yes |

---

It reorganises a capture around hosts and objects instead of packets. I would use it for a first look at who is there and what files and credentials moved, then Wireshark for the detail.

---

### Insight

> [!TIP]
> Overview in NetworkMiner, detail in Wireshark

---

### Common Struggles

> [!WARNING]
> - Expecting Wireshark style filtering

---

## Task 4: Tool Overview 1

**Room Objective:**  
Use Hosts, Sessions, DNS and Credentials on `mx-3` and `mx-4`.

---

### Key Learning

- Hosts, Sessions, DNS and Credentials tabs
- Extracted hashes are sensitive material

---

- **Hosts:** IP, MAC, OS, ports, sessions
- **Sessions:** frame, endpoints, ports, searchable
- **DNS:** queries and answers
- **Credentials:** hashes and logins (Kerberos, NTLM, cookies, IMAP, FTP, SMTP)

---

Hosts shows addresses, MACs, OS guesses and traffic counts. Credentials collects hashes and logins, including NTLM challenge responses, which can be cracked offline, so a capture containing them needs protecting like any secret.

---

### Q1: Total number of frames in mx-3?

`460`

> [!NOTE]
> **Explanation:**  
> From the case metadata.

---

### Q2: How many IPs share the MAC of 145.253.2.203?

`2`

> [!NOTE]
> **Explanation:**  
> From the Hosts tab.

---

### Q3: Packets sent from 65.208.228.223?

`72`

> [!NOTE]
> **Explanation:**  
> Host's sent packet count.

---

### Q4: Web server banner on that host?

`Apache`

> [!NOTE]
> **Explanation:**  
> Under the host details.

---

### Q5: Extracted username for 02694W-WIN10 (mx-4)?

`#B\Administrator`

> [!NOTE]
> **Explanation:**  
> Credentials tab.

---

### Q6: Extracted NTLM hash for that user?

`$NETNTLMv2$#B$136B077D942D9A63$FBFF3C25...` (truncated)

> [!NOTE]
> **Explanation:**  
> Copied from the Credentials tab; the full value is not needed in notes.

---

### Insight

> [!TIP]
> A capture file can itself be a credential leak

---

### Common Struggles

> [!WARNING]
> - Looking for host details in the packet-level tabs

---

## Task 5: Tool Overview 2

**Room Objective:**  
Use Files, Images, Parameters, Keywords, Messages and Anomalies.

---

### Key Learning

- Files, Images, Parameters, Keywords, Messages, Anomalies
- Keywords must be added before they match
- Anomalies flag possible problems

---

Reload the case after adding keywords. The Anomalies tab includes some EternalBlue and spoofing detections, but the tool is not an IDS.

---

These tabs pull content out of the traffic: carved files and pictures, web parameters, email and chat messages. Keywords have to be added and the capture reloaded before results appear.

---

### Q1: Linux distro named in the file at frame 63602?

`CentOS`

> [!NOTE]
> **Explanation:**  
> Read from the extracted file.

---

### Q2: Name mentioned in the file at frame 76469?

`Ned Flanders`

> [!NOTE]
> **Explanation:**  
> Read from the extracted file.

---

### Q3: Source address of the `ads.bmp` image?

`80.239.178.187`

> [!NOTE]
> **Explanation:**  
> Shown on hovering the image.

---

### Q4: Frame of the possible TLS anomaly?

`36255`

> [!NOTE]
> **Explanation:**  
> Anomalies tab.

---

### Q5: Which platform sent "You have more..." (mx-9)?

`Facebook`

> [!NOTE]
> **Explanation:**  
> Messages tab.

---

### Q6: What is Branson Matheson's email?

`branson@sandsite.org`

> [!NOTE]
> **Explanation:**  
> Messages tab.

---

### Insight

> [!TIP]
> Seeing the transferred image is faster than rebuilding it by hand

---

### Common Struggles

> [!WARNING]
> - Forgetting to reload after adding keywords

---

## Task 6: Version Differences

**Room Objective:**  
Choose the right version.

---

### Key Learning

- Versions differ: **1.6** and **2.7** show different features
- Frame handling and MAC duplication differ between them
- Pick the version for the question

---

| Feature | 1.6 | 2.7 |
|--------|----|----|
| MAC conflict detection | No | Yes |
| Detailed packet view | Yes | No |
| Frames | Yes | No |
| Richer parameters | No | Yes |
| Cleartext tab | Yes | No |

---

Newer versions add some analysis, while the older one handles frame level detail, so the right version depends on the question.

---

### Q1: Which version detects duplicate MAC addresses?

`2.7`

> [!NOTE]
> **Explanation:**  
> Added after version 2.

---

### Q2: Which version handles frames?

`1.6`

> [!NOTE]
> **Explanation:**  
> Removed later.

---

### Q3: Which version gives more packet detail?

`1.6`

> [!NOTE]
> **Explanation:**  
> Removed later.

---

### Insight

> [!TIP]
> Check which version is open before deciding a feature is missing

---

### Common Struggles

> [!WARNING]
> - Searching a version for a tab it does not have

---

## Task 7: Exercises

**Room Objective:**  
Analyse `case1` and `case2`.

---

### Key Learning

- Combine tabs to answer one question at a time
- Hosts answers OS, Sessions answers bytes
- Images and Credentials answer content

---

For each exercise I picked the tab that matched the object asked about: host for OS, sessions for byte counts, images or credentials for content.

---

### Q1: Full OS name of 131.151.37.122?

`Windows - Windows NT 4`

> [!NOTE]
> **Explanation:**  
> Host fingerprint.

---

### Q2: Bytes sent by the client through port 1065?

`192`

> [!NOTE]
> **Explanation:**  
> Session details.

---

### Q3: Bytes sent back by the server through port 143?

`20769`

> [!NOTE]
> **Explanation:**  
> Session details.

---

### Q4: Sequence number of frame 9?

`2AD77400`

> [!NOTE]
> **Explanation:**  
> Frames view.

---

### Q5: Number of content types detected?

`2`

> [!NOTE]
> **Explanation:**  
> Parameters view.

---

### Q6: USB product brand?

`ASIX`

> [!NOTE]
> **Explanation:**  
> Found in case2.

---

### Q7: Phone model?

`Lumia 535`

> [!NOTE]
> **Explanation:**  
> From image details.

---

### Q8: Source IP of the fish image?

`50.22.95.9`

> [!NOTE]
> **Explanation:**  
> Images tab.

---

### Q9: Password of homer.pwned.se@gmx.com?

`spring2015`

> [!NOTE]
> **Explanation:**  
> Credentials tab.

---

### Q10: DNS query of frame 62001?

`pop.gmx.com`

> [!NOTE]
> **Explanation:**  
> DNS tab.

---

### Common Struggles

> [!WARNING]
> - Loading huge captures and waiting
> - Using the wrong version for the question

---

### Insight

> [!TIP]
> Knowing which tab holds what is most of the skill

---

## Task 8: Conclusion

### Key Learning

- Use it for triage and extraction
- Good for a first overview
- Confirm details in packets

---

- Use it to find leads, then move to Wireshark or tcpdump

---

It complements packet analysis and does not replace it.

---

### Insight

> [!TIP]
> Two views of one capture catch more than one

---

### Common Struggles

> [!WARNING]
> - Reporting extracted data without confirming it in packets

---

# Tools / Technologies Introduced

- NetworkMiner 1.6 and 2.7

---

# Triage Cheat Sheet

1. Hosts
2. Credentials
3. Files and images
4. Messages
5. Anomalies
6. Deep dive elsewhere

---

# Reflection

It surfaces low hanging fruit in minutes.

> **Extract first, then dig**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Extracted files and credentials are sensitive evidence
> - Cleartext passwords show which accounts need a reset
