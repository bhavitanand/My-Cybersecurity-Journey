<!-- viz:banner -->
<p align="center">
  <img src="../../../assets/banners/tryhackme-modules-soc-level-1.svg" alt="SOC Level 1 — TryHackMe Journey banner" width="100%">
</p>
<!-- /viz:banner -->

# SOC Level 1 — TryHackMe Journey

This section documents my structured progression through the **TryHackMe SOC Level 1 pathway**, focused on the day to day work of a **junior SOC analyst**.

The goal of this journey is to build on my foundation for:

**SOC Analyst → Threat Detection → DFIR (Digital Forensics & Incident Response)**

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/socroleinblueteam"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1756302396554" width="40" alt="SOC Role in Blue Team" title="SOC Role in Blue Team"></a>
  <a href="https://tryhackme.com/room/humansattackvectors"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1753199356963" width="40" alt="Humans as Attack Vectors" title="Humans as Attack Vectors"></a>
  <a href="https://tryhackme.com/room/systemsattackvectors"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1753706422658" width="40" alt="Systems as Attack Vectors" title="Systems as Attack Vectors"></a>
  <a href="https://tryhackme.com/room/socl1alerttriage"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1744124438599" width="40" alt="SOC L1 Alert Triage" title="SOC L1 Alert Triage"></a>
  <a href="https://tryhackme.com/room/socl1alertreporting"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1743518414935" width="40" alt="SOC L1 Alert Reporting" title="SOC L1 Alert Reporting"></a>
  <a href="https://tryhackme.com/room/socworkbookslookups"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1743518808955" width="40" alt="SOC Workbooks and Lookups" title="SOC Workbooks and Lookups"></a>
  <a href="https://tryhackme.com/room/socmetricsobjectives"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1743519663017" width="40" alt="SOC Metrics and Objectives" title="SOC Metrics and Objectives"></a>
  <a href="https://tryhackme.com/room/introductiontoedrs"><img src="https://cdn-images.tryhackme.com/room-icons/f90bca871d79eae64a3ebebc4e68ab62989c77d93523f3871dc893a1d5706792.6645aa8c024f7893371eb7ac-1753204708163" width="40" alt="Introduction to EDR" title="Introduction to EDR"></a>
  <a href="https://tryhackme.com/room/introtosiem"><img src="https://cdn-images.tryhackme.com/room-icons/introtosiem-1785241446199.png" width="40" alt="Introduction to SIEM" title="Introduction to SIEM"></a>
  <a href="https://tryhackme.com/room/splunk101"><img src="https://cdn-images.tryhackme.com/room-icons/2cc38529b8c7c0fa0207c71dcb8f990c.png" width="40" alt="Splunk: The Basics" title="Splunk: The Basics"></a>
  <a href="https://tryhackme.com/room/investigatingwithelk101"><img src="https://cdn-images.tryhackme.com/room-icons/206122f33d716948bfb0ff1248467d95.png" width="40" alt="Elastic Stack: The Basics" title="Elastic Stack: The Basics"></a>
  <a href="https://tryhackme.com/room/soar"><img src="https://cdn-images.tryhackme.com/room-icons/6645aa8c024f7893371eb7ac-1761832433589" width="40" alt="Introduction to SOAR" title="Introduction to SOAR"></a>
  <a href="https://tryhackme.com/room/pyramidofpainax"><img src="https://cdn-images.tryhackme.com/room-icons/ec7948465f169b0a00f13fda2711c909.png" width="40" alt="Pyramid Of Pain" title="Pyramid Of Pain"></a>
  <a href="https://tryhackme.com/room/cyberkillchainzmt"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735573085552" width="40" alt="Cyber Kill Chain" title="Cyber Kill Chain"></a>
  <a href="https://tryhackme.com/room/unifiedkillchain"><img src="https://cdn-images.tryhackme.com/room-icons/f41ca18ac58ffaae35cc78ba615f238d.png" width="40" alt="Unified Kill Chain" title="Unified Kill Chain"></a>
  <a href="https://tryhackme.com/room/mitre"><img src="https://cdn-images.tryhackme.com/room-icons/2aade89334d1b77f209834edba7853dc.png" width="40" alt="MITRE" title="MITRE"></a>
  <a href="https://tryhackme.com/room/summit"><img src="https://cdn-images.tryhackme.com/room-icons/fb90373dc2178d4f9488137963e64dab.png" width="40" alt="Summit" title="Summit"></a>
  <a href="https://tryhackme.com/room/eviction"><img src="https://cdn-images.tryhackme.com/room-icons/3876cf0f59c5cf8a0b2aca32aef074da.png" width="40" alt="Eviction" title="Eviction"></a>
  <a href="https://tryhackme.com/room/phishingemails1tryoe"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735575404083" width="40" alt="Phishing Analysis Fundamentals" title="Phishing Analysis Fundamentals"></a>
  <a href="https://tryhackme.com/room/phishingemails2rytmuv"><img src="https://cdn-images.tryhackme.com/room-icons/dcee6ebae40a07669dbec48b3c7f0a61.png" width="40" alt="Phishing Emails in Action" title="Phishing Emails in Action"></a>
  <a href="https://tryhackme.com/room/phishingemails3tryoe"><img src="https://cdn-images.tryhackme.com/room-icons/61adfe21eb3761975c4bc2e5090688cb.png" width="40" alt="Phishing Analysis Tools" title="Phishing Analysis Tools"></a>
  <a href="https://tryhackme.com/room/phishingemails4gkxh"><img src="https://cdn-images.tryhackme.com/room-icons/31b1029c54838c4a8dfc2e84057aac33.png" width="40" alt="Phishing Prevention" title="Phishing Prevention"></a>
  <a href="https://tryhackme.com/room/phishingemails5fgjlzxc"><img src="https://cdn-images.tryhackme.com/room-icons/808fb6095e5b1b6ead138077732c725d.png" width="40" alt="The Greenholt Phish" title="The Greenholt Phish"></a>
  <a href="https://tryhackme.com/room/snappedphishingline"><img src="https://cdn-images.tryhackme.com/room-icons/2744ff6e0642617d15b7e866a189531a.png" width="40" alt="Snapped Phish-ing Line" title="Snapped Phish-ing Line"></a>
  <a href="https://tryhackme.com/room/networktrafficbasics"><img src="https://cdn-images.tryhackme.com/room-icons/66c44fd9733427ea1181ad58-1759484406222" width="40" alt="Network Traffic Basics" title="Network Traffic Basics"></a>
  <a href="https://tryhackme.com/room/wiresharkthebasics"><img src="https://cdn-images.tryhackme.com/room-icons/wiresharkthebasics-1785241455534.png" width="40" alt="Wireshark: The Basics" title="Wireshark: The Basics"></a>
  <a href="https://tryhackme.com/room/wiresharkpacketoperations"><img src="https://cdn-images.tryhackme.com/room-icons/bb24ef2ae686b98e2866cd72feac969b.png" width="40" alt="Wireshark: Packet Operations" title="Wireshark: Packet Operations"></a>
  <a href="https://tryhackme.com/room/wiresharktrafficanalysis"><img src="https://cdn-images.tryhackme.com/room-icons/ec22eb00622388bc863f9c19e8606f0e.png" width="40" alt="Wireshark: Traffic Analysis" title="Wireshark: Traffic Analysis"></a>
  <a href="https://tryhackme.com/room/networkminer"><img src="https://cdn-images.tryhackme.com/room-icons/12c08a0eb8d125e22e5f93f59fdb01ea.png" width="40" alt="NetworkMiner" title="NetworkMiner"></a>
  <a href="https://tryhackme.com/room/networksecurityessentials"><img src="https://cdn-images.tryhackme.com/room-icons/5e8dd9a4a45e18443162feab-1758766484482" width="40" alt="Network Security Essentials" title="Network Security Essentials"></a>
  <a href="https://tryhackme.com/room/networkdiscoverydetection"><img src="https://cdn-images.tryhackme.com/room-icons/61306d87a330ed00419e22e7-1757355846285" width="40" alt="Network Discovery Detection" title="Network Discovery Detection"></a>
  <a href="https://tryhackme.com/room/dataexfildetection"><img src="https://cdn-images.tryhackme.com/room-icons/5e8dd9a4a45e18443162feab-1759389377011" width="40" alt="Data Exfiltration Detection" title="Data Exfiltration Detection"></a>
  <a href="https://tryhackme.com/room/mitmdetection"><img src="https://cdn-images.tryhackme.com/room-icons/5e8dd9a4a45e18443162feab-1759866279169" width="40" alt="Man-in-the-Middle Detection" title="Man-in-the-Middle Detection"></a>
  <a href="https://tryhackme.com/room/idsfundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/1773417036283-idsfundamentals.png" width="40" alt="IDS Fundamentals" title="IDS Fundamentals"></a>
  <a href="https://tryhackme.com/room/snort"><img src="https://cdn-images.tryhackme.com/room-icons/232979a675e1dd0f567ea004d1996e84.png" width="40" alt="Snort" title="Snort"></a>
  <a href="https://tryhackme.com/room/websecurityessentials"><img src="https://cdn-images.tryhackme.com/room-icons/616945d482ef350052080da1-1754137091145" width="40" alt="Web Security Essentials" title="Web Security Essentials"></a>
  <a href="https://tryhackme.com/room/detectingwebattacks"><img src="https://cdn-images.tryhackme.com/room-icons/616945d482ef350052080da1-1755223770698" width="40" alt="Detecting Web Attacks" title="Detecting Web Attacks"></a>
  <a href="https://tryhackme.com/room/detectingwebshells"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1753976128847" width="40" alt="Detecting Web Shells" title="Detecting Web Shells"></a>
  <a href="https://tryhackme.com/room/detectingwebddos"><img src="https://cdn-images.tryhackme.com/room-icons/616945d482ef350052080da1-1756793504842" width="40" alt="Detecting Web DDoS" title="Detecting Web DDoS"></a>
  <a href="https://tryhackme.com/room/windowsloggingforsoc"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1748608724312" width="40" alt="Windows Logging for SOC" title="Windows Logging for SOC"></a>
  <a href="https://tryhackme.com/room/windowsthreatdetection1"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1748645184305" width="40" alt="Windows Threat Detection 1" title="Windows Threat Detection 1"></a>
  <a href="https://tryhackme.com/room/windowsthreatdetection2"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1749505713793" width="40" alt="Windows Threat Detection 2" title="Windows Threat Detection 2"></a>
  <a href="https://tryhackme.com/room/windowsthreatdetection3"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1750696925605" width="40" alt="Windows Threat Detection 3" title="Windows Threat Detection 3"></a>
  <a href="https://tryhackme.com/room/linuxloggingforsoc"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1757000500308" width="40" alt="Linux Logging for SOC" title="Linux Logging for SOC"></a>
  <a href="https://tryhackme.com/room/linuxthreatdetection1"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1757085920858" width="40" alt="Linux Threat Detection 1" title="Linux Threat Detection 1"></a>
  <a href="https://tryhackme.com/room/linuxthreatdetection2"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1757085948571" width="40" alt="Linux Threat Detection 2" title="Linux Threat Detection 2"></a>
  <a href="https://tryhackme.com/room/linuxthreatdetection3"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1757950688763" width="40" alt="Linux Threat Detection 3" title="Linux Threat Detection 3"></a>
  <a href="https://tryhackme.com/room/malwareclassification"><img src="https://cdn-images.tryhackme.com/room-icons/66264cef7bba67a6bbbe7179-1756704997133" width="40" alt="Malware Classification" title="Malware Classification"></a>
  <a href="https://tryhackme.com/room/intromalwareanalysis"><img src="https://cdn-images.tryhackme.com/room-icons/9b79084a1041cc0acf8c736bb32a1543.png" width="40" alt="Intro to Malware Analysis" title="Intro to Malware Analysis"></a>
  <a href="https://tryhackme.com/room/livingoffthelandattacks"><img src="https://cdn-images.tryhackme.com/room-icons/66264cef7bba67a6bbbe7179-1761176033485" width="40" alt="Living Off the Land Attacks" title="Living Off the Land Attacks"></a>
  <a href="https://tryhackme.com/room/shadowtrace"><img src="https://cdn-images.tryhackme.com/room-icons/66264cef7bba67a6bbbe7179-1759949308464" width="40" alt="Shadow Trace" title="Shadow Trace"></a>
  <a href="https://tryhackme.com/room/cyberthreatintel"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735575216267" width="40" alt="Intro to Cyber Threat Intel" title="Intro to Cyber Threat Intel"></a>
  <a href="https://tryhackme.com/room/fileandhashthreatintel"><img src="https://cdn-images.tryhackme.com/room-icons/5fc2847e1bbebc03aa89fbf2-1754051466692" width="40" alt="File and Hash Threat Intel" title="File and Hash Threat Intel"></a>
  <a href="https://tryhackme.com/room/ipanddomainthreatintel"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1780423439712" width="40" alt="IP and Domain Threat Intel" title="IP and Domain Threat Intel"></a>
  <a href="https://tryhackme.com/room/invite-only"><img src="https://cdn-images.tryhackme.com/room-icons/5fc2847e1bbebc03aa89fbf2-1757474827465" width="40" alt="Invite Only" title="Invite Only"></a>
  <a href="https://tryhackme.com/room/loganalysiswithsiem"><img src="https://cdn-images.tryhackme.com/room-icons/674d9727a22822c1eb46cb31-1755722165142" width="40" alt="Log Analysis with SIEM" title="Log Analysis with SIEM"></a>
  <a href="https://tryhackme.com/room/alerttriagewithsplunk"><img src="https://cdn-images.tryhackme.com/room-icons/674d9727a22822c1eb46cb31-1760348096268" width="40" alt="Alert Triage With Splunk" title="Alert Triage With Splunk"></a>
  <a href="https://tryhackme.com/room/alerttriagewithelastic"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1760377023732" width="40" alt="Alert Triage With Elastic" title="Alert Triage With Elastic"></a>
  <a href="https://tryhackme.com/room/itsybitsy"><img src="https://cdn-images.tryhackme.com/room-icons/be84f26c22e5a051fc003dba5ed3dcd4.png" width="40" alt="ItsyBitsy" title="ItsyBitsy"></a>
  <a href="https://tryhackme.com/room/benign"><img src="https://cdn-images.tryhackme.com/room-icons/43027f83fddeab1e7b9d5642fc876390.png" width="40" alt="Benign" title="Benign"></a>
  <a href="https://tryhackme.com/room/tempestincident"><img src="https://cdn-images.tryhackme.com/room-icons/ccd979ea52c4ba31ff75fd941a7c988e.png" width="40" alt="Tempest" title="Tempest"></a>
  <a href="https://tryhackme.com/room/boogeyman1"><img src="https://cdn-images.tryhackme.com/room-icons/5deeb1b1d851a202791d199d56778720.png" width="40" alt="Boogeyman 1" title="Boogeyman 1"></a>
  <a href="https://tryhackme.com/room/boogeyman2"><img src="https://cdn-images.tryhackme.com/room-icons/2fb0a9b7f813718a338cbc765071c7e7.png" width="40" alt="Boogeyman 2" title="Boogeyman 2"></a>
  <a href="https://tryhackme.com/room/boogeyman3"><img src="https://cdn-images.tryhackme.com/room-icons/fcaf0ba32b5d1904a428fbc17d297a65.png" width="40" alt="Boogeyman 3" title="Boogeyman 3"></a>
