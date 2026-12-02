# TryHackMe Room: NetworkMiner

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Network Forensics)  
**Difficulty:** Beginner  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Tasks 1-3: Overview

**Room Objective:**  
Know what the tool is good and bad at.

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

## Task 4: Tool Overview 1

**Room Objective:**  
Use Hosts, Sessions, DNS and Credentials on `mx-3` and `mx-4`.

---

- **Hosts:** IP, MAC, OS, ports, sessions
- **Sessions:** frame, endpoints, ports, searchable
- **DNS:** queries and answers
- **Credentials:** hashes and logins (Kerberos, NTLM, cookies, IMAP, FTP, SMTP)

---

### Q1: Total number of frames in mx-3?

`460`

**Explanation:**  
From the case metadata.

---

### Q2: How many IPs share the MAC of 145.253.2.203?

`2`

**Explanation:**  
From the Hosts tab.

---

### Q3: Packets sent from 65.208.228.223?

`72`

**Explanation:**  
Host's sent packet count.

---

### Q4: Web server banner on that host?

`Apache`

**Explanation:**  
Under the host details.

---

### Q5: Extracted username for 02694W-WIN10 (mx-4)?

`#B\Administrator`

**Explanation:**  
Credentials tab.

---

### Q6: Extracted NTLM hash for that user?

`$NETNTLMv2$#B$136B077D942D9A63$FBFF3C25...` (truncated)

**Explanation:**  
Copied from the Credentials tab; the full value is not needed in notes.

---

## Task 5: Tool Overview 2

**Room Objective:**  
Use Files, Images, Parameters, Keywords, Messages and Anomalies.

---

Reload the case after adding keywords. The Anomalies tab includes some EternalBlue and spoofing detections, but the tool is not an IDS.

---

### Q1: Linux distro named in the file at frame 63602?

`CentOS`

**Explanation:**  
Read from the extracted file.

---

### Q2: Name mentioned in the file at frame 76469?

`Ned Flanders`

**Explanation:**  
Read from the extracted file.

---

### Q3: Source address of the `ads.bmp` image?

`80.239.178.187`

**Explanation:**  
Shown on hovering the image.

---

### Q4: Frame of the possible TLS anomaly?

`36255`

**Explanation:**  
Anomalies tab.

---

### Q5: Which platform sent "You have more..." (mx-9)?

`Facebook`

**Explanation:**  
Messages tab.

---

### Q6: What is Branson Matheson's email?

`branson@sandsite.org`

**Explanation:**  
Messages tab.

---

## Task 6: Version Differences

**Room Objective:**  
Choose the right version.

---

| Feature | 1.6 | 2.7 |
|--------|----|----|
| MAC conflict detection | No | Yes |
| Detailed packet view | Yes | No |
| Frames | Yes | No |
| Richer parameters | No | Yes |
| Cleartext tab | Yes | No |

---

### Q1: Which version detects duplicate MAC addresses?

`2.7`

**Explanation:**  
Added after version 2.

---

### Q2: Which version handles frames?

`1.6`

**Explanation:**  
Removed later.

---

### Q3: Which version gives more packet detail?

`1.6`

**Explanation:**  
Removed later.

---

## Task 7: Exercises

**Room Objective:**  
Analyse `case1` and `case2`.

---

### Q1: Full OS name of 131.151.37.122?

`Windows - Windows NT 4`

**Explanation:**  
Host fingerprint.

---

### Q2: Bytes sent by the client through port 1065?

`192`

**Explanation:**  
Session details.

---

### Q3: Bytes sent back by the server through port 143?

`20769`

**Explanation:**  
Session details.

---

### Q4: Sequence number of frame 9?

`2AD77400`

**Explanation:**  
Frames view.

---

### Q5: Number of content types detected?

`2`

**Explanation:**  
Parameters view.

---

### Q6: USB product brand?

`ASIX`

**Explanation:**  
Found in case2.

---

### Q7: Phone model?

`Lumia 535`

**Explanation:**  
From image details.

---

### Q8: Source IP of the fish image?

`50.22.95.9`

**Explanation:**  
Images tab.

---

### Q9: Password of homer.pwned.se@gmx.com?

`spring2015`

**Explanation:**  
Credentials tab.

---

### Q10: DNS query of frame 62001?

`pop.gmx.com`

**Explanation:**  
DNS tab.

---

### Common Struggles

- Loading huge captures and waiting
- Using the wrong version for the question

---

## Task 8: Conclusion

- Use it to find leads, then move to Wireshark or tcpdump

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

- Extracted files and credentials are sensitive evidence
- Cleartext passwords show which accounts need a reset
