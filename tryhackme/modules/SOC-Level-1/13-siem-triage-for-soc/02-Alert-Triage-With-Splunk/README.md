# TryHackMe Room: Alert Triage With Splunk

**Path:** SOC Level 1  
**Module Type:** Practical (Alert Triage in Splunk)  
**Difficulty:** Intermediate  
**Status:** Completed  

---

# Summary

Three **alert triage** cases in Splunk: a Linux brute force, Windows scheduled task persistence and a web shell.

It covers:

- Reading alert details first
- Asset and user context
- Extracting fields with `rex`
- True positive decisions and escalation

> Decide with evidence, then **escalate** what L1 cannot finish

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Lab setup | ✔ |
| 2 | Initial Access Alert | Linux brute force | ✔ |
| 3 | Persistence Alert | Scheduled task | ✔ |
| 4 | Web Shell Alert | Web server | ✔ |
| 5 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Brute force confirmation
- Event ID 4698
- Referrer and user agent analysis
- Threat intelligence checks

---

# Room Notes & Task Breakdown

---

## Task 2: Initial Access Alert

**Room Objective:**  
Triage "Brute Force Activity Detection" on `tryhackme-2404` from `10.10.242.248`.

---

### Key Learning

- Confirm volume and, above all, whether any attempt succeeded
- Count attempts per user
- Escalate once success is confirmed

---

```spl
index="linux-alert" sourcetype="linux_secure" 10.10.242.248
| search "Accepted password for" OR "Failed password for" OR "Invalid user"
| rex field=_raw "sshd\[\d+\]:\s*(?<action>Failed|Accepted)\s+\S+\s+for(?: invalid user)? (?<username>\S+) from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
| stats count values(action) by username
```

Several invalid users suggest enumeration. Only `john.smith` has a very high count, and it also has a success, so this is a **true positive**. The source being internal raises the question of how the attacker got inside.

---

### Q1: How many failed login attempts were made on the user john.smith?

`500`

**Explanation:**  
Failed attempts only; the total for the account is slightly higher.

---

### Q2: What was the duration of the brute force attack in minutes?

`5`

**Explanation:**  
From the first to the last attempt.

---

### Q3: What username was the attacker able to privilege escalate to?

`root`

**Explanation:**  
Seen in the later session events.

---

### Q4: What is the name of the user account created for persistence?

`system-utm`

**Explanation:**  
A name made to look like a system account.

---

### Insight

> The success is what turns noise into an incident

---

### Common Struggles

- Closing a brute force alert without checking for `Accepted`

---

## Task 3: Persistence Alert

**Room Objective:**  
Triage the task `AssessmentTaskOne` on `WIN-H015`, user `oliver.thompson`.

---

### Key Learning

- Get asset and user context before the verdict
- Read the task's actions, not only its name
- Check the process that created it

---

Context first: the host name suggests a workstation and the user is a System Engineer.

```spl
index="win-alert" EventCode=4698 AssessmentTaskOne
| table _time EventCode user_name host Task_Name Message
```

The task runs daily, uses `certutil` to download a file into Temp as `DataCollector.exe`, then starts it with PowerShell. That is a **true positive**, whatever the user's role.

---

### Q1: What is the ProcessId of the process that created this malicious task?

`5816`

**Explanation:**  
From the process creation event for the task command.

---

### Q2: What is the name of the parent process of that process?

`cmd.exe`

**Explanation:**  
One level up in the process tree.

---

### Q3: Which local group did the attacker enumerate during discovery?

`Administrators`

**Explanation:**  
Seen in the discovery commands.

---

### Q4: What is the name of the workstation from which the threat actor logged into this host?

`DEV-QA-SERVER`

**Explanation:**  
Read from the logon event.

---

### Insight

> A legitimate role does not make a download task legitimate

---

### Common Struggles

- Trusting an activity because the user works in IT

---

## Task 4: Web Shell Alert

**Room Objective:**  
Triage "Potential Web Shell Upload" on `web.trywinme.thm` from `171.251.232.40`.

---

### Key Learning

- Remove the noisy traffic to see what is left
- Referrers can reveal the shell
- Four requests can matter more than hundreds

---

```spl
index=web-alert 171.251.232.40 | table _time clientip useragent uri_path method status | sort + _time
index=web-alert 171.251.232.40 useragent!="Mozilla/5.0 (Hydra)"
index=web-alert 171.251.232.40 b374k.php
```

The address has a poor reputation. It first ran Hydra against `wp-login.php`, then interacted with `b374k.php`, a well known web shell, through the theme editor. How the file was uploaded is not visible in these logs.

---

### Q1: What time did the brute-force activity using Hydra begin?

`2025-09-14 21:20:27`

**Explanation:**  
Earliest event with the Hydra user agent.

---

### Q2: Which user agent did the attacker use when interacting with the web shell?

`Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/138.0.0.0 Safari/537.36`

**Explanation:**  
A normal looking browser string, unlike the brute force stage.

---

### Q3: What was the number of requests made via the web shell?

`4`

**Explanation:**  
Count of the successful POST requests.

---

### Insight

> Filtering out the noisy tool traffic is what exposed the web shell requests

---

### Common Struggles

- Jumping into searches before reading the alert
- Writing the `rex` pattern
- Claiming how the shell was uploaded without evidence

---

# Tools / Technologies Introduced

- Splunk (`rex`, `stats`, `table`, `sort`)
- AbuseIPDB

---

# Triage Cheat Sheet

| Step | Question |
|-----|----------|
| Alert | What fired, when, on what? |
| Context | Whose asset and account? |
| Evidence | What do the logs show? |
| Verdict | True or false positive? |
| Handover | What is still unknown? |

---

# Reflection

Listing the open questions was as useful as the findings.

> **Context → Search → Verdict → Escalate**

### From a SOC / DFIR POV

- Reset the brute forced account and review the new one
- Preserve the scheduled task definition and the shell file