</p>
<!-- /viz:icons -->

---

# Overview

This pathway takes a learner from **security foundations to full incident investigations**, covering:

- SOC roles, triage and reporting  
- EDR, SIEM and SOAR  
- Cyber defence frameworks  
- Phishing analysis  
- Network traffic analysis and monitoring  
- Web, Windows and Linux monitoring  
- Malware concepts and threat intelligence  
- SIEM triage and capstone investigations  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Blue Team Introduction")
        n1("SOC Team Internals")
        n2("Core SOC Solutions")
        n3("Cyber Defence Frameworks")
        n0 --> n1
        n1 --> n2
        n2 --> n3
    end
    subgraph r1[" "]
        direction LR
        n4("Phishing Analysis")
        n5("Network Traffic Analysis")
        n6("Network Security Monitoring")
        n7("Web Security Monitoring")
        n4 --> n5
        n5 --> n6
        n6 --> n7
    end
    subgraph r2[" "]
        direction LR
        n8("Windows Security Monitoring")
        n9("Linux Security Monitoring")
        n10("Malware Concepts for SOC")
        n11("Threat Analysis Tools")
        n8 --> n9
        n9 --> n10
        n10 --> n11
    end
    subgraph r3[" "]
        direction LR
        n12("SIEM Triage for SOC")
        n13("SOC Level 1 Capstone Challenges")
        n12 --> n13
    end
    r0 --> r1
    r1 --> r2
    r2 --> r3
    style r0 fill:transparent,stroke:transparent
    style r1 fill:transparent,stroke:transparent
    style r2 fill:transparent,stroke:transparent
    style r3 fill:transparent,stroke:transparent
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c0
    class n2 c1
    class n3 c1
    class n4 c2
    class n5 c2
    class n6 c2
    class n7 c3
    class n8 c3
    class n9 c3
    class n10 c4
    class n11 c4
    class n12 c5
    class n13 c5
