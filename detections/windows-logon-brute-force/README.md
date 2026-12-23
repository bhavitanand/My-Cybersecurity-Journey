# Windows Logon Brute Force

**Rule:** [windows-logon-brute-force.yml](windows-logon-brute-force.yml) (Sigma, correlation)  
**Status:** Run against public sample data, alerts after a fix  
**Syntax check:** Passed `sigma check` and converts to a Splunk search (sigma-cli 4.2.0)  
**MITRE ATT&CK:** [T1110.001 Password Guessing](https://attack.mitre.org/techniques/T1110/001/)  
**Log source:** Windows Security log, event 4625 (Audit Logon failure)

---

## What It Detects

Ten or more failed network or RDP logons (types 3 and 10) from one source address against one host within five minutes. Failures that record no source address (`-`) are counted together for each host. With Network Level Authentication on, a failed RDP logon is usually recorded as type 3, so both types are included.

## Test Results

- Password spray sample: 34 failed network logons on one host, 11 usernames, about a minute
- First version raised nothing, because it discarded failures with no source address and none in this sample had one
- After the fix it alerts on the burst
- Not tried on failures that carry a source address, or on logon type 10

Data: [Password spray sample (attack_data)](https://github.com/splunk/attack_data/tree/HEAD/datasets/attack_techniques/T1110.003/generic_password_spray)

## Likely False Positives

- A service, mapped drive or scheduled job still using an old password
- Authorised vulnerability scanners and penetration tests
- Many users behind one NAT address or jump host
- Several unrelated failures with no source address on a busy server, which are counted together

## What It Misses

- Slow guessing that stays under ten attempts in five minutes
- Password spraying spread across many hosts or source addresses
- It does not say whether a logon succeeded: check for a 4624 from the same address afterwards

## Source Writeups

- [Windows Threat Detection 1](../../tryhackme/modules/SOC-Level-1/09-windows-security-monitoring/02-Windows-Threat-Detection-1/README.md)
- [Windows Logging for SOC](../../tryhackme/modules/SOC-Level-1/09-windows-security-monitoring/01-Windows-Logging-for-SOC/README.md)
