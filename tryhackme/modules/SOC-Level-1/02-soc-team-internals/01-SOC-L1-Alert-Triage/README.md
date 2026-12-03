# TryHackMe Room: SOC L1 Alert Triage

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Alert Triage)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room introduces the **alert**, the unit of work a SOC L1 analyst deals with every day, and the full path from raw event to closed verdict.

It covers:

- How events become alerts
- Alert properties
- Alert prioritisation
- The triage workflow
- Practice on a live SOC dashboard

> Alert Triage = **take it, investigate it, decide, document it**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Alert lifecycle | ✔ |
| 2 | Events and Alerts | Where alerts come from | ✔ |
| 3 | Alert Properties | Reading an alert | ✔ |
| 4 | Alert Prioritisation | Choosing what first | ✔ |
| 5 | Alert Triage | Investigation and verdict | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Event vs alert
- Alert management platforms
- Severity, status, verdict and assignee
- True Positive vs False Positive
- Prioritisation order
- Roles involved in triage

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand why handling alerts properly decides whether a breach is caught or missed.

---

### Key Learning

- Alert handling is the core L1 task
- A wrong close can hide a real breach

---

### Prerequisites

- Common attacks on networks, Windows and Linux
- SOC roles, especially L1

---

### Insight

> The verdict I give may be the only look an alert ever gets

---

### Common Struggles

- Treating the queue as something to empty as fast as possible

---

## Task 2: Events and Alerts

**Room Objective:**  
Understand how alerts are generated and who works on them.

---

### Key Learning

- Event, log, alert: each step filters further
- L1 triages, L2 goes deeper, engineers tune

---

### From Event to Alert

1. An **event** happens (login, process launch, file download)
2. A system **logs** it
3. Logs are **shipped** to a SIEM or EDR
4. Suspicious events or sequences raise an **alert**

Millions of events a day become a few dozen alerts worth a human's time.

---

### Alert Management Platforms

| Platform | Examples | Notes |
|---------|---------|------|
| SIEM | Splunk ES, Elastic SIEM | Solid choice for most SOC teams |
| EDR / NDR | MS Defender, CrowdStrike | Have their own dashboards, though SIEM or SOAR is preferred |
| SOAR | Splunk SOAR, Cortex SOAR | Aggregates alerts from several tools |
| ITSM | Jira, TheHive | Ticket-based alert tracking |

---

### Who Does What in Triage

| Role | Responsibility |
|------|---------------|
| SOC L1 Analyst | Review alerts, separate bad from good, notify L2 |
| SOC L2 Analyst | Deeper analysis and remediation |
| SOC Engineer | Make alerts carry enough information |
| SOC Manager | Track speed and quality of triage |

---

### Q1: What is the number of alerts you see in the SOC dashboard?

`5`

**Explanation:**  
Counted from the queue in the lab's SOC dashboard.

---

### Q2: What is the name of the most recent alert you see?

`Double-Extension File Creation`

**Explanation:**  
It had the latest alert time in the queue.

---

### Insight

> Alerts exist so analysts do not have to read every log

---

### Common Struggles

- Confusing events with alerts
- Assuming every alert is an attack

---

## Task 3: Alert Properties

**Room Objective:**  
Learn what information an alert carries.

---

### Key Learning

- Read time, name, severity, status, verdict, assignee, description and fields
- Alert time is often later than event time

---

| Property | What it tells you | Example |
|---------|-------------------|--------|
| Alert Time | When the alert was created, often minutes after the event | Event 15:32, alert 15:35 |
| Alert Name | Summary based on the detection rule | Unusual Login Location |
| Severity | Urgency, set by detection engineers and adjustable | Low, Medium, High, Critical |
| Status | Whether someone is working on it | New, In Progress, Closed |
| Verdict | Real threat or noise | True Positive, False Positive |
| Assignee | Who owns the alert and is responsible for it | Analyst name |
| Description | Rule logic, why it matters, sometimes triage steps | Rule explanation |
| Alert Fields | Values that triggered it, plus analyst comments | Hostname, command line |

---

### Q1: What was the verdict for the "Unusual VPN Login Location" alert?

`False Positive`

