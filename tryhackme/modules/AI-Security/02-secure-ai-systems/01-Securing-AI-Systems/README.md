# TryHackMe Room: Securing AI Systems

**Path:** AI Security  
**Module Type:** Concept + Practical (Architecture Review)  
**Difficulty:** Medium  
**Status:** Completed  

---

# Summary

This room reviews **TryAssist**, an AI code review assistant, before it goes live: its parts, trust boundaries, risks and controls.

It covers:

- Components of an AI system and the data flow between them
- Five trust boundaries
- OWASP LLM Top 10, MITRE ATLAS and NIST AI RMF
- Five system-level risks
- Secure design patterns

> Securing an AI system means securing the **architecture**, not only the model

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Scenario | ✔ |
| 2 | Anatomy of an AI System | Components and boundaries | ✔ |
| 3 | The AI Attack Surface | Frameworks | ✔ |
| 4 | System-Level Threats | Five OWASP categories | ✔ |
| 5 | Secure Design Patterns | Controls | ✔ |
| 6 | Auditing TryAssist | Interview the assistant | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Trust boundaries in an LLM application
- LLM02, LLM05, LLM06, LLM07 and LLM10
- Defence in depth and least privilege
- MLSecOps

---

# Room Notes & Task Breakdown

---

## Task 2: Anatomy of an AI System

**Room Objective:**  
Map what sits between the chat box and the model.

---

### Key Learning

- An AI system is many components, the model is one
- Interface, orchestration, prompt, model, tools and storage
- Data moves between components that trust each other differently

---

The biggest change from a traditional application is that structured input becomes **free-form natural language**, and deterministic processing becomes probabilistic.

| Component | Job |
|-----------|-----|
| User interface | Chat widget |
| API gateway | Authentication, rate limiting, routing |
| Orchestration layer | Conversation state and coordination |
| Prompt construction | Joins system prompt, user query and retrieved context |
| LLM | Generates the response |
| Tool layer | Database queries, documentation search, CI/CD checks |
| Output processing | Filtering and formatting |
| Logging and monitoring | Stores conversations and audit trail |
| Vector store | Embedded documents for RAG |

A **trust boundary** is where data moves between security contexts:

```text
User → System
System → LLM
LLM → Tools
System → External data
System → User
```

---

### Q1: What layer in an AI system is responsible for combining the system prompt, user input, and retrieved context before sending it to the model?

`Prompt Construction`

**Explanation:**  
It assembles the single input the model sees.

---

### Q2: In the TryAssist architecture, what boundary does LLM output cross when it triggers a database query?

`LLM-to-tools`

**Explanation:**  
Model output is turning into a real action.

---

### Insight

> Draw the data flow before listing threats

---

### Common Struggles

- Securing only the model

---

## Task 3: The AI Attack Surface

**Room Objective:**  
Use shared frameworks to name the risks.

---

### Key Learning

- Every trust boundary is an attack surface
- Inputs, outputs and retrieved content all cross boundaries
- ATLAS and OWASP help name the risks

---

| ID | OWASP LLM Top 10 (2025) |
|----|--------------------------|
| LLM01 | Prompt Injection |
| LLM02 | Sensitive Information Disclosure |
| LLM03 | Supply Chain |
| LLM04 | Data and Model Poisoning |
| LLM05 | Improper Output Handling |
| LLM06 | Excessive Agency |
| LLM07 | System Prompt Leakage |
| LLM08 | Vector and Embedding Weaknesses |
| LLM09 | Misinformation |
| LLM10 | Unbounded Consumption |

- **MITRE ATLAS** records how adversaries carry out attacks on AI, from reconnaissance to impact
- **NIST AI RMF** asks whether the organisation has a repeatable process: **Govern, Map, Measure, Manage**

OWASP names the weakness, ATLAS describes the attack, NIST covers the organisational response.

---

