# TryHackMe Room: Pyramid Of Pain

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Threat Intelligence)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room introduces **David Bianco's Pyramid of Pain**, which ranks indicators by how much it hurts an attacker when defenders detect and block them.

It covers:

- Hashes, IP addresses and domain names
- Host and network artifacts
- Attacker tools
- Tactics, Techniques and Procedures (TTPs)

> The higher you detect, **the more it costs the attacker to adapt**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | The model | ✔ |
| 2 | Hash Values | Trivial | ✔ |
| 3 | IP Address | Easy | ✔ |
| 4 | Domain Names | Simple | ✔ |
| 5 | Host Artifacts | Annoying | ✔ |
| 6 | Network Artifacts | Annoying | ✔ |
| 7 | Tools | Challenging | ✔ |
| 8 | TTPs | Tough | ✔ |
| 9 | Practical | Placing indicators | ✔ |
| 10 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Indicators of Compromise (IOCs)
- Fast Flux and Punycode
- Fuzzy hashing
- MITRE ATT&CK as the TTP reference

---

# The Pyramid

| Level (top to bottom) | Pain to the attacker |
|----------------------|---------------------|
| TTPs | Tough |
| Tools | Challenging |
| Network and Host Artifacts | Annoying |
| Domain Names | Simple |
| IP Addresses | Easy |
| Hash Values | Trivial |

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand why the model matters to CTI, threat hunting and incident response.

---

## Task 2: Hash Values (Trivial)

**Room Objective:**  
Understand hashes as indicators and why they are weak ones.

---

### Key Learning

| Algorithm | Note |
|----------|------|
| MD5 | Not cryptographically secure, still common in blocklists |
| SHA-256 | Part of SHA-2, no known practical collisions |

Lookup services: VirusTotal, MetaDefender Cloud.

Changing one byte changes the hash completely:

```powershell
Get-FileHash .\file.msi -Algorithm MD5
echo "SomeRandomString" >> .\file.msi
Get-FileHash .\file.msi -Algorithm MD5
```

---

### Q1: What is the filename of the sample in the report?

`Sales_Receipt 5606.xls`

**Explanation:**  
Found by reading the report for the given SHA-256.

---

### Insight

> A hash identifies one file, not one threat

---

## Task 3: IP Address (Easy)

**Room Objective:**  
Understand the value and limits of IP blocking.

---

- Blocking at the perimeter firewall helps
- Attackers can easily move to a new public IP
- **Fast Flux:** many rapidly changing IPs behind one domain, using compromised hosts as proxies to hide C2

---

### Q1: What is the first IP address the malicious process (PID 1632) contacts?

`50.87.136.52`

**Explanation:**  
Read from the network activity in the sandbox report.

---

### Q2: What is the first domain name that process contacts?

`craftingalegacy.com`

**Explanation:**  
From the same report.

---

## Task 4: Domain Names (Simple)

**Room Objective:**  
Spot malicious and disguised domains.

---

### Key Learning

- Changing a domain costs a little more: register it and set DNS
- **Punycode attack:** Unicode look-alike characters, e.g. `adıdas.de` is `xn--addas-o4a.de`
- URL shorteners hide destinations; adding `+` to many of them previews the target
- Proxy and web server logs help detect bad domains

### Sandbox Tabs (any.run)

| Tab | Shows |
|----|------|
| HTTP Requests | Resources fetched, callbacks |
| Connections | Hosts communicated with |
| DNS Requests | Lookups, often connectivity checks |

Do not visit anything taken from a malware report.

---

### Q1: What is the first suspicious domain request in the report?

`craftingalegacy.com`

**Explanation:**  
Seen in the DNS activity.

---

### Q2: What term refers to an address used to access websites?

`Domain Name`

**Explanation:**  
It maps a readable name to an IP address.

---

### Q3: What attack uses Unicode characters to imitate a known domain?

`Punycode attack`

**Explanation:**  
The look-alike characters fool the eye.

---

### Q4: Where does the shortened URL `https://tinyurl.com/bw7t8p4u` redirect?

`https://tryhackme.com/`

