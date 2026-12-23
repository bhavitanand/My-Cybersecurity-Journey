# SSH Brute Force Followed by a Successful Login

**Rule:** [ssh-brute-force-success.spl](ssh-brute-force-success.spl) (Splunk SPL)  
**Status:** Untested, not run against real logs  
**Syntax check:** Not validated, no Splunk instance was available  
**MITRE ATT&CK:** [T1110.001 Password Guessing](https://attack.mitre.org/techniques/T1110/001/), [T1078 Valid Accounts](https://attack.mitre.org/techniques/T1078/)  
**Log source:** Linux `auth.log` or `secure` (sshd) in Splunk. Change the index and sourcetype to match your data

---

## What It Detects

An accepted SSH password where the same address failed at least five times against that host in the ten minutes before. The success is what turns routine internet noise into an incident.

## Test Results

- Not run in Splunk
- The `rex` pattern was tried in Python on a public sshd log: the first version parsed none of the 36,967 `message repeated` lines and missed 193 others. The current one parses all 197,769 password lines
- Re-creating the window logic in Python on that log gives one matching login

Data: [OpenSSH log (Loghub, Zenodo)](https://zenodo.org/records/8196385)

## Likely False Positives

- A user who mistypes a password several times and then gets it right
- Automation that retries with an old password before picking up the new one

## What It Misses

- Slow or distributed guessing
- Key based logins with a stolen key, which leave no failures first
- Repeats folded into a `message repeated` line are all dated at the time of that line
- IPv6 source addresses, which the `rex` pattern does not extract

## Source Writeups

- [Linux Threat Detection 1](../../tryhackme/modules/SOC-Level-1/10-linux-security-monitoring/02-Linux-Threat-Detection-1/README.md)
- [Alert Triage With Splunk](../../tryhackme/modules/SOC-Level-1/13-siem-triage-for-soc/02-Alert-Triage-With-Splunk/README.md)
