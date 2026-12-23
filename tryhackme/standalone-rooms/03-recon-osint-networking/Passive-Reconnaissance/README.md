<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-03-recon-osint-networking-passive-reconnaissance.svg" alt="Passive Reconnaissance banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Passive Reconnaissance

**Path:** Stand-alone room (Network Security)  
**Module Type:** Hands-on (public data only)  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/passiverecon"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735574284071" width="110" alt="Passive Reconnaissance room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/passiverecon"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Passive reconnaissance gathers intelligence from public sources without sending traffic to the target. The room covers WHOIS and RDAP, DNS queries, subdomain discovery and Shodan.

> **If the target cannot log it, you can still be learning a great deal about it.**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Scope | ✔ |
| 2 | Passive vs Active | Definitions | ✔ |
| 3 | WHOIS | Registration data | ✔ |
| 4 | nslookup and dig | DNS records | ✔ |
| 5 | DNSDumpster | Subdomains and CT logs | ✔ |
| 6 | Shodan | Exposed services | ✔ |
| 7 | Summary | Reference | ✔ |

---

# Key Concepts Covered (Module-Level)

- Passive versus active
- WHOIS fields and RDAP
- DNS record types
- Certificate Transparency
- Device search engines
- Monitoring your own footprint

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Domain")
        n1("WHOIS")
        n2("DNS records")
        n0 --> n1
        n1 --> n2
    end
    subgraph r1[" "]
        direction LR
        n3("Certificate logs")
        n4("Device search engines")
        n5("Attack surface map")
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
  root((Passive Reconnaissance))
    Introduction
      Scope
    Passive vs Active
      Definitions
    WHOIS
      Registration data
    nslookup and dig
      DNS records
    DNSDumpster
      Subdomains and CT logs
    Shodan
      Exposed services
    Summary
      Reference
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### Objectives and Access Note

The room aims at registration lookups, DNS queries, subdomain discovery and exposed service search, all against public data about TryHackMe's own domains. It needs working internet access, so free users must connect over VPN for the web lookups.

---

### Q1: Start the AttackBox

No answer needed.

---

## Task 2: Passive Versus Active Recon

### Key Learning

| Passive | Active |
|---------|--------|
| Public DNS, CT logs, job adverts, press, paste sites, Shodan/Censys, public code | Pings, port scans, fuzzing, social engineering, physical visits |
| No interaction with the target | Can be logged, detected, blocked; needs authorisation |

Talking to an employee is active reconnaissance even without a packet.

---

### Two Readers of the Same Data

An attacker uses recon to find weaknesses; a defender uses the same sources to learn what an attacker can discover and reduce it. Reconnaissance is an early phase in both the Cyber Kill Chain and the Unified Kill Chain. Organisations increasingly monitor their own footprint with Shodan or Censys alerts and certificate watchers.

---

### Q1: Browsing the company's Facebook page for names (A/P)?

P

### Q2: Pinging the web server (A/P)?

A

### Q3: Social engineering their IT admin at a party (A/P)?

A

### Insight

> [!TIP]
> The line is engagement with the target, not use of technology.

---

## Task 3: Whois

**Room Objective:**  
Read domain registration data.

### Key Learning

WHOIS (RFC 3912, TCP 43) gives registrar, registrant details (usually redacted), creation, update and expiry dates, name servers, status codes such as `clientTransferProhibited`, and abuse contacts. For generic TLDs it was sunset in January 2025 in favour of **RDAP**: HTTPS, structured JSON, better privacy controls. whoxy gives history.

---

### Using Registration Data Without Personal Details

Privacy rules mean names and addresses are usually withheld, but the remaining fields still help. The registrar suggests how a registrar-themed phishing mail might look, name servers show who hosts DNS, status codes show whether transfers are locked, and historical records can reveal past ownership or migrations. RDAP's JSON is easier to script than free-text WHOIS output.

---

### A Reading Order for a Lookup

Check the registrar, then the dates, then name servers, then status. Together they say how old the domain is, who manages it, where DNS is hosted and how well it is protected against transfer. A very recent creation date on a domain imitating a brand is a common phishing sign; that last point is my own defensive application.

---

### Q1: When was TryHackMe.com registered?

20180705

### Q2: Registrar?

namecheap.com

### Q3: Name server company?

cloudflare.com

### Insight

