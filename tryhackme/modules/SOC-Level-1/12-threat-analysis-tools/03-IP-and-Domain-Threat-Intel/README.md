<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-12-threat-analysis-tools-03-ip-and-domain-threat-intel.svg" alt="IP and Domain Threat Intel banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: IP and Domain Threat Intel

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Network Indicator Enrichment)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/ipanddomainthreatintel"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1780423439712" width="110" alt="IP and Domain Threat Intel room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/ipanddomainthreatintel"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room enriches **domains and IP addresses** to decide whether they are malicious and what role they play.

It covers:

- DNS records and domain age
- ASNs and geolocation
- Exposed services and certificates
- VPN detection
- An infrastructure challenge

> Correlate several sources instead of trusting **one verdict**

Indicators are defanged. Intelligence changes quickly, so the answers come from the room's exported reports.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Domain Enrichment | DNS and WHOIS | ✔ |
| 3 | IP Enrichment | Reputation and ASN | ✔ |
| 4 | Service Exposure | Shodan and Censys | ✔ |
| 5 | VPN Detection | Anonymised logins | ✔ |
| 6 | Challenge | Attacker infrastructure | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- A, AAAA and TXT records, WHOIS and RDAP
- CDN abuse, typosquatting and IDN tricks
- AS types
- Banners and TLS certificates

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Domain or IP")
        n1("DNS records")
        n2("WHOIS and RDAP")
        n0 --> n1
        n1 --> n2
    end
    subgraph r1[" "]
        direction LR
        n3("AS and hosting")
        n4("Banners and certificates")
        n5("Verdict")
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
  root((IP and Domain Threat Intel))
    Introduction
      Room goals
    Domain Enrichment
      DNS and WHOIS
    IP Enrichment
      Reputation and ASN
    Service Exposure
      Shodan and Censys
    VPN Detection
      Anonymised logins
    Challenge
      Attacker infrastructure
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Domain Enrichment

**Room Objective:**  
Judge a domain from its records.

---

### Key Learning

- Records and registration age describe a domain
- A and TXT records give clues
- WHOIS gives registration date

---

New registrations and empty TXT records are warning signs. An IP in a CDN range says little, because many sites share it. A domain starting `xn--` in Punycode contains non-ASCII characters that may imitate a brand.

---

Resolve it, read the TXT records and check the creation date against the alert time. Attack infrastructure tends to be young.

---

### Q1: Which CDN does the purematrixa[.]com domain use?

`Cloudflare`

> [!NOTE]
> **Explanation:**  
> Its records resolve into Cloudflare.

---

### Q2: According to the report, how old was the domain when the SIEM raised the alert?

`1 days old`

> [!NOTE]
> **Explanation:**  
> Registered just before use.

---

### Insight

> [!TIP]
> A one day old domain in an alert is a strong signal

---

### Common Struggles

> [!WARNING]
> - Treating a CDN address as the real server

---

## Task 3: IP Enrichment

**Room Objective:**  
Identify reputation, owner and location.

---

### Key Learning

- Reputation, ASN and location
- Check abuse reports
- Read community comments

---

Start with AbuseIPDB and VirusTotal, including the comments. Check the AS on BGP.Tools: residential, hosting or cloud. Geolocation is reasonable for country and unreliable for city.

---

The ASN type changes the reading: a hosting provider behind a "user" login is odd, a residential network behind one is expected.

---

### Q1: What country does the malicious IP 2[.]58[.]56[.]50 resolve to?

`Netherlands`

> [!NOTE]
> **Explanation:**  
> From geolocation data.

---

### Q2: What C2 server is hosted behind the IP?

`Remcos`

> [!NOTE]
> **Explanation:**  
> Noted in VirusTotal community comments.

---

### Q3: What Autonomous System does the IP belong to?

`1337 Services GmbH`

> [!NOTE]
> **Explanation:**  
> From the ASN lookup.

---

### Q4: What two tags does BGP.Tools attribute to the ASN?

`Server Hosting, Tor Services`

> [!NOTE]
> **Explanation:**  
> A higher risk profile than a residential network.

---

### Insight

> [!TIP]
> Who owns an address often matters more than where it is

---

### Common Struggles

> [!WARNING]
> - Trusting city level geolocation

---

## Task 4: Service Exposure

