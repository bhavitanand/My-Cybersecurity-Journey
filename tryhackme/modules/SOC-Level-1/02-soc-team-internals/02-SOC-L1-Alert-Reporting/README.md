# TryHackMe Room: SOC L1 Alert Reporting

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Reporting & Escalation)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room covers what happens **after triage**: documenting an alert, passing it to L2 and communicating with other people.

It covers:

- Alert reporting
- Alert escalation
- SOC communication
- Practice on the SOC dashboard

> Triage finds it, **reporting and escalation get it handled**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Three new skills | ✔ |
| 2 | Alert Funnel | Path of an alert | ✔ |
| 3 | Reporting Guide | Writing a report | ✔ |
| 4 | Escalation Guide | Passing to L2 | ✔ |
| 5 | SOC Communication | Difficult cases | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Alert funnel
- Five Ws reporting
- Escalation criteria
- Communication in awkward situations

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand what to do when an alert needs more than a verdict.

---

### Key Learning

- Some alerts need a report and escalation, not just a verdict
- A verdict alone does not tell L2 what happened
- Reports also serve as the record

---

### Prerequisites

- SOC L1 Alert Triage
- Common attacks and L1 responsibilities

---

### Insight

> Triage ends when someone who can act understands the problem

---

### Common Struggles

- Thinking the verdict field is enough

---

## Task 2: Alert Funnel

**Room Objective:**  
See where alerts go after L1.

---

### Key Learning

- Alerts move from L1 to L2 by **escalation**
- **Reporting** records details and findings

---

### The Path of an Alert

SIEM / EDR / ticketing → **L1** → closed as False Positive or handled → complex or threatening ones → **L2**

| Term | Meaning |
|-----|--------|
| Reporting | Documenting the investigation and evidence |
| Escalation | Passing a True Positive to L2 for further action |
| Communication | Confirming facts with other teams, e.g. IT or HR |

---

### Q1: What is the process of passing suspicious alerts to an L2 analyst for review?

`Alert Escalation`

**Explanation:**  
L2 takes over where deeper analysis or remediation is needed.

---

### Q2: What is the process of formally describing alert details and findings?

`Alert Reporting`

**Explanation:**  
The report records what was seen and why the verdict was reached.

---

### Insight

> The report is what travels, so it has to stand on its own

---

### Common Struggles

- Escalating with no explanation

---

## Task 3: Reporting Guide

**Room Objective:**  
Write a report another analyst can act on.

---

### Key Learning

- Use the **Five Ws**: who, what, when, where, why
- Write facts and indicators before opinions

---

### Why L1 Writes Reports

| Purpose | Benefit |
|--------|--------|
| Context for escalation | Saves L2 from starting again |
| Record keeping | Raw SIEM logs are kept 3-12 months, alerts indefinitely |
| Skill building | If you cannot explain it simply, you do not understand it yet |

---

### The Five Ws

| W | What to include |
|--|----------------|
| Who | User who logged in, ran the command or downloaded the file |
| What | Exact action or sequence of events |
| When | Start and end of the suspicious activity |
| Where | Device, IP or website involved |
| Why | The reasoning for the final verdict (most important) |

---

### Q1: According to the SOC dashboard, which user email leaked the sensitive document?

`m.boslan@tryhackme.thm`

**Explanation:**  
Found in the alert details on the dashboard.

---

### Q2: Who is the "sender" of the suspicious, likely phishing email?

`support@microsoft.com`

**Explanation:**  
The address the message claimed to come from.

---

### Q3: Using the Five Ws, what flag did you receive after writing a good report?

`THM{nice_attempt_faking_microsoft_support}`

**Explanation:**  
Awarded after assigning the alert, setting it In Progress and writing the comment.

---

### Insight

> Write the report for the person who has not seen the alert

---

### Common Struggles

- Writing a verdict with no evidence
- Leaving out times
- Describing what happened but not why it is a threat

---

## Task 4: Escalation Guide

**Room Objective:**  
Know when and how to escalate.

---

### Key Learning

- Escalate major incidents, anything needing remediation, outside communication or help
- Know who the current L2 is

---

### Escalate When

- It indicates a major attack needing deeper investigation or DFIR
- Remediation is required (malware removal, isolation, password reset)
- Customers, partners, management or law enforcement must be contacted
- You do not fully understand the alert

---

### Escalation Steps

1. Move the alert to In Progress and analyse it
2. Write the report and set a verdict
3. Reassign to the L2 on shift and ping them
4. L2 starts from your report

Some teams also require a formal escalation request. Asking for support is normal, especially early on.

---

### Q1: Who is your current L2 in the SOC dashboard that you can escalate alerts to?

`E.Fleming`

**Explanation:**  
Shown as the available L2 assignee.

---

### Q2: What flag did you receive after correctly escalating the alert from the previous task?

`THM{good_job_escalating_your_first_alert}`

**Explanation:**  
Awarded for the right assignee and an intermediate verdict.

---

### Q3: Investigate the second new alert. What flag did you get after escalating it?

`THM{looks_like_webshell_via_old_exchange}`

**Explanation:**  
Awarded for escalating it with a detailed comment.

---

### Insight

> Asking early is better than closing something you do not understand

---

### Common Struggles

- Waiting too long out of fear of a false alarm

---

## Task 5: SOC Communication

**Room Objective:**  
Handle situations the normal process does not cover.

---

### Key Learning

- Some situations are outside the normal flow
- Admitting a missed alert early limits the damage

---

| Situation | What to do |
|----------|-----------|
| Critical alert and L2 silent for 30 minutes | Call L2, then L3, then the manager |
| A chat account may be compromised | Contact the user another way, e.g. by phone |
| Flood of alerts, some critical | Follow priority and inform L2 |
| You realise you misclassified an alert | Tell L2 immediately |
| Logs not parsed or searchable | Investigate what you can and report the issue |

---

### Q1: Should you first try to contact your manager in case of a critical threat? (Yea/Nay)

`Nay`

**Explanation:**  
L2 and then L3 come before the manager.

---

### Q2: Should you immediately contact your L2 if you think you missed an attack? (Yea/Nay)

`Yea`

**Explanation:**  
Attackers can stay quiet for weeks before causing impact.

---

### Common Struggles

- Hiding a mistake instead of reporting it
- Contacting a user through the compromised channel

---

### Insight

> Speaking up quickly matters more than looking certain

---

## Task 6: Conclusion

### Key Learning

- Report clearly, escalate on time, communicate honestly
- Cover who, what, when, where and why
- Raise urgent and unclear cases early

---

- Reporting preserves context
- Escalation gets threats remediated in time
- Communication keeps teams coordinated

---

### Insight

> Good reports also teach the next analyst

---

### Common Struggles

- Writing long reports that bury the finding

---

# Tools / Technologies Introduced

- SOC dashboard / SIEM case management
- Corporate chat and phone escalation

---

# Escalation Cheat Sheet

1. In Progress
2. Analyse
3. Five Ws report
4. Verdict
5. Assign to L2 and notify

---

# Reflection

Clear writing is a security skill, not an extra.

> **Report → Escalate → Communicate**

### From a SOC / DFIR POV

- L1 notes become evidence in later investigations
- Admitting a miss early limits damage