**Explanation:**  
Checked with the preview method rather than visiting directly.

---

### Common Struggles

- Reading a look-alike domain too quickly
- Clicking a short link to see where it goes

---

## Task 5: Host Artifacts (Annoying)

**Room Objective:**  
Identify traces left on a system.

---

Examples: registry values, suspicious process chains (such as from Word), dropped files and anything specific to the threat. Detecting these forces the attacker to change tools or methods.

---

### Q1: regidle.exe makes a POST request to a US based IP on port 8080. Which IP?

`96.126.101.6`

**Explanation:**  
Found in the report's network section.

---

### Q2: What is the name of the dropped executable?

`G_jugk.exe`

**Explanation:**  
Listed among the dropped files.

---

### Q3: How many VirusTotal vendors flag the host as malicious?

`9`

**Explanation:**  
Read from the VirusTotal report.

---

## Task 6: Network Artifacts (Annoying)

**Room Objective:**  
Identify traces visible on the network.

---

- User-Agent strings, C2 information, URI patterns in POST requests
- Found in PCAPs (Wireshark, TShark) or IDS alerts (Snort)

```text
tshark -Y http.request -T fields -e http.host -e http.user_agent -r analysis_file.pcap
```

---

### Q1: Which network indicator identified the Emotet malware?

`User-Agent`

**Explanation:**  
Emotet used recognisable User-Agent strings.

---

### Q2: How many POST requests are in the PCAP screenshot?

`6`

**Explanation:**  
Counted from the screenshot.

---

## Task 7: Tools (Challenging)

**Room Objective:**  
Detect the attacker's tooling itself.

---

- Maldoc builders, backdoors, custom EXE and DLL files, password crackers
- Defences: antivirus signatures, detection rules, YARA
- Resources: MalwareBazaar, Malshare, SOC Prime
- **Fuzzy hashing** (e.g. SSDeep) matches files with small differences

---

### Q1: What method determines similarity between files?

`Fuzzy Hashing`

**Explanation:**  
Unlike normal hashes, small changes keep a similar value.

---

### Q2: What is the alternative name for fuzzy hashes?

`context triggered piecewise hashes`

**Explanation:**  
The full name behind the abbreviation CTPH.

---

### Insight

> Losing a tool costs the attacker time and money

---

## Task 8: TTPs (Tough)

**Room Objective:**  
Detect behaviour, the top of the pyramid.

---

TTPs cover every step an adversary takes. Catching a technique such as Pass-the-Hash through Windows event monitoring stops lateral movement and forces the attacker to retrain or give up.

---

### Q1: How many top level techniques are under Exfiltration (ATT&CK v20.1)?

`10`

**Explanation:**  
Counted in the matrix.

---

### Q2: Which commercial remote access tool does Chimera use for C2 and exfiltration?

`Cobalt Strike`

**Explanation:**  
Listed on the group's ATT&CK page.

---

## Task 9: Practical

**Room Objective:**  
Place prompts into the correct tiers.

---

### Q1: What is the flag?

`THM{PYRAMIDS_COMPLETE}`

**Explanation:**  
Awarded when every item was in the right tier.

---

## Task 10: Conclusion

Exercise suggested by the room: pick an APT, collect its indicators and ask where each detection sits on the pyramid.

---

# Tools / Technologies Introduced

- VirusTotal, MetaDefender Cloud
- any.run
- Wireshark, TShark, Snort
- YARA, SSDeep
- MITRE ATT&CK

---

# Detection Cheat Sheet

| Indicator | Where to look |
|----------|--------------|
| Hash | EDR, VirusTotal |
| IP / domain | Firewall, proxy, DNS logs |
| Host artifact | Registry, processes, files |
| Network artifact | PCAP, IDS |
| Tool | YARA, signatures, fuzzy hashes |
| TTP | Correlated behaviour, ATT&CK |

---

# Reflection

This changes how I judge a detection: not just whether it fires, but how easily it can be dodged.

> **IOCs are useful, behaviour lasts longer**

### From a SOC / DFIR POV

- Block cheap indicators quickly, but do not stop there
- Map findings to ATT&CK to build durable detections