> [!TIP]
> Expiry dates help attackers time renewal-themed phishing.

---

## Task 4: nslookup and dig

**Room Objective:**  
Query public resolvers.

### Key Learning

| Type | Returns |
|------|---------|
| A / AAAA | IPv4 / IPv6 |
| CNAME | Alias |
| MX | Mail servers (lower number = higher priority) |
| SOA | Primary server and zone serial |
| TXT | SPF, DKIM, DMARC, verification |

`dig` is preferred: cleaner output and TTLs. Cached answers show as non-authoritative.

```bash
whois example.com
dig @1.1.1.1 example.com MX
dig example.com TXT
nslookup -type=A example.com
```

---

### Authoritative and Cached Answers

Each domain's records live on authoritative servers, configured by the owner. Public resolvers cache them for the TTL, so their replies are labelled non-authoritative. The SOA serial number tells secondary servers when to copy the zone again. Querying a public resolver keeps your traffic away from the target's own servers. Where addresses belong to a CDN, they may front many services and fall outside scope.

---

### Email Records Tell a Story

MX records show which provider handles mail. TXT records carry the sender policy and domain verification strings, which often reveal which third-party services the organisation uses. Unexpected new MX or TXT entries can indicate takeover or misconfiguration, so defenders watch for changes.

---

### Q1: Flag in the TXT records of thmlabs.com?

THM{a5b83929888ed36acb0272971e438d78}

### Common Struggles

> [!WARNING]
> - Querying only A records and missing information in TXT

---

## Task 5: DNSDumpster

**Room Objective:**  
Find names you did not know.

### Key Learning

DNS lookups only resolve names you already have. DNSDumpster aggregates public data (no brute force). **Certificate Transparency** logs (crt.sh, `%.example.com`) list certificate names and are the most productive passive source; Censys, SecurityTrails and Subfinder help too. Forgotten subdomains expose old CMSs and dev panels.

---

### Why Forgotten Subdomains Matter

Old test hosts, development panels and shadow IT tend to be unpatched and unwatched. Certificate logs reveal them because every publicly trusted certificate is recorded with its names, often producing far more results than aggregators. The free service can be overloaded, so cross-check with another front end. A DNS record pointing at a service no longer in use risks subdomain takeover.

---

### Aggregators Versus Logs

DNSDumpster combines cached search data, zone transfer databases and certificate records and graphs the relationships between names, addresses and mail servers. Certificate logs are narrower in kind but usually far larger in results.

---

### Q1: One of the top three Services/Banners entries for tryhackme.com?

nginx/1.29.1

### Insight

> [!TIP]
> Every public certificate announces the hostname. Internal naming leaks this way.

---

## Task 6: Shodan.io

**Room Objective:**  
Find exposed services without scanning.

### Key Learning

Shodan scans continuously and indexes banners: IP, ASN, provider, location, ports, versions, tags. Filters: `hostname:`, `org:`, `port:`, `country:`, `product:`.

---

### Reading a Shodan Host Page

It shows address and network owner, hosting provider, location, open ports with banners and tags such as CDN or possible vulnerability. A version-based vulnerability tag is a lead to verify, not proof.

---

### Complementary Engines

Censys offers similar host and certificate data and is useful for cross-checking. Filters narrow by hostname, organisation, port, country or detected component.

---

### Q1: Top country for public Apache servers?

United States

### Q2: Third most common Apache port?

8080

### Q3: Most common nginx port?

80

> [!NOTE]
> **Explanation:** Read from the facet panels at the time; such figures drift.

---

## Task 7: Summary

---

### Limits of Passive Data

Results change as addresses rotate and records are redacted, and a quiet method does not remove the need to stay within an authorised scope.

---

### Q1: Note the points and syntax

No answer needed.

---

# Tools / Technologies Introduced

- whois, RDAP, dig, nslookup, DNSDumpster, crt.sh, Shodan, Censys

---

# Cheat Sheet

| Goal | Where |
|------|-------|
| Ownership and dates | whois / RDAP |
| Mail and TXT | dig |
| Subdomains | crt.sh |
| Exposed services | Shodan |

---

# Reflection

The same searches tell a defender what an attacker already knows.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Watch CT logs for unexpected certificates and look-alike names
> - Set exposure alerts on your own address ranges
> - Remove dangling DNS records
