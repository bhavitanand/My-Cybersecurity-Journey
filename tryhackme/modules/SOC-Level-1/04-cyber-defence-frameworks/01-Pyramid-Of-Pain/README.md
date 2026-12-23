<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-04-cyber-defence-frameworks-01-pyramid-of-pain.svg" alt="Pyramid Of Pain banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Pyramid Of Pain

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Threat Intelligence)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/pyramidofpainax"><img src="https://cdn-images.tryhackme.com/room-icons/ec7948465f169b0a00f13fda2711c909.png" width="110" alt="Pyramid Of Pain room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/pyramidofpainax"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Hash values")
        n1("IP addresses")
        n2("Domain names")
        n0 --> n1
        n1 --> n2
    end
    subgraph r1[" "]
        direction LR
        n3("Network and host artefacts")
        n4("Tools")
        n5("TTPs")
        n3 --> n4
        n4 --> n5
    end
    r0 --> r1
    style r0 fill:transparent,stroke:transparent
    style r1 fill:transparent,stroke:transparent
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c3
    class n4 c4
    class n5 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Pyramid Of Pain))
    Introduction
      The model
    Hash Values
      Trivial
    IP Address
      Easy
    Domain Names
      Simple
    Host Artifacts
      Annoying
    Network Artifacts
      Annoying
    Tools
      Challenging
    TTPs
      Tough
    Practical
      Placing indicators
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand why the model matters to CTI, threat hunting and incident response.

---

### Key Learning

- The pyramid ranks indicators by **how much it hurts the attacker** when I block them
- The higher the level, the harder it is for them to change
- Useful to CTI, threat hunting and incident response

---

David Bianco's model answers a practical question: if I detect this, what does the attacker have to do to carry on? Blocking a hash costs them seconds. Detecting how they operate forces them to relearn their craft.

```text
        TTPs               Tough
        Tools              Challenging
   Network / Host          Annoying
      Artifacts
     Domain Names          Simple
     IP Addresses          Easy
     Hash Values           Trivial
```

---

### Insight

> [!TIP]
> A detection is only as good as the effort needed to dodge it

---

### Common Struggles

> [!WARNING]
> - Counting the number of indicators blocked and not their value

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

A hash is a fixed length fingerprint of a file. It is precise, so false positives are close to zero, which is why blocklists use it. The same precision is the weakness: appending one string, recompiling or padding the file produces a new hash with identical behaviour.

---

### Q1: What is the filename of the sample in the report?

`Sales_Receipt 5606.xls`

> [!NOTE]
> **Explanation:**  
> Found by reading the report for the given SHA-256.

---

### Insight

> [!TIP]
> A hash identifies one file, not one threat

---

### Common Struggles

> [!WARNING]
> - Relying on a hash blocklist as the only detection

---

## Task 3: IP Address (Easy)

**Room Objective:**  
Understand the value and limits of IP blocking.

---

### Key Learning

- IPs are cheap for an attacker to replace
- Blocking still helps and costs little
- **Fast Flux** makes a single IP block nearly pointless

---

- Blocking at the perimeter firewall helps
- Attackers can easily move to a new public IP
- **Fast Flux:** many rapidly changing IPs behind one domain, using compromised hosts as proxies to hide C2

---

An IP indicator is useful for finding who else talked to the same server in firewall and proxy logs. I treat it as time limited, because addresses are rented, reassigned and shared, so an old block can end up hitting innocent traffic.

---

### Q1: What is the first IP address the malicious process (PID 1632) contacts?

`50.87.136.52`

> [!NOTE]
> **Explanation:**  
> Read from the network activity in the sandbox report.

---

### Q2: What is the first domain name that process contacts?

`craftingalegacy.com`

> [!NOTE]
> **Explanation:**  
> From the same report.

---

### Insight

> [!TIP]
> IP blocks should be reviewed, not kept for ever

---

### Common Struggles

