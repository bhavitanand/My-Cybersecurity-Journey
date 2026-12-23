# TCP SYN Port Scan

**Rule:** [tcp-syn-port-scan.rules](tcp-syn-port-scan.rules) (Snort 2.9)  
**Status:** Run against a public capture, alerts  
**Syntax check:** Loaded by Snort 2.9.20, which warns that in-rule `threshold` is deprecated  
**MITRE ATT&CK:** [T1046 Network Service Discovery](https://attack.mitre.org/techniques/T1046/), [T1595.001 Active Scanning: Scanning IP Blocks](https://attack.mitre.org/techniques/T1595/001/)  
**Log source:** Network traffic: TCP, on a sensor that sees the protected network

---

## What It Detects

One source sending 100 or more connection requests (SYN only) into the protected network within ten seconds. An internal source matters far more than an external one.

## Test Results

- SYN scan capture: one alert, naming the scanning host
- The capture scans an outside host, so `HOME_NET` was set to that host's range

Data: [`synscan.pcapng` (chrissanders/packets)](https://github.com/chrissanders/packets)

## Likely False Positives

- Authorised vulnerability scanners and asset inventory tools
- Busy proxies, load balancers and monitoring servers that open many connections
- Clients retrying hard against a server that is down

## What It Misses

- Slow scans spread over a longer time
- UDP scans and ping sweeps
- Scans split across many source addresses

## Source Writeups

- [Network Discovery Detection](../../tryhackme/modules/SOC-Level-1/07-network-security-monitoring/02-Network-Discovery-Detection/README.md)
- [Snort](../../tryhackme/modules/SOC-Level-1/07-network-security-monitoring/06-Snort/README.md)
