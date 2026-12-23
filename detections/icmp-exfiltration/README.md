# Large Outbound ICMP Echo Requests

**Rule:** [icmp-exfiltration.rules](icmp-exfiltration.rules) (Snort 2.9)  
**Status:** Untested, not run against real logs  
**Syntax check:** Loaded by `snort -T` (Snort 2.9.20, which warns that in-rule `threshold` is deprecated) and alerted on a hand-built test capture. That is synthetic traffic, so the rule stays untested  
**MITRE ATT&CK:** [T1048.003 Exfiltration Over Unencrypted Non-C2 Protocol](https://attack.mitre.org/techniques/T1048/003/), [T1095 Non-Application Layer Protocol](https://attack.mitre.org/techniques/T1095/)  
**Log source:** Network traffic: ICMP, on a sensor at the network edge

---

## What It Detects

Five or more echo requests with more than 64 bytes of data leaving the network from one host within a minute. Default pings on Windows and Linux carry 32 and 56 bytes.

## Test Results

- No public capture of ICMP exfiltration was found. The only traffic it has matched is a hand-built capture

## Likely False Positives

- Path MTU testing and troubleshooting with large pings
- Network monitoring tools that use bigger payloads

## What It Misses

- Data sent in chunks of 64 bytes or less
- Data carried in echo replies or other ICMP types

## Source Writeups

- [Data Exfiltration Detection](../../tryhackme/modules/SOC-Level-1/07-network-security-monitoring/03-Data-Exfiltration-Detection/README.md)
- [Snort](../../tryhackme/modules/SOC-Level-1/07-network-security-monitoring/06-Snort/README.md)
