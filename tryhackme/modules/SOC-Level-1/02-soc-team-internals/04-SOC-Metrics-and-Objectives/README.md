# TryHackMe Room: SOC Metrics and Objectives

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (SOC Performance)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room explains how a SOC's **performance is measured** and how an L1 analyst can improve it.

It covers:

- Core SOC metrics
- Triage metrics and SLAs
- Improving poor metrics
- Practice scenarios

> What gets measured shows **where attacks can slip through**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Why metrics | ✔ |
| 2 | Core Metrics | Load, noise, detection | ✔ |
| 3 | Triage Metrics | MTTD, MTTA, MTTR | ✔ |
| 4 | Improving Metrics | Fixes | ✔ |
| 5 | Practice Scenarios | SOC manager exercise | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Alerts Count, False Positive Rate, Escalation Rate, Threat Detection Rate
- SLA
- MTTD, MTTA, MTTR
- Metric improvement actions

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand why SOC efficiency is measured.

---

### Key Learning

- Metrics show whether the SOC is **detecting and responding** well
- Numbers show alert quality and speed
- They guide where to improve

---

### Insight

> What gets measured shapes how analysts behave

---

### Common Struggles

- Assuming fewer alerts means better security

---

## Task 2: Core Metrics

**Room Objective:**  
Learn the four basic measures.

---

### Key Learning

- Alerts count, False Positive Rate, escalation rate, threat detection rate
- Zero alerts can mean broken logging

---

| Metric | Formula | Measures | Target in the room |
|-------|---------|---------|-------------------|
| Alerts Count | Total alerts received | Analyst load | 5-30 per day per L1 |
| False Positive Rate | False Positives / Total Alerts | Noise | 80% or more is a serious problem |
| Alert Escalation Rate | Escalated / Total Alerts | L1 experience | Below 50%, ideally below 20% |
| Threat Detection Rate | Detected / Total Threats | SOC reliability | 100% |

---

### Example

Six attacks, four detected, one missed by a broken rule and one misclassified:  
TDR = 4 / 6 = **67%**, which is very poor.

---

| Metric | How it is worked out | A bad value suggests |
|-------|----------------------|----------------------|
| False Positive Rate | False positives divided by all alerts | Rules need tuning |
| Alert Escalation Rate | Escalated divided by total | Too much, or too little, being passed up |
| Threat Detection Rate | Detected threats divided by all threats | Coverage gaps |

For the worked question: 10 real out of 50 leaves 40 false, and 40 / 50 is 80%.

---

### Q1: Is zero alerts for one month a good sign for your SOC team? (Yea/Nay)

`Nay`

**Explanation:**  
It may mean broken logging or missing visibility.

---

### Q2: What is the False Positive Rate if only 10 out of 50 alerts are real threats?

`80%`

**Explanation:**  
40 of the 50 alerts are false: 40 / 50 = 80%.

---

### Insight

> Too much noise and too much silence are both warnings

---

### Common Struggles

- Dividing by the wrong total when working out a rate

---

## Task 3: Triage Metrics

**Room Objective:**  
Understand the time-based metrics usually written into an SLA.

---

### Key Learning

- **MTTD** to detect, **MTTA** to acknowledge, **MTTR** to respond
- Targets are usually written into an **SLA**

---

A **Service Level Agreement (SLA)** is agreed between the SOC and management, or between an MSSP and its customers.

| Metric | Common SLA | Meaning |
|-------|-----------|--------|
| Availability | 24/7 | SOC working schedule (or 8/5) |
| MTTD | 5 minutes | Attack to detection by tools |
| MTTA | 10 minutes | Alert to L1 starting triage |
| MTTR | 60 minutes | Alert received to breach stopped, includes MTTA |

---

### Q1: A critical alert arrives on Saturday and the team works 8/5. On which day will it be acknowledged?

`Monday`

**Explanation:**  
Nobody is on shift over the weekend.

---

### Q2: Detection took 12 minutes, acknowledgement 10, escalation 6 and L2 cleanup 35. Give MTTD, MTTA, MTTR.

`12,10,51`

**Explanation:**  
MTTR counts from when the SOC got the alert: 10 + 6 + 35 = 51.

---

### Insight

> Working hours decide when a clock effectively starts being answered

---

### Common Struggles

- Adding the wrong steps into MTTR

---

## Task 4: Improving Metrics

**Room Objective:**  
Match each problem to a fix.

---

### Key Learning

- Each bad metric has a different fix
- Noise is solved by tuning, slowness by process and staffing

---

| Problem | Actions |
|--------|--------|
| False Positive Rate over 80% | Exclude trusted activity from rules; automate common triage |
| MTTD over 30 minutes | Run rules faster or more often; check logs arrive in real time |
| MTTA over 30 minutes | Notify analysts instantly; share the queue evenly |
| MTTR over 4 hours | Escalate quickly; document response steps per scenario |

---

### Q1: What is the highest acceptable False Positive Rate for SOC teams?

`80%`

**Explanation:**  
The room treats anything beyond this as needing action.

---

### Q2: Should all SOC roles work together to keep metrics improving? (Yea/Nay)

`Yea`

**Explanation:**  
Different roles control different delays.

---

### Insight

> A metric is a pointer to a problem, not the problem itself

---

### Common Struggles

- Blaming analysts for what is a tooling issue

---

## Task 5: Practice Scenarios

**Room Objective:**  
As SOC manager, assign improvement tasks to three complaints.

---

### Key Learning

- Match the complaint to the metric, then assign the fix
- Slow detection, slow response and noise differ
- Each needs its own action

---

### Q1: What flag did you get after completing the first scenario?

`THM{mttr:quick_start_but_slow_response}`

**Explanation:**  
Resolved a slow response time.

---

### Q2: What flag did you get after completing the second scenario?

`THM{mttd:time_between_attack_and_alert}`

**Explanation:**  
Resolved a slow detection time.

---

### Q3: What flag did you get after completing the third scenario?

`THM{fpr:the_main_cause_of_l1_burnout}`

**Explanation:**  
Resolved a high False Positive Rate.

---

### Insight

> "We found out too late" and "we reacted too slowly" are different failures

---

### Common Struggles

- Choosing a fix that targets a different metric

---

## Task 6: Conclusion

### Key Learning

- Measure, find the weak point, improve, measure again
- Review metrics regularly
- Include the whole team in fixes

---

- Metrics make the SOC more efficient and attacks less successful
- They are also used to evaluate analysts

---

### Insight

> Healthy metrics also protect analysts from burnout

---

### Common Struggles

- Gaming a number instead of improving the work

---

# Tools / Technologies Introduced

- SIEM / EDR alerting
- SOAR automation

---

# Metrics Cheat Sheet

| Metric | Short meaning |
|-------|--------------|
| MTTD | How long to notice |
| MTTA | How long to pick up |
| MTTR | How long to stop |
| FPR | How noisy |
| TDR | How reliable |

---

# Reflection

I will be measured on these, so it helps to know what moves them.

> **Detect → Acknowledge → Respond**

### From a SOC / DFIR POV

- Slow detection gives an attacker more time and leaves more to investigate
- Reporting noisy rules is part of the job