**Room Objective:**  
Use scan data on 64[.]89[.]160[.]44.

---

### Key Learning

- Open ports, banners and certificates profile a host
- RDP exposed on a suspect host is notable
- Certificate details can point to tooling

---

Shodan and Censys list open ports and banners. Certificates are worth reading: self-signed, very new or unusually long validity can indicate malicious tooling. Scan data is kept only for a limited time.

---

These can be read from Shodan or Censys without touching the server myself, which keeps the investigation passive.

---

### Q1: What remote access service is exposed?

`RDP`

> [!NOTE]
> **Explanation:**  
> Listed in the scan results.

---

### Q2: How many ports have been identified as open?

`9`

> [!NOTE]
> **Explanation:**  
> Count from the same data.

---

### Q3: What is the name of the active C2 leaked by an exposed service?

`AsyncRAT`

> [!NOTE]
> **Explanation:**  
> Identified from the service details.

---

### Q4: For how many days is the C2 server's certificate valid?

`3935`

> [!NOTE]
> **Explanation:**  
> More than ten years, unusual for a normal website.

---

### Insight

> [!TIP]
> Passive sources avoid tipping off the operator

---

### Common Struggles

> [!WARNING]
> - Scanning attacker infrastructure directly

---

## Task 5: VPN Detection

**Room Objective:**  
Decide whether a normal looking login can be trusted.

---

### Key Learning

- A VPN or proxy makes location unreliable
- Check VPN and proxy databases
- Confirm with the user

---

IP2Proxy and Spur label VPN, proxy and Tor addresses. Behind a VPN, location proves nothing.

---

The right follow up is to confirm with the user and check the device and session history, not to decide from the map.

---

### Q1: A London user logs in from a London IP belonging to Mullvad VPN. Would you raise the alarm and prioritise the alert? (Yea/Nay)

`Yea`

> [!NOTE]
> **Explanation:**  
> The matching location may be chosen on purpose.

---

### Q2: If the IP does not match any VPN provider, would you close the alert as a False Positive? (Yea/Nay)

`Nay`

> [!NOTE]
> **Explanation:**  
> Not being a listed VPN does not clear it, for example a proxy on a compromised home device.

---

### Insight

> [!TIP]
> A matching location is not an alibi

---

### Common Struggles

> [!WARNING]
> - Closing an alert because the country matched

---

## Task 6: Challenge

**Room Objective:**  
Profile the domain raytracingengine[.]com.

---

### Key Learning

- Resolve, locate, date and fingerprint the infrastructure
- Use live tools, then the report
- Record dates with each result

---

Try live tools first, then fall back to the incident report, since attacker infrastructure is short lived.

---

### Q1: What IP does the domain resolve to?

`35[.]188[.]105[.]97`

> [!NOTE]
> **Explanation:**  
> From the DNS data.

---

### Q2: What cloud provider did the attacker use?

`Google Cloud`

> [!NOTE]
> **Explanation:**  
> Owner of the address range.

---

### Q3: What country is the malicious server located in?

`United States`

> [!NOTE]
> **Explanation:**  
> From geolocation.

---

### Q4: When was the malicious domain name created?

`21.02.2026`

> [!NOTE]
> **Explanation:**  
> From WHOIS data.

---

### Q5: According to the exposed service, what is the attack server's OS?

`Linux`

> [!NOTE]
> **Explanation:**  
> Shown by the service banner.

---

### Insight

> [!TIP]
> A reputable cloud provider hosting an address says nothing about the person renting it

---

### Common Struggles

> [!WARNING]
> - Blocking a shared CDN address
> - Trusting city level geolocation
> - Querying live sources after the infrastructure has changed

---

# Tools / Technologies Introduced

- nslookup.io, WHOIS
- AbuseIPDB, VirusTotal, BGP.Tools
- Shodan, Censys, IP2Proxy, Spur

---

# IP and Domain Cheat Sheet

| Order | Check |
|------|-------|
| 1 | Does the domain look like a brand? |
| 2 | Age and reputation |
| 3 | Resolve to IP, is it a CDN? |
| 4 | Owner, location, VPN |
| 5 | Exposed services and certificate |

---

# Reflection

Context decided the verdict more than any single score.

> **Domain → IP → Owner → Services**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Save lookup results with the date, since they change
> - Check proxy and DNS logs for other hosts contacting the indicator
