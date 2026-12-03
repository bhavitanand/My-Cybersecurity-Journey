# TryHackMe Room: Agent Hardening

**Path:** Stand-alone room (AI agent security)  
**Module Type:** Review portal, no coding  
**Difficulty:** Easy  
**Status:** Completed  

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

- Treat log fields as hostile input to any AI triage
- Check approvals against the exact activity, for humans too
