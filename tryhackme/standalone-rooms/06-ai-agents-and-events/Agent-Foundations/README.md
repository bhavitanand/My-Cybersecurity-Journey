# TryHackMe Room: Agent Foundations

**Path:** Stand-alone room (AI agents)  
**Module Type:** Hands-on Python  
**Difficulty:** Easy  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 1: Introduction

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

### Q1: Flag from the debugging script?

THM{agent_failure_debugged}

### Insight

"The agent says it checked" is not evidence. The log of actual calls is.

---

## Task 9: Conclusion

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

- Require tool-call logs from any AI assistant used in investigations
- Verify cited evidence before acting on a summary
