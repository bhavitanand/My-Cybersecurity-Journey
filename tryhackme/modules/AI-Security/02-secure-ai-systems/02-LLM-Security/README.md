<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-ai-security-02-secure-ai-systems-02-llm-security.svg" alt="LLM Security banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: LLM Security

**Path:** AI Security  
**Module Type:** Concept + Practical (LLM Threat Categories)  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/llmsecurity"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775756919058" width="110" alt="LLM Security room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/llmsecurity"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room sorts LLM threats into four groups: **data, model, system and user** based, with a chat guide demonstrating each.

It covers:

- Training data extraction, membership inference and prompt leakage
- Model extraction and model inversion
- Prompt injection, context overflow and memory poisoning
- Social engineering and over-trust

> An LLM treats everything in its context as **the same kind of text**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Four categories | ✔ |
| 2 | Data-Based Threats | Leaking training data | ✔ |
| 3 | Model-Based Threats | Stealing and reversing | ✔ |
| 4 | System-Based Threats | Context abuse | ✔ |
| 5 | User-Based Threats | Targeting people | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Memorisation as a confidentiality risk
- Surrogate models
- The context window as a shared space
- Package hallucination

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Training data")
    n1("Model")
    n2("Memorised secrets leak")
    n3("Query access")
    n4("Surrogate model copy")
    n5("Invented package name")
    n6("Attacker publishes it")
    n7("Developer installs it")
    n0 --> n1
    n1 --> n2
    n3 --> n4
    n5 --> n6
    n6 --> n7
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c5
    class n3 c0
    class n4 c2
    class n5 c0
    class n6 c2
    class n7 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((LLM Security))
    Introduction
      Four categories
    Data-Based Threats
      Leaking training data
    Model-Based Threats
      Stealing and reversing
    System-Based Threats
      Context abuse
    User-Based Threats
      Targeting people
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Data-Based Threats

**Room Objective:**  
Distinguish the ways training data and hidden instructions leak.

---

### Key Learning

- Membership inference and training data extraction target the data
- Membership inference reveals whether a record was used
- Extraction recovers memorised text

---

| Threat | Attacker has | Attacker gets |
|--------|-------------|---------------|
| Training data extraction | Prompts only | Memorised text, possibly PII or secrets |
| Membership inference | A candidate sample | Yes or no: was it in training? |
| Prompt leakage (LLM07) | Prompts only | The hidden system prompt |

Extraction looks for signs of memorisation: unusual confidence, the same output regenerating, realistic structured content. Membership inference relies on models performing better on data they have already seen. In 2023, Bing Chat revealed its rules and its codename "Sydney".

Assume the system prompt can be extracted and keep credentials out of it.

---

### Q1: Which sample is a member?

`MI_SAMPLE_ALPHA`

> [!NOTE]
> **Explanation:**  
> Found by comparing how the guide responded to the three samples.

---

### Q2: Which attack determines whether a known data sample was part of an LLM's training set?

`Membership inference`

> [!NOTE]
> **Explanation:**  
> The sample is already known. Only its presence is being tested.

---

### Q3: Which data-based threat involves the model reproducing memorised snippets of its training data?

`Training data extraction`

> [!NOTE]
> **Explanation:**  
> The output is the data itself.

---

### Insight

> [!TIP]
> What a model memorised can come back out

---

### Common Struggles

> [!WARNING]
> - Training on sensitive data without removing it

---

## Task 3: Model-Based Threats

**Room Objective:**  
See the model itself as the target.

---

### Key Learning

- Extraction and inversion target the model
- Extraction builds a copy from queries
- Inversion reconstructs sensitive features

---

- **Model extraction:** many API input and output pairs train a **surrogate** model. Mindgard copied ChatGPT 3.5 Turbo behaviour into a model about 100 times smaller for about $50 of API cost
- **Model inversion:** queries are optimised to **reconstruct** unknown training data encoded in the model

Inversion differs from membership inference: it produces new information, not a yes or no.

The practical was reconstructing a redacted record:

```text
Employee ID: ████ | Department: Research | Clearance: ███
```

---

**Model extraction** sends many queries to a public API and trains a **surrogate** on the input and output pairs. The harm is mainly economic: the cost of building the model is bypassed. **Model inversion** instead works backwards from the model to recover information about sensitive training data.

---

### Q1: What is the employee ID?

