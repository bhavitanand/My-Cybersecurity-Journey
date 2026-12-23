# File Download With Built-in Windows Tools

**Rule:** [download-with-builtin-tools.yml](download-with-builtin-tools.yml) (Sigma)  
**Status:** Run against public sample data, alerts after a fix  
**Syntax check:** Passed `sigma check` and converts to a Splunk search (sigma-cli 4.2.0)  
**MITRE ATT&CK:** [T1105 Ingress Tool Transfer](https://attack.mitre.org/techniques/T1105/)  
**Log source:** Process creation with command line: Sysmon event 1, or Security 4688 with command line logging

---

## What It Detects

`certutil`, `curl` or PowerShell fetching a file over HTTP or HTTPS, the three command line download methods tried in the writeup.

## Test Results

- Sysmon samples of download tests: matched `certutil -urlcache`, including versions written with Unicode dashes, `curl.exe` and a PowerShell download
- First version missed `certutil -verifyctl`. It is now included
- The same samples hold `bitsadmin` and `MpCmdRun.exe` downloads, which this rule still misses

Data: [Ingress tool transfer samples (attack_data)](https://github.com/splunk/attack_data/tree/HEAD/datasets/attack_techniques/T1105/atomic_red_team)

## Likely False Positives

- Administrators and install scripts downloading packages
- Developer machines, where `curl` and `Invoke-WebRequest` are everyday commands

## What It Misses

- Downloads through a browser, `bitsadmin`, `MpCmdRun.exe` or other binaries
- Commands that are encoded or build the URL at run time
- `curl` redirecting output with `>`

## Source Writeups

- [Windows Threat Detection 2](../../tryhackme/modules/SOC-Level-1/09-windows-security-monitoring/03-Windows-Threat-Detection-2/README.md)
- [Living Off the Land Attacks](../../tryhackme/modules/SOC-Level-1/11-malware-concepts-for-soc/03-Living-Off-the-Land-Attacks/README.md)
- [Tempest](../../tryhackme/modules/SOC-Level-1/14-capstone-challenges/01-Tempest/README.md)