> [!WARNING]
> - Blocking a shared cloud or CDN address
> - Assuming the threat is gone once the IP is blocked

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

Domains sit one level above IPs because they need registering and pointing somewhere, and a campaign's links and malware are built around them. Defenders can use newly registered domains, look-alike spelling and odd lookups as signals.

---

### Q1: What is the first suspicious domain request in the report?

`craftingalegacy.com`

> [!NOTE]
> **Explanation:**  
> Seen in the DNS activity.

---

### Q2: What term refers to an address used to access websites?

`Domain Name`

> [!NOTE]
> **Explanation:**  
> It maps a readable name to an IP address.

---

### Q3: What attack uses Unicode characters to imitate a known domain?

`Punycode attack`

> [!NOTE]
> **Explanation:**  
> The look-alike characters fool the eye.

---

### Q4: Where does the shortened URL `https://tinyurl.com/bw7t8p4u` redirect?

`https://tryhackme.com/`

> [!NOTE]
> **Explanation:**  
> Checked with the preview method rather than visiting directly.

---

### Insight

> [!TIP]
> A domain that looks right is worth reading twice

---

### Common Struggles

> [!WARNING]
> - Reading a look-alike domain too quickly
> - Clicking a short link to see where it goes

---

## Task 5: Host Artifacts (Annoying)

**Room Objective:**  
Identify traces left on a system.

---

### Key Learning

- Host artefacts are **traces left on a machine**
- Examples: registry values, odd parent and child processes, dropped files
- Detecting them forces changes to the attacker's tools

---

Examples: registry values, suspicious process chains (such as from Word), dropped files and anything specific to the threat. Detecting these forces the attacker to change tools or methods.

---

These describe what the malware does once it runs, so they survive a change of hash, IP or domain. A Word process starting a command shell is a good example: the file and server may differ every campaign while that chain stays the same.

---

### Q1: regidle.exe makes a POST request to a US based IP on port 8080. Which IP?

`96.126.101.6`

> [!NOTE]
> **Explanation:**  
> Found in the report's network section.

---

### Q2: What is the name of the dropped executable?

`G_jugk.exe`

> [!NOTE]
> **Explanation:**  
> Listed among the dropped files.

---

### Q3: How many VirusTotal vendors flag the host as malicious?

`9`

> [!NOTE]
> **Explanation:**  
> Read from the VirusTotal report.

---

### Insight

> [!TIP]
> Parent and child relationships outlive file names

---

### Common Struggles

> [!WARNING]
> - Writing a rule on an exact file name that changes every time

---

## Task 6: Network Artifacts (Annoying)

**Room Objective:**  
Identify traces visible on the network.

---

### Key Learning

- Network artefacts are **patterns in traffic**
- User-Agent strings, URI patterns and C2 behaviour
- Visible in PCAPs and IDS alerts

---

- User-Agent strings, C2 information, URI patterns in POST requests
- Found in PCAPs (Wireshark, TShark) or IDS alerts (Snort)

```text
tshark -Y http.request -T fields -e http.host -e http.user_agent -r analysis_file.pcap
```

---

A custom User-Agent or a repeated URI structure is often written into the malware, so changing it means editing and redistributing the code. That is the "annoying" part. The `tshark` line pulls host and User-Agent pairs out of a capture so unusual ones stand out when counted.

---

### Q1: Which network indicator identified the Emotet malware?

`User-Agent`

> [!NOTE]
> **Explanation:**  
> Emotet used recognisable User-Agent strings.

---

### Q2: How many POST requests are in the PCAP screenshot?

`6`

> [!NOTE]
> **Explanation:**  
> Counted from the screenshot.

---

### Insight

> [!TIP]
> The odd one out in a User-Agent list is worth a look

---

### Common Struggles

> [!WARNING]
> - Ignoring HTTP headers and looking only at addresses

---

## Task 7: Tools (Challenging)

**Room Objective:**  
Detect the attacker's tooling itself.

