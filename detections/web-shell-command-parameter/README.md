# Web Shell Command Parameter in Access Logs

**Rule:** [web-shell-command-parameter.yml](web-shell-command-parameter.yml) (Sigma)  
**Status:** Run against public sample data, no alerts  
**Syntax check:** Passed `sigma check` and converts to a Splunk search (sigma-cli 4.2.0)  
**MITRE ATT&CK:** [T1505.003 Web Shell](https://attack.mitre.org/techniques/T1505/003/)  
**Log source:** Web server access logs (Apache, Nginx or IIS) with the query string, parsed into the fields `cs-uri-stem`, `cs-uri-query` and `sc-status`

---

## What It Detects

A successful request to a server side script with a `cmd=`, `exec=` or `command=` parameter, the pattern a simple GET based web shell leaves behind.

## Test Results

- Tomcat style access log of 2,647 requests that includes a web shell, `cmd.jsp`
- No alert: that shell takes its commands by POST, so nothing shows in the query string
- The rule has therefore not been shown to detect anything yet

Data: [Access log sample (EVTX-ATTACK-SAMPLES)](https://github.com/sbousseaden/EVTX-ATTACK-SAMPLES/blob/HEAD/Command%20and%20Control/web_attack_and_isp_webshell_localhost_access_log.txt)

## Likely False Positives

- Applications that really use a parameter with one of these names, often for menu actions
- Security testing against your own site

## What It Misses

- Shells that take commands in a POST body, a cookie or a header, which access logs do not record
- Shells with a different parameter name

## Source Writeups

- [Detecting Web Shells](../../tryhackme/modules/SOC-Level-1/08-web-security-monitoring/03-Detecting-Web-Shells/README.md)
- [Alert Triage With Elastic](../../tryhackme/modules/SOC-Level-1/13-siem-triage-for-soc/03-Alert-Triage-With-Elastic/README.md)
