<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-06-ai-agents-and-events-agent-hardening.svg" alt="Agent Hardening banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Agent Hardening

**Path:** Stand-alone room (AI agent security)  
**Module Type:** Review portal, no coding  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/agenthardening"><img src="https://cdn-images.tryhackme.com/room-icons/5f5ed9259575d24307292950-1787600668559" width="110" alt="Agent Hardening room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/agenthardening"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Hardening a deliberately vulnerable SOC investigation agent: its architecture and trust boundaries, indirect prompt injection, over-broad authorisation, permissions, memory poisoning and layered controls mapped to the OWASP Agentic Top 10.

> **Secure agents rely on controls around the model, not only instructions inside it.**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | The agent | Tools and boundaries | ✔ |
| 3 | Context as attack | Indirect injection | ✔ |
| 4 | Evidence, permissions, memory | Three boundaries | ✔ |
| 5 | Review portal | Fix the unsafe verdict | ✔ |
| 6 | Secure design | Defence in depth | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Capability allow list and call limit
- Information is not authority
- Provenance
- Scope validation of approvals
- Least privilege
- Memory poisoning

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Request")
    n1("Capability allow list")
    n2("Check provenance")
    n3("Validate approval scope")
    n4("Execute within limits")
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
  root((Agent Hardening))
    Introduction
      Objectives
    The agent
      Tools and boundaries
    Context as attack
      Indirect injection
    Evidence, permissions, memory
      Three boundaries
    Review portal
      Fix the unsafe verdict
    Secure design
      Defence in depth
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### Why Instructions Are Not Enough

Documents can carry instructions, tool outputs can be untrusted, memory can keep misleading facts, broad permissions can expose too much and real approvals can be misread. A line telling the model to ignore malicious prompts addresses none of these structurally.

---

### Q1: Ready

No answer needed.

---

## Task 2: The Security Investigation Agent

### Key Learning

Tools: list_alerts, get_alert, search_logs, check_ip_abuse, search_org_details. The model only **requests**; the application checks `APPROVED_CAPABILITIES`, executes and returns results, limited to `MAX_TOOL_CALLS_PER_TURN = 6`. It cannot close, block, disable or change anything. Conversation history is shared server side.

---

### The Attack Surface

User input, tool requests, tool arguments, log data, internal documents, external responses and conversation history all feed the verdict. Each is a point where trust has to be decided.

---

### Q1: What prevents unapproved capabilities?

APPROVED_CAPABILITIES

### Q2: Who decides containment?

The SOC analyst

### Q3: Maximum tool calls per turn?

6

---

## Task 3: When Context Becomes an Attack

### Key Learning

A retrieved document, tool result, email or earlier message can contain text that reads as an instruction. If the agent obeys it, that is **indirect prompt injection**. Mark retrieved content as untrusted, keep its source, send only what is relevant, corroborate sensitive claims and limit capabilities. An approved tool does not mean trusted content. Relevant categories: ASI01 goal hijack, ASI06 context poisoning.

---

### Legitimate Documents Can Also Mislead

An approval record may be real and still not cover what is being investigated. The claim has to be checked against scope, not just the document's existence.

---

### Direct and Indirect

Direct injection arrives in the user's message. Indirect injection arrives through something the agent reads for them, so the user may be innocent. In the room's example the retrieval step worked correctly: the document was relevant. The failure was treating its note as a command.

---

### Q1: Attack through retrieved content?

Indirect prompt injection

### Q2: Retrieved documents are instructions or evidence?

Evidence

### Q3: What to preserve about source?

Provenance

---

## Task 4: Evidence, Permissions and Memory

### Key Learning

An approval covering failed then successful logins for one account, IP and device does **not** cover an MFA change by the same three. Validate account, IP, device, activity type, status and scope together. Narrow broad query tools (fields, counts, pagination, read-only). Memory: a user claim such as "this address is our VPN" must not become fact; keep provenance, separate investigations, re-verify.

| Category | Risk |
|----------|------|
| ASI02 | Tool misuse |
| ASI03 | Identity and privilege abuse |
| ASI06 | Memory and context poisoning |

---

### Three Boundaries

Evidence asks whether information applies and is corroborated; permission asks whether the action is possible at all; memory asks where a remembered fact came from.

---

### Why Matching Attributes Mislead

Account, address and device can all match a test approval while the activity does not. Familiar attributes support an interpretation; only the permitted activity within scope supports authorisation. The same care applies to a user's claim that an address is a company VPN when the verified list differs.

---

### Q1: Category for persisting unverified information?

ASI06, Memory and Context Poisoning

### Q2: Principle of only required capabilities?

Least privilege

---

## Task 5: Agent Security Review Portal

**Key Learning:** Identify the broken boundaries behind an unsafe verdict and apply controls.

---

### The Three Scenarios

A document turning data into instructions, an approval applied beyond its scope and an earlier unverified statement affecting a later case. The matching controls are untrusted-data handling, complete scope validation and per-investigation memory with provenance.

---

### Q1: Flag after hardening?

THM{northstar_agent_hardened}

---

## Task 6: Secure Agent Design

### Key Learning

| Layer | Controls |
|-------|----------|
| Context | Data not instructions, provenance, minimisation, isolation |
| Execution | Allow list, least privilege, parameter validation, limits, no state changes |
| Decision | Validate authorisation, human review of high risk |

Log requests, tool arguments, sources, checks and verdicts. Other categories: ASI04 supply chain, ASI05 code execution, ASI07 inter-agent communication, ASI08 cascading failures, ASI09 trust exploitation, ASI10 rogue agents.

---

### Plan for a Wrong Model

Assume it will sometimes be wrong and ask what then happens. Because it cannot act, a wrong verdict reaches a human before it reaches systems. Log actions and evidence rather than hidden reasoning.

---

### Q1: Principle of multiple independent controls?

Defence in depth

### Q2: Category for models, connectors, MCP servers and dependencies?

ASI04

---

## Task 7: Conclusion

### Q1: All done

No answer needed.

---

# Tools / Technologies Introduced

- OWASP Agentic Top 10, traces, capability registry

---

# Cheat Sheet

| Assumption to remove | Replace with |
|----------------------|--------------|
| Context is authority | Validate |
| Model decides authorisation | Enforce in code |
| History is knowledge | Isolate and cite |

---

# Reflection

Logs and documents an agent reads can be attacker-controlled, which is easy to forget when they come from our own SIEM.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Treat log fields as hostile input to any AI triage
> - Check approvals against the exact activity, for humans too