```

---
<!-- /viz:diagram -->

# Modules Covered

---

### 01 — Blue Team Introduction  
[`01-blue-team-introduction`](./01-blue-team-introduction)

- Where the SOC sits in a company  
- How people and systems are attacked, and how to defend them  

---

### 02 — SOC Team Internals  
[`02-soc-team-internals`](./02-soc-team-internals)

- Alert triage, reporting and escalation  
- Workbooks, lookups and SOC metrics  

---

### 03 — Core SOC Solutions  
[`03-core-soc-solutions`](./03-core-soc-solutions)

- EDR and SIEM  
- Splunk, Elastic and SOAR basics  

---

### 04 — Cyber Defence Frameworks  
[`04-cyber-defence-frameworks`](./04-cyber-defence-frameworks)

- Frameworks for describing and disrupting attacks  

---

### 05 — Phishing Analysis  
[`05-phishing-analysis`](./05-phishing-analysis)

- Email headers, bodies and attachments  
- Phishing prevention  

---

### 06 — Network Traffic Analysis  
[`06-network-traffic-analysis`](./06-network-traffic-analysis)

- Capturing and analysing traffic  
- Wireshark and NetworkMiner  

---

### 07 — Network Security Monitoring  
[`07-network-security-monitoring`](./07-network-security-monitoring)

- Perimeter logs, scanning and exfiltration  
- MITM and IDS  

---

### 08 — Web Security Monitoring  
[`08-web-security-monitoring`](./08-web-security-monitoring)

- Web attacks and web shells  
- Denial of service  

---

### 09 — Windows Security Monitoring  
[`09-windows-security-monitoring`](./09-windows-security-monitoring)

- Windows logging  
- Detecting the attack chain  

---

### 10 — Linux Security Monitoring  
[`10-linux-security-monitoring`](./10-linux-security-monitoring)

- Linux logs and auditd  
- Detecting the attack chain  

---

### 11 — Malware Concepts for SOC  
[`11-malware-concepts-for-soc`](./11-malware-concepts-for-soc)

- Malware types and basic analysis  
- Living off the land  

---

### 12 — Threat Analysis Tools  
[`12-threat-analysis-tools`](./12-threat-analysis-tools)

- Threat intelligence for files, IPs and domains  

---

### 13 — SIEM Triage for SOC  
[`13-siem-triage-for-soc`](./13-siem-triage-for-soc)

- Alert investigation in Splunk and Elastic  

---

### 14 — Capstone Challenges  
[`14-capstone-challenges`](./14-capstone-challenges)

- Tempest and the Boogeyman series  

---

# Key Skills Developed

### Monitoring and Triage

- Alert triage, reporting and escalation  
- SIEM searching and correlation  
- True and false positive decisions  

---

### Threat Detection

- Phishing, network and web attack detection  
- Windows and Linux attack chain detection  
- Threat intelligence enrichment  

---

### DFIR (Digital Forensics & Incident Response)

- Packet, log and memory analysis  
- Process tree and timeline reconstruction  
- IOC extraction  

---

# Tools & Technologies

- Splunk, Elastic and Kibana  
- Wireshark, Tshark, NetworkMiner, Brim  
- Snort  
- Sysmon, Event Viewer, auditd  
- Volatility, olevba, Remnux  
- CyberChef, VirusTotal  
- EvtxECmd, Timeline Explorer, jq  

---

# Learning Approach

This journey is built around:

- **Concept → Practice → Documentation**
- Hands-on labs (TryHackMe)
- Structured GitHub writeups
- Focus on **real-world relevance**

---

# Career Alignment

This pathway is intentionally aligned with:

- **SOC Analyst (Tier 1 / Tier 2)**  
- **Threat Detection & Monitoring**  
- **Digital Forensics & Incident Response (DFIR)**  
