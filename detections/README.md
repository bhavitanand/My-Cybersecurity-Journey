# Detection Rules

Detection rules built from the defensive techniques in my [SOC Level 1 writeups](../tryhackme/modules/SOC-Level-1/README.md).

> [!IMPORTANT]
> Nine rules have been run against public recordings of lab attacks. Three are still **untested**. None has run on a production network, so none has a known false positive rate. Where a rule was fixed after a miss, it was then rerun on the same data, which shows the fix works on that sample and no more.

---

# Rules

| Rule | Format | ATT&CK | Built from | Result on sample data |
|------|--------|--------|------------|-----------------------|
| [Windows logon brute force](windows-logon-brute-force) | Sigma | T1110.001 | Windows Threat Detection 1 | Alerts, after a fix |
| [SSH brute force followed by a login](ssh-brute-force-success) | Splunk SPL | T1110.001, T1078 | Linux Threat Detection 1 | **Untested** |
| [Encoded PowerShell command](powershell-encoded-command) | Sigma | T1059.001, T1027.010 | Living Off the Land Attacks | Alerts |
| [Suspicious scheduled task](scheduled-task-persistence) | Sigma | T1053.005 | Windows Threat Detection 3 | Alerts |
| [Local administrator added](local-admin-group-addition) | Sigma | T1098.007, T1136.001 | Windows Threat Detection 3 | Alerts |
| [Download with built-in tools](download-with-builtin-tools) | Sigma | T1105 | Windows Threat Detection 2 | Alerts, after a fix |
| [Web server starts a shell](web-server-spawns-shell) | Sigma | T1505.003, T1059.004 | Detecting Web Shells | **Untested** |
| [Web shell command parameter](web-shell-command-parameter) | Sigma | T1505.003 | Detecting Web Shells | No alerts: the shell in the sample used POST |
| [DNS tunnelling](dns-tunnelling) | Snort | T1071.004, T1048.003 | Data Exfiltration Detection | Catches dnscat2 and iodine, misses dns2tcp |
| [ICMP exfiltration](icmp-exfiltration) | Snort | T1048.003, T1095 | Data Exfiltration Detection | **Untested** |
| [ARP spoofing](arp-spoofing) | Sigma | T1557.002 | Man-in-the-Middle Detection | Alerts, after a fix |
| [TCP SYN port scan](tcp-syn-port-scan) | Snort | T1046, T1595.001 | Network Discovery Detection | Alerts |

Each folder holds the rule and a short README with the log source, test results, likely false positives, what the rule misses and the writeups behind it.

---

# How the Rules Were Checked

| Format | Syntax | Run against data | What it does not show |
|--------|--------|------------------|-----------------------|
| Sigma | `sigma check` (sigma-cli 4.2.0) reports no errors or issues, and each file converts to a Splunk search | Converted to SQL (pySigma-backend-sqlite 2.3.0) and run in SQLite over the sample events | How the converted rule behaves in Splunk or Elastic, or with another source's field names |
| Snort | Loaded by Snort 2.9.20 | Captures replayed through Snort with the three rules loaded | Behaviour on live traffic |
| Splunk SPL | Not validated, as there was no Splunk instance | Only the `rex` pattern and window logic, re-created in Python | Whether the search runs |

The Windows samples total about 3,700 events. No Windows rule alerted on a sample collected for a different rule, but that is far too little to judge false positives. The sample files are not stored in this repository. Each rule's README links to them.

To repeat the Sigma syntax check from the repository root:

```bash
pip install sigma-cli pysigma-backend-splunk
sigma check detections/*/*.yml
sigma convert -t splunk --without-pipeline detections/<rule>/<rule>.yml
```

The converted searches keep the raw field names. The correlation rules convert to fixed time buckets in Splunk, so a burst split across two buckets can be missed there, although the SQL version used for testing has a sliding window.

---

# Using the Rules

- **Sigma:** convert with the pipeline for your data source, then adjust index and field names
- **Snort:** add the rule to `local.rules` and set `HOME_NET` and `EXTERNAL_NET`. The `sid` values start at 1000101
- **Splunk:** change `index` and `sourcetype` to match your data
