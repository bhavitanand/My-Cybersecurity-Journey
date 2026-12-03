# TryHackMe Room: AI Threat Modelling

**Path:** AI Security  
**Module Type:** Concept + Practical (Threat Modelling)  
**Difficulty:** Medium  
**Status:** Completed  

---

# Summary

This room builds a threat assessment for MegaCorp's **chatbot, recommendation engine and fraud detection system**.

It covers:

- AI-specific assets
- The data supply chain
- STRIDE adapted for AI
- MITRE ATLAS techniques
- Mapping OWASP LLM Top 10 risks to components

> **STRIDE** says what can go wrong, **ATLAS** says how, **OWASP** says where

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | MegaCorp scenario | ✔ |
| 2 | AI Assets | New things to protect | ✔ |
| 3 | Supply Chain and STRIDE Gaps | Five stages | ✔ |
| 4 | STRIDE for AI | Six categories | ✔ |
| 5 | MITRE ATLAS | Techniques and cases | ✔ |
| 6 | OWASP LLM Top 10 | Risk to component | ✔ |
| 7 | Practical | MegaCorp assistant | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Weights, embeddings, system prompts, feature stores and registries
- Delayed effects of poisoning
- STRIDE-AI mapping
- Layering three frameworks

---

# Room Notes & Task Breakdown

---

## Task 2: AI-Specific Assets and Attack Surfaces

**Room Objective:**  
Inventory what a traditional threat model would miss.

---

### Key Learning

- New assets: data, weights, embeddings, prompts, registry
- Each asset can be stolen or tampered with
- Embeddings and prompts are easy to overlook

---

| Asset | Risk |
|-------|------|
| Training data | Poisoning corrupts behaviour at source |
| Model weights | Theft gives a working copy of the AI |
| Embedding vectors | Manipulation changes what is retrieved |
| System prompts | Leakage reveals rules and logic |
| Feature stores | Tampering changes what the model sees |
| Model registry / artifacts | A swapped model can go unnoticed |

Two traits complicate testing and response: **non-determinism** and the **black box** problem.

---

### Q1: In a RAG-based system, which AI asset type is used to retrieve relevant context at query time?

`Embedding Vectors`

**Explanation:**  
Similarity between vectors decides what is retrieved.

---

### Q2: An attacker gains access to MegaCorp's model registry and swaps the production model for a modified version. Which AI-specific asset has been compromised?

`Model Registry / Artifacts`

**Explanation:**  
The registry holds the versions that get deployed.

---

### Insight

> List the AI assets separately or they get missed

---

### Common Struggles

- Modelling the web app and ignoring the model

---

## Task 3: Data Supply Chain and STRIDE's Gaps

**Room Objective:**  
Follow data to production and see where STRIDE struggles.

---

### Key Learning

- Supply chain stages open delayed attacks
- Data is collected, cleaned, trained on, validated and served
- Delayed effects are hard to trace to a cause

---

```text
Data collection → Cleaning and labelling → Training
      → Validation and packaging → Inference
```

A bad library can be rolled back in hours. A poisoned dataset may show nothing for weeks, until retraining and deployment. A backdoored model can pass validation because the trigger is not in the validation set.

STRIDE gaps:

- Training data **tampering** is diffuse and delayed
- Adversarial inputs span several categories at once
- "Privilege" now includes every tool the model can call
- Stealing a model through its API is an unusual kind of disclosure

---

An AI system keeps the software supply chain and adds a **data** supply chain, starting with collection (web scraping, bought data, internal databases, user content, third parties) and cleaning and labelling. A source an attacker can influence is a foothold. Mislabelled data does not look corrupted; it quietly teaches the wrong association, and labels derived from outcomes such as chargebacks can be skewed too.

---

### Q1: An attacker injects crafted data points into a training pipeline over several months, gradually shifting the model's decision boundaries. At which supply chain stage does the attacker inject the malicious data?

`Data Collection`

**Explanation:**  
It enters with the data gathered for training.

---

### Q2: Which STRIDE category is insufficient for capturing the delayed, diffuse effects of training data poisoning?

`Tampering`

**Explanation:**  
It suits data in transit or at rest, not slow effects on learning.

---

### Insight

> Poisoning may act months after it was planted

---

### Common Struggles

- Looking only at runtime

---

## Task 4: Adapting STRIDE for AI Systems

**Room Objective:**  
Give each STRIDE letter an AI meaning.

---

### Key Learning

- STRIDE categories gain AI specific meanings
- Tampering covers poisoned data
- Information disclosure covers model extraction

---

| STRIDE | AI manifestation | MegaCorp example |
|--------|------------------|------------------|
| Spoofing | Data source impersonation | Fake policy documents in the knowledge base |
| Tampering | Data poisoning | Crafted transactions shift the fraud model |
| Repudiation | No decision audit trail | Nobody can explain an approved transaction |
| Information disclosure | Model extraction | Recommendation logic copied through the API |
| Denial of service | Denial of Wallet | Bill jumps from $15,000 to $180,000 |
| Elevation of privilege | Jailbreaking and excessive agency | Chatbot made to query customer PII |

Adversarial examples, bias and emergent behaviour still do not fit neatly.

---

| STRIDE | An AI form the room gives |
|--------|---------------------------|
| Spoofing | Impersonating a data source that retrieval treats as trusted |
| Tampering | Data poisoning |
| Elevation of privilege | Jailbreaking |

The categories stay; how they show up changes, and some AI threats fit none of them neatly.

---

### Q1: What is the primary AI-specific manifestation of Information Disclosure in the STRIDE-AI mapping?

`Model Extraction`

