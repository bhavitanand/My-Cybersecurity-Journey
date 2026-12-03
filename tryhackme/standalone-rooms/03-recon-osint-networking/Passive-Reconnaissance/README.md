# TryHackMe Room: Passive Reconnaissance

**Path:** Stand-alone room (Network Security)  
**Module Type:** Hands-on (public data only)  
**Difficulty:** Easy  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 1: Introduction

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

### Q1: Browsing the company's Facebook page for names (A/P)?

P

### Q2: Pinging the web server (A/P)?

A

### Q3: Social engineering their IT admin at a party (A/P)?

A

### Insight

The line is engagement with the target, not use of technology.

---

## Task 3: Whois

**Room Objective:**  
Read domain registration data.

### Key Learning

WHOIS (RFC 3912, TCP 43) gives registrar, registrant details (usually redacted), creation, update and expiry dates, name servers, status codes such as `clientTransferProhibited`, and abuse contacts. For generic TLDs it was sunset in January 2025 in favour of **RDAP**: HTTPS, structured JSON, better privacy controls. whoxy gives history.

### Q1: When was TryHackMe.com registered?

20180705

### Q2: Registrar?

namecheap.com

### Q3: Name server company?

cloudflare.com

### Insight

Expiry dates help attackers time renewal-themed phishing.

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

### Q1: Flag in the TXT records of thmlabs.com?

THM{a5b83929888ed36acb0272971e438d78}

### Common Struggles

- Querying only A records and missing information in TXT

---

## Task 5: DNSDumpster

**Room Objective:**  
Find names you did not know.

### Key Learning

DNS lookups only resolve names you already have. DNSDumpster aggregates public data (no brute force). **Certificate Transparency** logs (crt.sh, `%.example.com`) list certificate names and are the most productive passive source; Censys, SecurityTrails and Subfinder help too. Forgotten subdomains expose old CMSs and dev panels.

### Q1: One of the top three Services/Banners entries for tryhackme.com?

nginx/1.29.1

### Insight

Every public certificate announces the hostname. Internal naming leaks this way.

---

## Task 6: Shodan.io

**Room Objective:**  
Find exposed services without scanning.

### Key Learning

Shodan scans continuously and indexes banners: IP, ASN, provider, location, ports, versions, tags. Filters: `hostname:`, `org:`, `port:`, `country:`, `product:`.

### Q1: Top country for public Apache servers?

United States

### Q2: Third most common Apache port?

8080

### Q3: Most common nginx port?

80

**Explanation:** Read from the facet panels at the time; such figures drift.

---

## Task 7: Summary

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

- Watch CT logs for unexpected certificates and look-alike names
- Set exposure alerts on your own address ranges
- Remove dangling DNS records
