<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-13-siem-triage-for-soc-02-alert-triage-with-splunk.svg" alt="Alert Triage With Splunk banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Alert Triage With Splunk

**Path:** SOC Level 1  
**Module Type:** Practical (Alert Triage in Splunk)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/alerttriagewithsplunk"><img src="https://cdn-images.tryhackme.com/room-icons/674d9727a22822c1eb46cb31-1760348096268" width="110" alt="Alert Triage With Splunk room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/alerttriagewithsplunk"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Alert")
    n1("Splunk search")
    n2("Confirm activity")
    n3("Check intel")
    n4("Close or escalate")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c4
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Alert Triage With Splunk))
    Introduction
      Lab setup
    Initial Access Alert
      Linux brute force
    Persistence Alert
      Scheduled task
    Web Shell Alert
      Web server
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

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

> [!NOTE]
> **Explanation:**  
> Failed attempts only; the total for the account is slightly higher.

---

### Q2: What was the duration of the brute force attack in minutes?

`5`

> [!NOTE]
> **Explanation:**  
> From the first to the last attempt.

---

### Q3: What username was the attacker able to privilege escalate to?

`root`

> [!NOTE]
> **Explanation:**  
> Seen in the later session events.

---

### Q4: What is the name of the user account created for persistence?

`system-utm`

> [!NOTE]
> **Explanation:**  
> A name made to look like a system account.

---

### Insight

> [!TIP]
> The success is what turns noise into an incident

---

### Common Struggles

> [!WARNING]
> - Closing a brute force alert without checking for `Accepted`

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

> [!NOTE]
> **Explanation:**  
> From the process creation event for the task command.

---

### Q2: What is the name of the parent process of that process?

`cmd.exe`

> [!NOTE]
> **Explanation:**  
> One level up in the process tree.

---

### Q3: Which local group did the attacker enumerate during discovery?

`Administrators`

> [!NOTE]
> **Explanation:**  
> Seen in the discovery commands.

---

### Q4: What is the name of the workstation from which the threat actor logged into this host?

`DEV-QA-SERVER`

> [!NOTE]
> **Explanation:**  
> Read from the logon event.

---

### Insight

> [!TIP]
> A legitimate role does not make a download task legitimate

---

### Common Struggles

> [!WARNING]
> - Trusting an activity because the user works in IT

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

> [!NOTE]
> **Explanation:**  
> Earliest event with the Hydra user agent.

---

### Q2: Which user agent did the attacker use when interacting with the web shell?

`Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/138.0.0.0 Safari/537.36`

> [!NOTE]
> **Explanation:**  
> A normal looking browser string, unlike the brute force stage.

---

### Q3: What was the number of requests made via the web shell?

`4`

> [!NOTE]
> **Explanation:**  
> Count of the successful POST requests.

---

### Insight

> [!TIP]
> Filtering out the noisy tool traffic is what exposed the web shell requests

---

### Common Struggles

> [!WARNING]
> - Jumping into searches before reading the alert
> - Writing the `rex` pattern
> - Claiming how the shell was uploaded without evidence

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

> [!IMPORTANT]
> - Reset the brute forced account and review the new one
> - Preserve the scheduled task definition and the shell file