**Explanation:**  
Read from the alert's verdict field.

---

### Q2: What user was mentioned in the "Unusual VPN Login Location" alert?

`M.Clark`

**Explanation:**  
Listed in the alert details.

---

### Insight

> Read the whole alert before opening the logs

---

### Common Struggles

- Mixing up status and verdict
- Using alert time as the time of the activity

---

## Task 4: Alert Prioritisation

**Room Objective:**  
Decide which alert to pick up first.

---

### Key Learning

- Filter to unassigned alerts, sort by **severity**, then take the **oldest**
- Take ownership before investigating

---

### The General Rule

| Step | Action | Reason |
|-----|--------|-------|
| 1. Filter | Take only new, unassigned alerts | Avoid duplicating a teammate's work |
| 2. Sort by severity | Critical → High → Medium → Low | Higher severity is more likely real and damaging |
| 3. Sort by time | Oldest first | An older breach has had longer to progress |

---

### Q1: Should you first prioritise medium over low severity alerts? (Yea/Nay)

`Yea`

**Explanation:**  
Medium outranks low in the severity order.

---

### Q2: Should you first take the newest alerts and then the older ones? (Yea/Nay)

`Nay`

**Explanation:**  
The older alert may belong to an attacker who is already further along.

---

### Q3: Assign yourself to the first-priority alert and set it to In Progress. What is its name?

`Potential Data Exfiltration`

**Explanation:**  
It came first after filtering and sorting the queue.

---

### Insight

> Severity first, then age

---

### Common Struggles

- Picking the alert that looks easiest
- Taking an alert someone else already owns

---

## Task 5: Alert Triage

**Room Objective:**  
Work through an alert from start to finish.

---

### Key Learning

- Investigate, record a verdict, add a comment, close or escalate
- Escalate real threats with the evidence gathered
- Close false positives with a short reason

---

Triage is also called alert review, handling, processing, investigation or analysis.

---

### Initial Actions

1. Assign the alert to yourself
2. Move it to **In Progress**
3. Read its name, description and key indicators

---

### Investigation

Use a workbook (playbook/runbook) if one exists. If not:

- Identify who is under threat (user, host, cloud, network, website)
- Note the action described (login, malware, phishing)
- Review surrounding events just before and after
- Check threat intelligence

---

### Final Actions

1. Decide **True Positive** or **False Positive**
2. Write a comment explaining the analysis and reasoning
3. Move the alert to **Closed**

---

### Q1: Which flag did you receive after correctly triaging the first-priority alert?

`THM{looks_like_lots_of_zoom_meetings}`

**Explanation:**  
Returned by the dashboard once the values were correct.

---

### Q2: Which flag did you receive after correctly triaging the second-priority alert?

`THM{how_could_this_user_fall_for_it?}`

**Explanation:**  
Returned after a correct triage of the next alert in the queue.

---

### Q3: Which flag did you receive after correctly triaging the third-priority alert?

`THM{should_we_allow_github_for_devs?}`

**Explanation:**  
Returned after a correct triage of the third alert.

---

### Insight

> A verdict without a written reason cannot be checked by anyone

---

### Common Struggles

- Skipping the surrounding events
- Closing an alert without a comment

---

## Task 6: Conclusion

### Key Learning

- A repeatable triage routine beats instinct
- Take the highest severity and oldest first
- Write down what was checked

---

- Closing an alert as True Positive does not stop the attack
- Next: commenting, reporting and escalation

---

### Insight

> Comments are how my reasoning survives after the alert is closed

---

### Common Struggles

- Closing without writing why

---

# Tools / Technologies Introduced

- SIEM
- EDR / NDR
- SOAR
- ITSM ticketing

---

# Triage Cheat Sheet

1. Filter for new alerts
2. Sort by severity, then oldest
3. Assign and set In Progress
4. Investigate user, host, action and nearby events
5. Verdict, comment, close or escalate

---

# Reflection

This is the daily core of the role I am working towards:

> **Alert → Evidence → Verdict**

Key takeaways:

- A fixed process stops important steps being skipped
- Prioritisation matters as much as investigation

### From a SOC / DFIR POV

- Good triage notes are the starting point of an incident timeline
