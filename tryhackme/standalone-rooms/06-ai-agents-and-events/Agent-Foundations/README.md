<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-06-ai-agents-and-events-agent-foundations.svg" alt="Agent Foundations banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Agent Foundations

**Path:** Stand-alone room (AI agents)  
**Module Type:** Hands-on Python  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/agentfoundations"><img src="https://cdn-images.tryhackme.com/room-icons/5f5ed9259575d24307292950-1786411057012" width="110" alt="Agent Foundations room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/agentfoundations"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

What actually makes something an agent, built up in small steps: a plain Python LLM call, LangChain tool calling, validated structured output, LangGraph state and branching, and debugging typical failures. The recurring question is whether an agent is needed at all.

> **Use the simplest workflow that safely solves the task.**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Agents and frameworks | Definitions | ✔ |
| 3 | Basic Python workflow | Fixed path | ✔ |
| 4 | LangChain tools | Tool calling | ✔ |
| 5 | Structured outputs | Pydantic | ✔ |
| 6 | State with LangGraph | Nodes and edges | ✔ |
| 7 | Branching and routing | Conditional edges | ✔ |
| 8 | Debugging | Four failures | ✔ |
| 9 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Basic workflow, automation, agentic workflow
- Runtime decision-making
- Tools as controlled windows into data
- Schemas and validation
- State, routing, human review
- Making failures visible

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Basic workflow")
    n1("Automation")
    n2("Agentic workflow")
    n3("Tools, schemas, state")
    n4("Human review")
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
  root((Agent Foundations))
    Introduction
      Objectives
    Agents and frameworks
      Definitions
    Basic Python workflow
      Fixed path
    LangChain tools
      Tool calling
    Structured outputs
      Pydantic
    State with LangGraph
      Nodes and edges
    Branching and routing
      Conditional edges
    Debugging
      Four failures
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### The Question Behind the Room

The word "agent" is used for everything from a wrapped prompt to a system that plans and acts. The room builds small controlled examples so the difference can be seen before a larger research agent is built in a later room.

---

### Q1: Ready to learn

No answer needed.

---

## Task 2: Agents and Framework Choices

### Key Learning

| Type | Behaviour |
|------|-----------|
| Basic LLM workflow | Fixed path: input, prompt, model, output |
| Automation | Sequence set by code and rules |
| Agentic | Chooses tools, updates state, decides the next step |

| Need | Choose |
|------|--------|
| Fixed and predictable | Plain Python |
| A few controlled tools | LangChain |
| State, branching, retries, approvals | LangGraph |

More freedom means harder testing, evaluation and security.

---

### Why Connect Tools at All

A model only knows its prompt and training. Evidence about an environment sits in endpoint, identity, network and ticket systems, so without controlled access the model produces plausible text from incomplete information.

---

### Q1: Framework for an LLM with a few controlled tools?

LangChain

### Q2: Path of a basic LLM workflow?

Fixed path

---

## Task 3: Basic Python LLM Workflow

**Room Objective:** Run load, prompt, call, print and log, then change the audience of a sample request.

---

### The Value of a Plain Version

With few moving parts you can see the input, the prompt, the output and where an error arose. The log lines record each of those steps. Changing only the audience changes tone and depth while the topic stays.

---

### Q1: Does it use tools?

Nay

### Q2: What changes the response style?

Audience

### Q3: Is this an agent?

Nay

### Q4: Flag after modifying the audience?

THM{basic_llm_workflow_ready}

---

## Task 4: Tool Calling with LangChain

### Key Learning

The `@tool` decorator exposes a function; its name, docstring and types tell the model when to call it. The application, not the model, executes it, so **validate every argument**. The exercise rejected a badly formed CVE ID instead of inventing a record. Frameworks do not make a system safe by default.

---

### Who Decides What

The model may ask for a tool and propose arguments. The program decides which tools exist, checks the arguments and runs them. Returning structured results rather than free text makes them easier to verify.