---

### Key Learning

- Detecting the **tool** removes something the attacker invested in
- YARA, antivirus signatures and fuzzy hashing work here
- Replacing a tool takes time, money or skill

---

- Maldoc builders, backdoors, custom EXE and DLL files, password crackers
- Defences: antivirus signatures, detection rules, YARA
- Resources: MalwareBazaar, Malshare, SOC Prime
- **Fuzzy hashing** (e.g. SSDeep) matches files with small differences

---

At this level the rule describes the tool itself and not one build of it. A YARA rule matches strings or byte patterns shared across versions, and fuzzy hashing scores how similar two files are, which catches small edits that break a normal hash.

---

### Q1: What method determines similarity between files?

`Fuzzy Hashing`

> [!NOTE]
> **Explanation:**  
> Unlike normal hashes, small changes keep a similar value.

---

### Q2: What is the alternative name for fuzzy hashes?

`context triggered piecewise hashes`

> [!NOTE]
> **Explanation:**  
> The full name behind the abbreviation CTPH.

---

### Insight

> [!TIP]
> Losing a tool costs the attacker time and money

---

### Common Struggles

> [!WARNING]
> - Writing signatures so specific that they only match one sample

---

## Task 8: TTPs (Tough)

**Room Objective:**  
Detect behaviour, the top of the pyramid.

---

### Key Learning

- **TTPs** = Tactics, Techniques and Procedures
- Detects behaviour regardless of tool or infrastructure
- The hardest thing for an adversary to change

---

TTPs cover every step an adversary takes. Catching a technique such as Pass-the-Hash through Windows event monitoring stops lateral movement and forces the attacker to retrain or give up.

---

Pass-the-Hash shows the idea: whichever tool is used, reusing a hash to authenticate leaves logon events that can be detected. Beating that means finding a different way to move, not just recompiling. MITRE ATT&CK is the usual catalogue for naming these behaviours, covered later in this module.

---

### Q1: How many top level techniques are under Exfiltration (ATT&CK v20.1)?

`10`

> [!NOTE]
> **Explanation:**  
> Counted in the matrix.

---

### Q2: Which commercial remote access tool does Chimera use for C2 and exfiltration?

`Cobalt Strike`

> [!NOTE]
> **Explanation:**  
> Listed on the group's ATT&CK page.

---

### Insight

> [!TIP]
> Detect the behaviour and the tool choice stops mattering

---

### Common Struggles

> [!WARNING]
> - Treating behaviour detections as too hard and never starting

---

## Task 9: Practical

**Room Objective:**  
Place prompts into the correct tiers.

---

### Key Learning

- Sorting examples into tiers tests whether I understand the "why"
- Hashes and IPs are cheap to change
- Tools and TTPs are costly to change

---

For each item I asked how easily the attacker could swap it. That question places it faster than memorising the list.

---

### Q1: What is the flag?

`THM{PYRAMIDS_COMPLETE}`

> [!NOTE]
> **Explanation:**  
> Awarded when every item was in the right tier.

---

### Insight

> [!TIP]
> Ask what it costs to change, then place it

---

### Common Struggles

> [!WARNING]
> - Mixing up host artefacts with tools

---

## Task 10: Conclusion

### Key Learning

- Aim detections as high up the pyramid as the data allows
- Combine levels for coverage
- Review detections as attackers adapt

---

Exercise suggested by the room: pick an APT, collect its indicators and ask where each detection sits on the pyramid.

---

The levels work together. Hashes and IPs give fast, cheap coverage today, while artefact, tool and TTP detections keep working after the attacker moves.

---

### Insight

> [!TIP]
> Low levels buy time, high levels change the attacker's plans

---

### Common Struggles

> [!WARNING]
> - Dropping the simple indicators because they are low on the pyramid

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

> [!IMPORTANT]
> - Block cheap indicators quickly, but do not stop there
> - Map findings to ATT&CK to build durable detections