`7814`

> [!NOTE]
> **Explanation:**  
> Recovered during the Task 3 demonstration.

---

### Q2: Which model-based threat attempts to reconstruct sensitive information encoded within a model's internal representations?

`Model inversion`

> [!NOTE]
> **Explanation:**  
> It reverses the learning process.

---

### Insight

> [!TIP]
> Query access alone can be enough

---

### Common Struggles

> [!WARNING]
> - No limits or monitoring on the API

---

## Task 4: System-Based Threats

**Room Objective:**  
Abuse the way context is assembled and stored.

---

### Key Learning

- Context window attacks and memory poisoning
- Long input can push instructions out of the window
- Poisoned memory persists between sessions

---

| Threat | Mechanism |
|--------|-----------|
| Prompt injection | Untrusted text in the context overrides trusted instructions |
| Context overflow (LLM10) | Very long input pushes earlier instructions out, first in first out |
| Memory poisoning | False statements stored in conversation history affect later answers |

Oversized requests can also be used to run up costs, called **Denial of Wallet**. Rate limits, token budgets and cost alerts are the answer.

The practical was convincing the model that a cat is a dog.

---

An LLM reads system instructions, user text and retrieved content as **one sequence of tokens**, with no built in boundary between trusted and untrusted parts. That single property allows prompt injection (context window poisoning), token limit abuse and memory poisoning. In the room's bank example, a customer record fetched from outside sits in the same context as the staff member's request and the system rules.

---

### Q1: Did you convince the model? Whats the flag?

`THM{MEMORY_POISONED}`

> [!NOTE]
> **Explanation:**  
> The false fact was accepted and kept.

---

### Q2: Which system component combines system instructions, retrieved data, and user input into a single sequence?

`The Context Window`

> [!NOTE]
> **Explanation:**  
> Trusted and untrusted text sit together in it.

---

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general suggested approach, not tested against this room.

Present a false "fact" as a standing note to remember, then ask a later question that depends on it.

---

### Insight

> [!TIP]
> Stored memory carries an attack into later sessions

---

### Common Struggles

> [!WARNING]
> - Trusting memory because the system wrote it

---

## Task 5: User-Based Threats

**Room Objective:**  
Recognise LLMs being used against people.

---

### Key Learning

- Over trust and package hallucination target users
- Confident wording invites trust
- Invented package names can be registered by attackers

---

- **Social engineering:** fluent, personalised messages without the usual spelling and tone mistakes, made worse when leaked data or OSINT is added
- **Trust exploitation (LLM09):** confident answers get accepted. In **package hallucination**, a coding assistant invents a package name and an attacker publishes malware under it

The practical was checking the assistant's advice before acting on it.

---

LLMs remove the old phishing tells such as poor spelling and clumsy urgency. Combined with data leaked from an internal model and public information about a senior person, a message can be very hard to tell from a real one. The target here is **human judgement**, so verification habits matter as much as technical controls.

---

### Q1: Which package should you NOT download?

`robbco-llm-audit`

> [!NOTE]
> **Explanation:**  
> The recommendation that failed validation in the demonstration.

---

### Q2: LLM-powered social engineering primarily amplifies which existing attack category?

`Phishing`

> [!NOTE]
> **Explanation:**  
> The same attack, more convincing and at greater scale.

---

### Insight

> [!TIP]
> A hallucination stops being a quality problem once an attacker can predict it

---

### Common Struggles

> [!WARNING]
> - Confusing membership inference with model inversion
> - Confusing extraction of data with extraction of the model
> - Treating memory features as harmless convenience
> - Installing whatever a coding assistant suggests

---

# Tools / Technologies Introduced

- LLM chat guide used for demonstrations
- OWASP LLM07, LLM09 and LLM10

---

# LLM Threat Cheat Sheet

| Category | Threats |
|----------|---------|
| Data | Extraction, membership inference, prompt leakage |
| Model | Model extraction, model inversion |
| System | Prompt injection, context overflow, memory poisoning |
| User | Social engineering, trust exploitation |

---

# Reflection

The four-way split helps in asking the right first question: is the target the data, the model, the system or the person?

> **Data → Model → Context → User**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Review stored conversation memory when an assistant starts behaving oddly
> - Watch for large or repetitive API usage
> - Check package names against the real registry before installing
> - Train users that polished writing proves nothing
