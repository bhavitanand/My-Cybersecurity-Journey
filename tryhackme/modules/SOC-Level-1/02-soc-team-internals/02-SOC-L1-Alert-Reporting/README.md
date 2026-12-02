# TryHackMe Room: SOC L1 Alert Reporting

**Path:** SOC Level 1  
**Module Type:** Theory + Hands-on  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

What happens after triage: writing the report, escalating to L2 and communicating.

---

## Task 2: Alert Funnel

**Q:** Process of passing suspicious alerts to an L2 analyst?  
**Answer:** `Alert Escalation`  
**Why:** L2 takes over deeper analysis.

**Q:** Process of formally describing alert details and findings?  
**Answer:** `Alert Reporting`  
**Why:** It records the evidence and reasoning.

## Task 3: Reporting Guide

Five Ws: Who, What, When, Where, Why. "Why" justifies the verdict.

**Q:** Which user email leaked the sensitive document?  
**Answer:** `m.boslan@tryhackme.thm`  
**Why:** From the dashboard alert details.

**Q:** Who is the "sender" of the suspicious phishing email?  
**Answer:** `support@microsoft.com`  
**Why:** The address the email claimed to come from.

**Q:** Flag after writing a good report?  
**Answer:** `THM{nice_attempt_faking_microsoft_support}`  
**Why:** Given for a Five Ws report.

## Task 4: Escalation Guide

Escalate for major attacks, needed remediation, external communication, or when unsure.

**Q:** Who is your current L2?  
**Answer:** `E.Fleming`  
**Why:** The L2 available to assign in the dashboard.

**Q:** Flag after escalating the previous alert?  
**Answer:** `THM{good_job_escalating_your_first_alert}`  
**Why:** Correct assignee and verdict.

**Q:** Flag after escalating the second alert?  
**Answer:** `THM{looks_like_webshell_via_old_exchange}`  
**Why:** Followed the escalation workflow.

## Task 5: SOC Communication

If L2 is unreachable, try L2, then L3, then the manager. Never contact a user through a compromised channel.

**Q:** Should you contact your manager first for a critical threat?  
**Answer:** `Nay`  
**Why:** L2 and L3 come first.

**Q:** Should you contact L2 at once if you think you missed an attack?  
**Answer:** `Yea`  
**Why:** Attackers may stay quiet before causing impact.