---

### What the Failed Call Shows

When the request used an ID in the wrong format, the tool rejected it and the agent reported that nothing was found. No record was invented. That is the behaviour to design for: a tool that fails clearly gives the model nothing to dress up.

---

### Q1: Decorator that makes a function a tool?

@tool

### Q2: Flag from the tool script?

THM{langchain_tool_agent_working}

---

## Task 5: Structured Outputs

### Key Learning

A Pydantic schema (summary, needs_tools, risk_level, next_action, confidence) with allowed values rejects inconsistent output before anything downstream trusts it.

| Request type | Risk | Next action |
|--------------|------|-------------|
| invalid | low | reject |
| human_review | high | request review |
| source_lookup | medium | retrieve sources |
| direct_answer | low | answer |

---

### Free Text Versus Fields

"This looks important" cannot be tested; a risk level and next action can. The negative test (an unlisted risk value) shows the validator rejecting output before anything else trusts it.

---

### Confidence by Rule

In the exercise confidence is assigned from the risk level (higher for low risk, lower for high), so it is a documented rule rather than the model's own impression.

---

### Q1: Model validating the output?

StructuredResponse

---

## Task 6: State with LangGraph

### Key Learning

State carries request, type, tool results, errors and answer through nodes; each node returns only the fields it changes. It makes it possible to explain how a conclusion was reached.

---

### State Across Sources

When several sources are queried, state records which were asked, what came back and what is missing, which is the basis for explaining a conclusion.

---

### Nodes and Edges

Nodes are functions that read state and return changes; edges fix the order. The first graph is deliberately linear: load, classify, log, answer. That makes the later branching version a small, visible change.

---

### Q1: Class defining the state?

AgentState

---

## Task 7: Branching and Routing

### Key Learning

A router stores the chosen route in state and `add_conditional_edges` sends execution to one of four branches (answer, retrieve, human review, reject), which rejoin at a final node. Keeping routing in code, not in a prompt, makes it testable.

---

### Routes in the Exercise

Plain questions were answered, a citation request triggered source retrieval, risky or ambiguous requests went to a person and an empty request was rejected.

---

### Safe Default

Anything the router does not recognise is rejected, not answered. Defaulting to the restrictive path is the same principle as deny by default.

---

### Q1: Framework best for state, routing and branching?

LangGraph

### Q2: Flag from the branching script?

THM{branching_logic_verified}

---

## Task 8: Debugging Common Failures

### Key Learning

| Failure | Detection and fix |
|---------|-------------------|
| Invalid tool input | Tool returns a safe error |
| Missing state update | Node must return its changes |
| Wrong routing | Use the real classifier, compare |
| Hallucinated tool use | Check the claim against a tool call log |

---

### Why Agent Faults Hide

A script usually fails loudly. An agent can pick the wrong route and still return fluent text.

---

### Questions a Good Trace Answers

Which request arrived, which route and tool were chosen, what came back, what changed in state, whether output was valid and what errors were recorded.

---

### Q1: Flag from the debugging script?

THM{agent_failure_debugged}

### Insight

> [!TIP]
> "The agent says it checked" is not evidence. The log of actual calls is.

---

## Task 9: Conclusion

---

### Order of Adoption

Start with the plain script and add tools, state and branching only when a requirement forces it, since each addition brings new things to test and secure.

---

### Q1: All done

No answer needed.

---

# Tools / Technologies Introduced

- LangChain, LangGraph, Pydantic, Python logging

---

# Cheat Sheet

| Check | Question |
|-------|----------|
| Need | Does it really need runtime decisions? |
| Tools | Minimal, validated? |
| Output | Schema enforced? |
| Trace | State, routes and calls logged? |

---

# Reflection

Most of the safety came from ordinary engineering around the model.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Require tool-call logs from any AI assistant used in investigations
> - Verify cited evidence before acting on a summary
