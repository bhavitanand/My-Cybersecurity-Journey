# TryHackMe Room: Agent Evaluation

**Path:** Stand-alone room (AI agents)  
**Module Type:** Guided evaluation workspace  
**Difficulty:** Easy  
**Status:** Completed  

---

# Summary

A convincing answer does not prove an investigation was done properly. The room measures the NorthStar agent against reviewed cases: baseline, diagnosis, focused fix, targeted retest and full regression.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Why evaluate | ✔ |
| 2 | Baseline | Five cases, four measures | ✔ |
| 3 | Diagnose | Wrong field | ✔ |
| 4 | Improve | Search and verdict guidance | ✔ |
| 5 | Regression | Whole set | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Baseline and hidden expected outcomes
- Measuring behaviour, not only the verdict
- Valid syntax versus correct target
- Verdict definitions
- Regression testing

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### Right Answer, Wrong Reason

The agent can retrieve the wrong alert, query the wrong field, miss evidence or still land on the expected verdict. Evaluation therefore aims to make behaviour observable and measurable, not just to produce the expected answer. The room builds on the discovery, design, foundations and building rooms.

---

### Q1: Ready

No answer needed.

---

## Task 2: Establish the Baseline

### Key Learning

Cases: routine sign-in, credential attack, unusual location, new device, approved test. The agent sees only "investigate alert X".

| Measure | Checks |
|---------|--------|
| Alert argument | Right alert retrieved |
| Query syntax | SIEM understands it |
| Query target | Right field and value |
| Verdict | Matches reviewed outcome |

---

### Separate Measures Find the Stage

An exam-style set with hidden answers stops the agent from copying them. Measuring retrieval, syntax, target and verdict separately shows whether it failed to fetch, to search or to reason.

---

### Q1: Cases passing the baseline?

3

### Q2: Search measure failing for New Device?

query_target

---

## Task 3: Diagnose the Failure

### Key Learning

The agent searched a platform device identifier in `device.device_name`. The query was valid and returned nothing, and the agent stopped. **A zero-result search only says that query matched nothing.**

---

### Syntax and Meaning

A device name field holds a readable host name; a device ID field holds a platform identifier. The system accepted the query because the field exists, not because it was the right one.

---

### From Symptom to Cause

A failed score says what went wrong; the trace says why. Here the diagnosis had four parts: valid format, wrong field, an empty result wrongly treated as the end, and missing guidance on finding related evidence.

---

### Q1: Field for a platform device identifier?

device.device_id

### Q2: Does one empty search prove absence?

Nay

### Insight

Analysts make exactly this mistake.

---

## Task 4: Improve the Candidate

### Key Learning

Fix 1: use the ID field and retry empty searches with account or source IP. Evidence then showed the device was previously registered, managed, compliant and used with MFA. Fix 2: verdict guidance.

| Verdict | Meaning |
|---------|---------|
| TruePositive | Suspicious condition supported |
| BenignPositive | Accurate alert, authorised or routine activity |
| FalsePositive | Evidence contradicts the alert's condition |
| InsufficientEvidence | Cannot decide |

---

### Two Different Faults

The first fix changed what evidence was retrieved, the second how it was interpreted. Treating them separately kept each change testable.

---

### Why the Verdict Was FalsePositive

The improved search showed a device already registered, managed, compliant and previously used with MFA. The sign-in was real, but the alert's claim that the device was new was not. A routine office sign-in differs: that alert describes real, expected activity.

---

### Q1: Verdict when evidence contradicts an alert condition?

FalsePositive

### Q2: Did fixing the search fix the verdict?

Nay

---

## Task 5: Test for Regressions

### Key Learning

Targeted tests show the change works; the full set shows nothing else broke. Passing five of five proves only those five; add each new failure as a case.

---

### Growing the Set

New failures, edge cases, model or prompt changes and new requirements each become cases.

---

### Q1: Testing that checks for broken behaviour?

Regression

### Q2: Cases passing the final regression?

5

### Q3: Flag?

THM{TRACE_TEST_REGRESS}

---

## Task 6: Conclusion

---

### The Habit to Keep

The value was less the higher score than knowing why the agent had failed and being able to show that it improved.

---

### Q1: Completed

No answer needed.

---

# Tools / Technologies Introduced

- Evaluation workspace, traces, reviewed case set

---

# Cheat Sheet

Baseline, diagnose, change one thing, retest, regress.

---

# Reflection

This is the same loop as tuning a detection rule.

### From a SOC / DFIR POV

- Keep reviewed past alerts as test cases for analysts, rules and AI assistants alike
- Re-run them after any model, prompt or tool change
