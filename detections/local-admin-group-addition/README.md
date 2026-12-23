# Account Added to the Local Administrators Group

**Rule:** [local-admin-group-addition.yml](local-admin-group-addition.yml) (Sigma)  
**Status:** Run against public sample data, alerts  
**Syntax check:** Passed `sigma check` and converts to a Splunk search (sigma-cli 4.2.0)  
**MITRE ATT&CK:** [T1098.007 Additional Local or Domain Groups](https://attack.mitre.org/techniques/T1098/007/), [T1136.001 Create Account: Local Account](https://attack.mitre.org/techniques/T1136/001/)  
**Log source:** Windows Security log, event 4732

---

## What It Detects

A member added to the built in Administrators group. The rule matches the group SID (`S-1-5-32-544`), so it still works on systems where the group name is translated. A 4720 for the same account shortly before points to a backdoor account.

## Test Results

- Both event 4732 records in the sample matched

Data: [Accounts added to administrators (EVTX-ATTACK-SAMPLES)](https://github.com/sbousseaden/EVTX-ATTACK-SAMPLES/blob/HEAD/Persistence/Network_Service_Guest_added_to_admins_4732.evtx)

## Likely False Positives

- Normal administration and helpdesk work
- Device setup, imaging and domain join
- Tools that grant temporary administrator rights

## What It Misses

- Additions to other privileged groups, including domain groups (events 4728 and 4756)
- Reuse of an account that is already an administrator

## Source Writeups

- [Windows Threat Detection 3](../../tryhackme/modules/SOC-Level-1/09-windows-security-monitoring/04-Windows-Threat-Detection-3/README.md)
- [Windows Logging for SOC](../../tryhackme/modules/SOC-Level-1/09-windows-security-monitoring/01-Windows-Logging-for-SOC/README.md)
- [Alert Triage With Elastic](../../tryhackme/modules/SOC-Level-1/13-siem-triage-for-soc/03-Alert-Triage-With-Elastic/README.md)
