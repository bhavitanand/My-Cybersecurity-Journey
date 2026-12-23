# DNS Tunnelling With Long Query Labels

**Rule:** [dns-tunnelling.rules](dns-tunnelling.rules) (Snort 2.9)  
**Status:** Run against public captures, catches two of three tunnelling tools  
**Syntax check:** Loaded by Snort 2.9.20, which warns that in-rule `threshold` is deprecated  
**MITRE ATT&CK:** [T1071.004 Application Layer Protocol: DNS](https://attack.mitre.org/techniques/T1071/004/), [T1048.003 Exfiltration Over Unencrypted Non-C2 Protocol](https://attack.mitre.org/techniques/T1048/003/)  
**Log source:** Network traffic: DNS over UDP port 53, on a sensor placed where client queries are visible

---

## What It Detects

DNS queries whose first label is 40 characters or longer, at least 20 of them from one host within a minute. Data hidden in subdomains produces many long queries in a row.

## Test Results

- dnscat2 (CNAME queries): alerts
- iodine (A queries): first version raised nothing, because iodine puts bytes in labels that the pattern did not allow. Alerts after the fix
- dns2tcp (KEY queries): **missed**, as most of its labels are short
- Normal traffic capture with 15,000 queries: no alerts

Data: [DNS tunnel captures](https://github.com/ggyggy666/DNS-Tunnel-Datasets)

## Likely False Positives

- Antivirus and reputation services that look up hashes over DNS
- Some content delivery networks and telemetry with long generated names

## What It Misses

- Tunnels that use short labels, or carry data in TXT, KEY or NULL answers only
- Slow tunnels under 20 queries a minute
- DNS over TCP, DNS over TLS and DNS over HTTPS

## Source Writeups

- [Data Exfiltration Detection](../../tryhackme/modules/SOC-Level-1/07-network-security-monitoring/03-Data-Exfiltration-Detection/README.md)
- [Snort](../../tryhackme/modules/SOC-Level-1/07-network-security-monitoring/06-Snort/README.md)
