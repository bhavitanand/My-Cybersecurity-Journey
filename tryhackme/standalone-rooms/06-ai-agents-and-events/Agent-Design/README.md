<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-06-ai-agents-and-events-agent-design.svg" alt="Agent Design banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Agent Design

**Path:** Stand-alone room (AI agents; follows an Agent Discovery scenario)  
**Module Type:** Design theory with a builder challenge  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/agentdesign"><img src="https://cdn-images.tryhackme.com/room-icons/5f5ed9259575d24307292950-1785342463643" width="110" alt="Agent Design room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/agentdesign"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Specifying an alert-investigation agent for NorthStar Fashion before any code: role and scope, tool boundary, context, state and memory, human review and stop conditions, and a structured output.

> **The agent supports the investigation; the human owns the decision.**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1-2 | Introduction, discovery to design | Why design first | ✔ |
| 3 | Role and scope | Boundary | ✔ |
| 4 | Tool boundary | Minimum safe access | ✔ |
| 5 | Context, state, memory | Evidence visibility | ✔ |
| 6 | Oversight and stops | Safe stop | ✔ |
| 7 | Structured output | Reviewable output | ✔ |
| 8-9 | Builder, conclusion | Assembly | ✔ |

---

# Key Concepts Covered (Module-Level)

- Scope boundary
- Investigation tools versus action tools
- Context, state, memory
- Review points, stop conditions, retry limits
- Evidence provenance and controlled values

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Task")
    n1("Investigate with read tools")
    n2("Update state")
    n3("Review point")
    n4("Action tool")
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
  root((Agent Design))
    Introduction, discovery to design
      Why design first
    Role and scope
      Boundary
    Tool boundary
      Minimum safe access
    Context, state, memory
      Evidence visibility
    Oversight and stops
      Safe stop
    Structured output
      Reviewable output
    Builder, conclusion
      Assembly
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### Position in the Series

Discovery had examined NorthStar Fashion's problem, workflow and oversight. This room turns that into requirements before implementation.

---

### Q1: Ready

No answer needed.

---

## Task 2: From Discovery to Design

### Key Learning

Design states what the agent is for, may access, must never do, how it handles doubt and where people are involved. "Investigate alerts" becomes: gather approved evidence, correlate, summarise, recommend priority and hand to the engineer.

---

### Autonomy Needs a Specification

Because an agent chooses tools and branches during execution, anything left undefined is decided at run time. The aim is the simplest behaviour that safely supports the workflow, not the most autonomous.

---

### Q1: What defines behaviour before implementation?

Agent design

### Q2: What do the design questions reduce?

Ambiguity

### Q3: What can a vague design create?

Risk

---

## Task 3: Role and Scope

### Key Learning

Starts when an alert is available; ends with a summary and recommendation. No blocking, disabling, closing, changing controls, deleting evidence, inventing facts or looping.

---

### Four Questions for a Role

What does it help with, what may it use, what does it produce and which decisions stay human. A role like "handles alerts automatically" fails all four.

---

### Allowed Responsibilities

Read alert details, extract users, addresses, devices and times, query approved sources, search past notes, find related alerts, correlate, summarise, recommend a priority and ask for help when evidence is missing or conflicts.

---

### Q1: What describes responsibility?

Role

### Q2: What happens to a choice that exceeds investigation support?

Rejected

---

## Task 4: Tool Boundary

### Key Learning

The prompt describes the role; the **tools** define real capability.

| Inside | Outside |
|--------|---------|
| get_alert_details | disable_account |
| check_ip_reputation | close_alert |
| search_previous_notes | |
| find_related_alerts | |

Ask whether a tool is safe and necessary for this role, not whether it is useful to security. The agent can recommend an action instead of performing it.

---

### Recommending Instead of Acting

Rejecting an action tool still leaves a way to be useful: the agent states that containment should be considered, or that evidence suggests low priority pending review.

---

### Tool Checklist

Does it support the role, is its purpose narrow, does it return evidence, can it change anything, could misuse hurt the business and should a person approve it instead.

---

### Q1: What extends capability?

Tools

### Q2: Should the agent modify systems?

Nay

---

## Task 5: Context, State and Memory

### Key Learning

| Concept | Meaning |
|---------|---------|
| Context | What the model sees this run; keep it relevant |
| State | What the workflow tracks: evidence checked, missing items, confidence, review flag |
| Memory | Reused across runs; approved notes only, with source shown, treated as supporting and possibly stale |

---

### Too Much Context

Unrelated employee data, every historical alert or unverified material adds privacy risk and can mislead the model.

---

### State Fields Worth Keeping

Alert identifiers and type, entities, evidence checked, related alerts, timeline, missing evidence, confidence, recommended priority, final summary and whether human review is required. These let an engineer trace a high priority back to its support.

---

### Q1: What tracks progress?

State

### Q2: Information available during a run?

Context

---

## Task 6: Oversight and Stop Conditions

### Key Learning

Require review for missing or contradictory evidence, possible account compromise, high or critical priority, low confidence or unavailable sources. Stop on repeated tool errors, out-of-scope requests and the retry limit. Uncertainty is a valid result; an unreachable reputation source does not mean the address is clean.

---

### Review Points Versus Stop Conditions

A review point means a person must look; a stop condition means the agent must not go further. Retries need a limit, after which evidence is marked unavailable.

---

### Safe Behaviour in Common Failures

| Situation | Safe response |
|-----------|---------------|
| Reputation source down | Record as missing, do not assume safe |
| Alerts conflict | Require review |
| High-risk recommendation | Send to engineer |
| Tool keeps failing | Stop at retry limit |
| Scope unclear | Stop and ask |

---

### Q1: Who owns the final decision?

The engineer

### Q2: Should agents retry forever?

Nay

### Q3: What should missing evidence trigger?

Human review

---

## Task 7: Structured Output

### Key Learning

Output is a separate contract from state: alert ID, run status, summary, entities, evidence with source and time and limitation, timeline, contradictions, missing evidence, priority with rationale, review flag (always true) and stop reason.

| run_status | recommended_priority |
|------------|----------------------|
| ready_for_review, needs_human_input, insufficient_evidence, tool_failure, out_of_scope | low, medium, high, critical, undetermined |

A model-generated confidence percentage means little unless its calculation is defined.

---

### Validating the Result

Check required fields, allowed values, a source for each finding, visible gaps, a stop reason for halted runs and no claim that any containment happened.

---

### Q1: Value when evidence supports no priority?

Undetermined

### Q2: What should not replace supporting evidence?

Confidence

---

## Task 8: Agent Spec Builder

**Key Learning:** A design must be both complete and safe.

---

### Complete and Safe

A specification that lists everything but allows account disabling fails, and so does a cautious one that omits stop conditions or output fields.

---

### Q1: Flag?

THM{agent_design_ready}

---

## Task 9: Conclusion

### Q1: All done

No answer needed.

---

# Tools / Technologies Introduced

- Design specification; no code

---

# Cheat Sheet

| Principle | Test |
|-----------|------|
| Scope | Human decides |
| Minimum access | Read, not act |
| Visibility | Traceable evidence |
| Safe stop | Stops when evidence fails |
| Reviewable | Fixed schema |

---

# Reflection

These rules describe good L1 triage practice as much as agent design.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Treat alert content as untrusted input to the agent (possible prompt injection)
> - Audit the agent's permissions like any service account
