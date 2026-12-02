# TryHackMe Room: SOC Metrics and Objectives

**Path:** SOC Level 1  
**Module Type:** Theory + Hands-on  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

How SOC performance is measured and what to do when the numbers are poor.

---

## Task 2: Core Metrics

False Positive Rate = false positives / total alerts.

**Q:** Is a month with zero alerts a good sign?  
**Answer:** `Nay`  
**Why:** It may mean broken logging or poor visibility.

**Q:** FPR if only 10 of 50 alerts are real?  
**Answer:** `80%`  
**Why:** 40 / 50 = 80%.

## Task 3: Triage Metrics

MTTD: detect. MTTA: acknowledge. MTTR: respond, counted from SOC receipt and including MTTA.

**Q:** A critical alert arrives Saturday and the team works 8/5. When is it acknowledged?  
**Answer:** `Monday`  
**Why:** Nobody is on shift at the weekend.

**Q:** MTTD, MTTA, MTTR for the Redline scenario?  
**Answer:** `12,10,51`  
**Why:** MTTR = 10 + 6 + 35 = 51.

## Task 4: Improving Metrics

Tune noisy rules, speed up log ingestion, notify analysts in real time, document response steps.

**Q:** Highest acceptable False Positive Rate?  
**Answer:** `80%`  
**Why:** The room treats anything over this as a serious problem.

**Q:** Should all SOC roles work together on metrics?  
**Answer:** `Yea`  
**Why:** Different roles control different delays.

## Task 5: Practice Scenarios

**Q:** Flag for the first scenario?  
**Answer:** `THM{mttr:quick_start_but_slow_response}`  
**Why:** Fixed the response-time problem.

**Q:** Flag for the second scenario?  
**Answer:** `THM{mttd:time_between_attack_and_alert}`  
**Why:** Fixed the detection-time problem.

**Q:** Flag for the third scenario?  
**Answer:** `THM{fpr:the_main_cause_of_l1_burnout}`  
**Why:** Fixed the false-positive problem.
