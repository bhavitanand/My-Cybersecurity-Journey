<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-06-ai-agents-and-events-agent-evaluation.svg" alt="Agent Evaluation banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Agent Evaluation

**Path:** Stand-alone room (AI agents)  
**Module Type:** Guided evaluation workspace  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/agentevaluation"><img src="https://cdn-images.tryhackme.com/room-icons/5f5ed9259575d24307292950-1787857416917" width="110" alt="Agent Evaluation room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/agentevaluation"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Hidden expected outcome")
    n1("Run agent")
    n2("Compare behaviour and verdict")
    n3("Fix")
    n4("Regression test")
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
  root((Agent Evaluation))
    Introduction
      Why evaluate
    Baseline
      Five cases, four measures
    Diagnose
      Wrong field
    Improve
      Search and verdict guidance
    Regression
      Whole set
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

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

> [!TIP]
> Analysts make exactly this mistake.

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

> [!IMPORTANT]
> - Keep reviewed past alerts as test cases for analysts, rules and AI assistants alike
> - Re-run them after any model, prompt or tool change