**Explanation:**  
The model is the information being taken.

---

### Q2: An attacker crafts prompts that cause an LLM to bypass its safety guidelines and content restrictions. Which STRIDE category does this map to?

`Elevation of Privilege`

**Explanation:**  
The attacker gains behaviour that should be restricted.

---

### Q3: Which OWASP LLM Top 10 (2025) entry addresses the risks of AI systems being granted too many permissions or too much autonomy?

`LLM06: 2025 — Excessive Agency`

**Explanation:**  
Tool access becomes the attacker's access.

---

### Q4: An attacker drives your monthly inference bill from $15,000 to $180,000 without taking your service offline. What is this type of attack commonly called?

`Denial of Wallet`

**Explanation:**  
The service stays up while the money drains.

---

### Insight

> The framework still works if each letter is reinterpreted

---

### Common Struggles

- Forcing every AI threat into one letter

---

## Task 5: MITRE ATLAS

**Room Objective:**  
Turn a general threat into a specific technique.

---

### Key Learning

- ATLAS names AI adversary techniques
- It mirrors the structure of ATT&CK
- Case studies show real use

---

ATLAS is organised like ATT&CK: **tactic** (why), **technique** (how), sub-technique and mitigation.

| ID | Technique |
|----|-----------|
| AML.T0020 | Data poisoning |
| AML.T0024 | Model extraction |
| AML.T0015 | Evade ML model |
| AML.T0051 | LLM prompt injection (direct or indirect) |
| AML.T0018 | Backdoor ML model |

Case studies: **ShadowRay** (exposed Ray training infrastructure) and **Morris II** (a research worm of self-replicating prompts spreading through RAG email agents).

---

At the time of the room (early 2026) ATLAS held 16 tactics, 155 techniques, 35 mitigations and 52 case studies. A **tactic** is why, a **technique** is how, a sub technique is a variant, and a mitigation counters it, for example data poisoning (AML.T0020) answered by provenance tracking and validation.

---

### Q1: What does the acronym ATLAS stand for?

`Adversarial Threat Landscape for Artificial-Intelligence Systems`

**Explanation:**  
MITRE's AI-focused knowledge base.

---

### Q2: Which ATLAS case study described a self-replicating prompt injection worm that spread between AI agents via RAG email systems?

`Morris II`

**Explanation:**  
Named after the original Morris worm.

---

### Q3: What is the ATLAS technique ID for Model Extraction?

`AML.T0024`

**Explanation:**  
The ID the room gives for extraction.

---

### Insight

> Technique IDs make findings comparable

---

### Common Struggles

- Using ATT&CK IDs for model attacks

---

## Task 6: OWASP LLM Top 10: Mapping Risks to Components

**Room Objective:**  
Read the list in both directions: risk to component, component to risk.

---

### Key Learning

- Map each OWASP risk to the components it affects
- One component can carry several risks
- The mapping guides where to harden

---

| Component | Entries | Count |
|-----------|---------|-------|
| LLM inference endpoint | LLM01, 02, 05, 06, 07, 09, 10 | 7 |
| Vector database / RAG | LLM01, 08, 09 | 3 |
| Training pipeline | LLM02, 03, 04 | 3 |

---

The value of the list in threat modelling is **mapping each risk to a component**: prompt injection to the inference endpoint and also to stores the model retrieves from, since indirect injection arrives that way.

---

### Q1: How many of the OWASP LLM Top 10 entries affect the LLM Inference Endpoint?

`7`

**Explanation:**  
It is the most exposed component.

---

### Q2: An organisation notices their chatbot is rendering LLM output directly in the browser without sanitisation. Which OWASP entry does this fall under?

`Improper Output Handling`

**Explanation:**  
This opens the door to XSS.

---

### Q3: Which component in a typical LLM architecture is the primary one that needs hardening against data and model supply chain risks (LLM03)?

`Training Pipeline`

**Explanation:**  
Third-party data and base models enter there.

---

### Insight

> The component with most entries gets attention first

---

### Common Struggles

- Counting risks without weighing them

---

## Task 7: Practical: Threat Modelling MegaCorp's AI Assistant

**Room Objective:**  
Choose risks, place them on components and justify each.

---

### Key Learning

- Apply assets, STRIDE, ATLAS and OWASP to one system
- Work component by component
- Prioritise by impact and likelihood

---

### Q1: What's the flag?

`THM{AI_THREAT_MODEL_COMPLETE}`

**Explanation:**  
Awarded for completing the mapping exercise.

---

### Insight

> A threat model that stops at "the model" misses the data, the registry and the tools around it

---

### Common Struggles

- Forcing prompt injection into only one STRIDE category
- Listing OWASP entries without naming the component
- Forgetting model versions and logs when thinking about repudiation
- Mixing technique IDs with tactic IDs

---

# Tools / Technologies Introduced

- STRIDE
- MITRE ATLAS
- OWASP LLM Top 10 (2025)

---

# AI Threat Modelling Cheat Sheet

```text
1. List assets (data, weights, embeddings, prompts, features, registry)
2. Draw the data flow from collection to inference
3. Apply STRIDE-AI to each component
4. Add the ATLAS technique
5. Map OWASP risks and prioritise
```

---

# Reflection

The repudiation row stood out: without the model version, inputs and retrieved context, a decision cannot be reconstructed.

> **Assets → Threats → Techniques → Priorities**

### From a SOC / DFIR POV

- Log model version, prompt, retrieved context and settings
- Restrict and audit writes to the model registry
- Monitor model behaviour for slow shifts between retraining cycles
- Quote ATLAS IDs in reports