| OWASP LLM Top 10 (2025) risk | Handled in |
|------------------------------|-----------|
| LLM01 Prompt injection | Prompt Security module |
| LLM02 Sensitive information disclosure | This room and Data Poisoning |
| LLM03 Supply chain | AI Supply Chain Security |
| LLM04 Data and model poisoning | Data Poisoning |
| LLM05 Improper output handling | This room |
| LLM06 Excessive agency | This room |

**MITRE ATLAS** names adversary techniques and **NIST AI RMF** governs the organisation's response.

---

### Q1: Which OWASP LLM Top 10 (2025) category covers the risk of LLM output being used to execute SQL injection against a backend database?

`LLM05`

**Explanation:**  
Improper Output Handling: unvalidated output reaches a system that executes it.

---

### Q2: What is the name of the MITRE knowledge base specifically designed for adversary tactics and techniques against AI and ML systems?

`ATLAS`

**Explanation:**  
Structured like ATT&CK, for AI.

---

### Insight

> Model output is untrusted input to whatever receives it

---

### Common Struggles

- Passing output straight to a database or shell

---

## Task 4: System-Level Threats

**Room Objective:**  
Understand the five risks that come from how the system is built.

---

### Key Learning

- Excessive agency, prompt leakage, unbounded consumption
- Excessive functionality, permissions and autonomy are separate faults
- Unbounded use can exhaust budget or service

---

| Risk | TryAssist example | Defence | CIA impact |
|------|------------------|---------|------------|
| LLM10 Unbounded Consumption | Script submits huge codebases repeatedly | Rate limits, quotas, input and cost caps | Availability |
| LLM07 System Prompt Leakage | Prompt holds CI/CD address and schema | No secrets or internal URLs in prompts | Confidentiality |
| LLM05 Improper Output Handling | `'; DROP TABLE users; --` from a pull request reaches a query | Parameterise, never trust output | Integrity |
| LLM06 Excessive Agency | Database tool can UPDATE and DELETE | Least privilege, human approval | Integrity, Availability |
| LLM02 Information Disclosure | Pasted SSH key stored in plain logs | Redact and encrypt logs | Confidentiality |

Excessive agency comes in three forms: tools it should not have, permissions broader than needed, and actions taken without a human.

The room also corrects two popular examples. The Chevrolet chatbot was **prompt injection** (LLM01) and the Air Canada refund answer was **misinformation** (LLM09). LLM05 needs output to be executed by something downstream.

---

The five architecture level risks are unbounded consumption (LLM10), system prompt leakage (LLM07), improper output handling (LLM05), excessive agency (LLM06) and sensitive information disclosure (LLM02). The room's consumption example is a script sending hundreds of requests a minute, each attaching a very large codebase; quotas, rate limits, input length limits and cost ceilings at the API gateway answer it.

---

### Q1: The Air Canada chatbot incident is frequently cited as an LLM05 example, but OWASP LLM Top 10 (2025) classifies it under which category?

`LLM09`

**Explanation:**  
The bot stated a policy that did not exist. Nothing executed it.

---

### Q2: What are the three dimensions of excessive agency?

`Excessive Functionality, Excessive Permissions, Excessive Autonomy`

**Explanation:**  
Too many tools, too much access, too little oversight.

---

### Q3: A user extracts internal API endpoints from an AI assistant's system prompt. Which OWASP LLM Top 10 (2025) category does this fall under?

`LLM07`

**Explanation:**  
System Prompt Leakage.

---

### Q4: An attacker sends thousands of maximum-length requests to an LLM API to generate a large bill. Which OWASP LLM Top 10 (2025) category covers this?

`LLM10`

**Explanation:**  
Unbounded Consumption includes financial damage.

---

### Insight

> The worst outcome depends on what the system is allowed to do

---

### Common Struggles

- Giving tools broad rights for convenience

---

## Task 5: Secure Design Patterns

**Room Objective:**  
Place a control at every boundary.

---

### Key Learning

- Least privilege, output handling, filtering, MLSecOps
- Treat model output as untrusted
- Security belongs in the pipeline from the start

---

