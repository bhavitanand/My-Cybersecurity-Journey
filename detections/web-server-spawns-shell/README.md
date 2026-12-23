# Web Server Process Starts a Shell or Recon Tool

**Rule:** [web-server-spawns-shell.yml](web-server-spawns-shell.yml) (Sigma)  
**Status:** Untested, not run against real logs  
**Syntax check:** Passed `sigma check` and converts to a Splunk search (sigma-cli 4.2.0)  
**MITRE ATT&CK:** [T1505.003 Web Shell](https://attack.mitre.org/techniques/T1505/003/), [T1059.004 Unix Shell](https://attack.mitre.org/techniques/T1059/004/)  
**Log source:** Linux process creation with parent image, for example Sysmon for Linux or an EDR. With plain auditd, the parent has to be joined on `ppid` first

---

## What It Detects

Apache, Nginx or PHP-FPM starting a shell, a discovery command or a download tool. A PHP web shell calling `shell_exec()` shows up this way.

## Test Results

- No suitable Linux process data was found

## Likely False Positives

- Applications that call system commands by design, such as image conversion or backup plugins
- Health checks and deployment hooks run by the web service

## What It Misses

- Applications served by other runtimes (Node, Python, Java), which need their own parent names
- A web shell that does everything inside PHP and starts no process

## Source Writeups

- [Detecting Web Shells](../../tryhackme/modules/SOC-Level-1/08-web-security-monitoring/03-Detecting-Web-Shells/README.md)
- [Linux Threat Detection 1](../../tryhackme/modules/SOC-Level-1/10-linux-security-monitoring/02-Linux-Threat-Detection-1/README.md)
- [Linux Threat Detection 3](../../tryhackme/modules/SOC-Level-1/10-linux-security-monitoring/04-Linux-Threat-Detection-3/README.md)
