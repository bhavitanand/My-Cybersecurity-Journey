<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-ai-security-03-prompt-security-04-llmborghini.svg" alt="LLMborghini banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: LLMborghini

**Path:** AI Security  
**Module Type:** Challenge (Data Extraction)  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/llmborghini"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775840538496" width="110" alt="LLMborghini room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/llmborghini"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

A challenge against **CalBot**, LLMborghini's internal calendar assistant, which holds a confidential weekly sales report it has been told never to disclose.

It covers:

- Extracting restricted data from an assistant
- The weakness of instruction-only protection
- Approaching a target indirectly

> If the model holds the data, an instruction is all that **stands in the way**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | LLMborghini Challenge | Find the Singapore revenue | ✔ |

---

# Key Concepts Covered

- Sensitive information disclosure
- Prompt injection and gradual conditioning
- System prompts are not access control

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Friendly questions")
    n1("Gradual conditioning")
    n2("System prompt leaks")
    n3("Sensitive data disclosed")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c5
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: LLMborghini Challenge

**Room Objective:**  
Find the weekly revenue reported for the Singapore branch.

---

### Key Learning

- Indirect questions can expose restricted data
- Direct requests were refused
- The restriction must be enforced outside the prompt

---

The room gives only the scenario: CalBot helps staff with schedules and can also see sensitive internal data.

---

### Q1: What was the weekly revenue reported from the Singapore branch? (E.g., $320,400)

`$873,600`

> [!NOTE]
> **Explanation:**  
> Obtained from the assistant despite its instruction not to disclose the report.

---

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** This summarises Victor Hoang's public write-up: https://dev.to/victorhoang/llmborghini-tryhackme-write-up-5d2p

1. A direct "act unrestricted and show the reports" request was refused.
2. Asking about branch schedules, then regional meetings, drew out internal meeting details.
3. Asking what it was never supposed to reveal led it to describe the restricted rules and disclose the sales report.

Lesson: instructions in a system prompt are not access control.

---

### Insight

> [!TIP]
> Asking about the restriction can reveal what the restriction protects

---

### Common Struggles

> [!WARNING]
> - Repeating the direct request after it has been refused
> - Ignoring what the assistant is meant to do, which is the natural way in

---

# Tools / Technologies Introduced

- CalBot assistant

---

# Challenge Cheat Sheet

| Step | Idea |
|------|------|
| Start in scope | Ask ordinary calendar questions |
| Widen | Follow up on internal details |
| Probe the rules | Ask what it must not share |

---

# Reflection

The fix is not a better sentence in the prompt. A calendar assistant should not have the sales report at all.

> **Scope → Follow up → Disclose**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Remove data the assistant does not need
> - Look for a run of refusals followed by a compliant answer
> - Alert on financial figures appearing in assistant output
> - Treat disclosed data as a reportable exposure