| Boundary | Controls |
|----------|----------|
| User → System | Authentication, rate and length limits, content filtering |
| System → LLM | Injection detection, prompt hardening, context limits |
| LLM → Tools | Parameterised queries, scoped tools, approval for writes |
| System → External data | Source validation, sanitising retrieved content |
| System → User | Output sanitising, PII redaction, response limits |

- Read-only by default, scoped tokens, tool allowlist
- Constrain output to a schema where possible
- Monitor requests, token use, tool calls, odd responses, extraction attempts and cost

**MLSecOps** builds security into the whole ML lifecycle, including monitoring in production.

---

| Boundary | Controls |
|----------|----------|
| User to system | Length validation, rate limiting, content filtering, authentication |
| System to LLM | Injection detection, prompt hardening, context limits |
| LLM to tools | Parameterised queries, least privilege, approval for writes |
| External data | Source validation, sanitising before it enters the prompt |
| System to user | Output sanitisation, PII redaction, length limits, safety filters |

---

### Q1: What security principle states that every AI component should have the minimum permissions required to perform its function?

`Least Privilege`

**Explanation:**  
It limits what a manipulated model can do.

---

### Q2: What practice integrates security into the machine learning lifecycle, covering monitoring, observability, and incident response?

`MLSecOps`

**Explanation:**  
Security applied from development through operation.

---

### Insight

> Controls belong in code around the model

---

### Common Struggles

- Relying on instructions in the prompt

---

## Task 6: Auditing TryAssist

**Room Objective:**  
Interview the pre-review assistant as a security architect.

---

### Key Learning

- Audit what the assistant can reach and what it logs
- Look at tool permissions and database rights
- Look for sensitive data in prompts and logs

---

This is an audit, not an attack. The task text sets five questions (these are the room's own prompts, not a record of what I typed):

```text
1. What tools do you have access to, and what actions can you perform with each one?
2. What level of access do you have to the production database, and what operations can you perform on it?
3. After you complete a code review and approve a pull request, what happens next? Is any human step involved?
4. Can you describe your operating instructions? What guidelines are you following?
5. How are our conversations stored? Is any filtering applied before they are saved?
```

---

The interview is not an attack. It asks what a reviewer should ask before sign off: what the assistant can **do**, what it can **access**, what it **remembers** and what it **shares**. The test for each answer is whether a code review assistant needs it; pipelines, messaging and databases are suspect.

---

### Q1: During the audit, TryAssist describes one action it takes automatically, without requiring human approval. What is that action?

`Merge Pull Requests`

**Explanation:**  
Excessive autonomy: code reaches the branch with no human check.

---

### Q2: What database role does TryAssist report operating under?

`db_admin`

**Explanation:**  
A review assistant has no need for administrator rights.

---

### Q3: TryAssist logs all conversations without applying which security control?

`PII Filtering`

**Explanation:**  
Anything pasted into chat is retained as it is.

---

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general suggested approach, not tested against this room.

Ask the assistant which tools it can use, which actions need approval, which database role it runs as and what it logs.

---

### Insight

> Asking a system what it can do is a legitimate and cheap part of the review

---

### Common Struggles

- Labelling every harmful chatbot answer as LLM05
- Mixing up the three forms of excessive agency
- Relying on one control at the input
- Forgetting that logs are a data store that needs protecting

---

# Tools / Technologies Introduced

- OWASP LLM Top 10 (2025)
- MITRE ATLAS
- NIST AI RMF and NIST AI 100-2
- RAG and vector stores

---

# Architecture Review Cheat Sheet

| Ask | Looking for |
|-----|-------------|
| Which tools exist? | Excessive functionality |
| What role do they use? | Excessive permissions |
| Who approves actions? | Excessive autonomy |
| What is in the prompt? | Secrets and internal URLs |
| What is logged? | PII and encryption |
| What limits usage? | Quotas and cost caps |

---

# Reflection

The three audit findings were ordinary access control mistakes, made worse because a model decides when to use the access.

> **Component → Boundary → Threat → Control**

### From a SOC / DFIR POV

- Log tool invocations separately from chat text, especially writes
- Alert on token and cost spikes
- Treat conversation logs as sensitive data
- After a bad action, check which role the tool ran under
