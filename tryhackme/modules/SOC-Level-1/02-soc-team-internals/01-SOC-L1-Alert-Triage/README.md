# TryHackMe Room: SOC L1 Alert Triage

**Path:** SOC Level 1  
**Module Type:** Theory + Hands-on  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

What an alert is, how to choose which one to take first, and how to take it from New to Closed.

---

## Task 2: Events and Alerts

Event → log → SIEM/EDR → alert. Alerts spare analysts from reading raw logs.

**Q:** How many alerts do you see in the SOC dashboard?  
**Answer:** `5`  
**Why:** Counted from the lab dashboard.

**Q:** What is the name of the most recent alert?  
**Answer:** `Double-Extension File Creation`  
**Why:** It had the latest alert time.

## Task 3: Alert Properties

Time, name, severity, status, verdict, assignee, description, fields.

**Q:** Verdict of the "Unusual VPN Login Location" alert?  
**Answer:** `False Positive`  
**Why:** Shown in the alert's verdict field.

**Q:** Which user was mentioned in that alert?  
**Answer:** `M.Clark`  
**Why:** Taken from the alert details.

## Task 4: Alert Prioritisation

Take only new alerts, then sort by severity (critical first), then by age (oldest first).

**Q:** Should you first prioritise medium over low severity alerts?  
**Answer:** `Yea`  
**Why:** Higher severity goes first.

**Q:** Should you take the newest alerts first?  
**Answer:** `Nay`  
**Why:** The older breach has had longer to progress.

**Q:** Name of the first-priority alert you assigned yourself?  
**Answer:** `Potential Data Exfiltration`  
**Why:** Top of the queue by severity and time.

## Task 5: Alert Triage

Assign → In Progress → investigate (who, what, surrounding events, threat intel) → verdict, comment, close.

**Q:** Flag for the first-priority alert?  
**Answer:** `THM{looks_like_lots_of_zoom_meetings}`  
**Why:** Given for a correct triage.

**Q:** Flag for the second-priority alert?  
**Answer:** `THM{how_could_this_user_fall_for_it?}`  
**Why:** Given for a correct triage.

**Q:** Flag for the third-priority alert?  
**Answer:** `THM{should_we_allow_github_for_devs?}`  
**Why:** Given for a correct triage.
