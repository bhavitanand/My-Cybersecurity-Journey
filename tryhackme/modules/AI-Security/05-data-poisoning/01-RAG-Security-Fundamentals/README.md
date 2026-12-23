<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-ai-security-05-data-poisoning-01-rag-security-fundamentals.svg" alt="RAG Security Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: RAG Security Fundamentals

**Path:** AI Security  
**Module Type:** Theory (Retrieval-Augmented Generation)  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/ragsecurityfundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775760083206" width="110" alt="RAG Security Fundamentals room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/ragsecurityfundamentals"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room explains how **RAG** works and how retrieval changes what a model trusts.

It covers:

- RAG components and data flow
- The attack surface from ingestion to context
- Passive and active retrieval abuse
- Real failure cases
- Layered defences

> Retrieval picks what is **relevant**, not what is true or safe

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | RAG Architecture | Components | ✔ |
| 3 | Attack Surface | Four stages | ✔ |
| 4 | Retrieval Abuse | Context manipulation | ✔ |
| 5 | Failure Scenarios | Cases | ✔ |
| 6 | Defensive Considerations | Controls | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Embeddings, vector store, retriever and LLM
- Inference-time poisoning
- Retrieval as a trust boundary
- Output drift

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Question")
    n1("Embedding")
    n2("Vector search")
    n3("Retrieved chunks")
    n4("LLM answer")
    n5("Poisoned document")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n5 --> n2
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
    class n5 c0
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((RAG Security Fundamentals))
    Introduction
      Room goals
    RAG Architecture
      Components
    Attack Surface
      Four stages
    Retrieval Abuse
      Context manipulation
    Failure Scenarios
      Cases
    Defensive Considerations
      Controls
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: RAG Architecture Overview

**Room Objective:**  
Follow a query through a RAG system.

---

### Key Learning

- RAG retrieves documents and adds them to the prompt
- An embedding model turns text into vectors
- The retriever picks what the model sees

---

```text
Query → Embedding → Vector search → Top documents
      → Injected into context → Response
```

| Component | Role |
|-----------|------|
| Embedding model | Turns text into vectors |
| Vector store | Holds document embeddings |
| Retriever | Finds similar documents |
| LLM | Answers using them |

Nothing in this flow verifies that a retrieved document is correct. Risk concentrates at **ingestion**, **retrieval** and **context injection**.

---

```text
Documents -> embedding model -> vector store
Question  -> embedding -> retriever picks closest -> LLM answers using them
```

---

The application hands retrieved text to the model alongside the user's input, and the model does not check whether it is true, safe or appropriate. Because retrieval happens when the question is asked, a bad document changes answers **without retraining** (inference time poisoning).

---

### Q1: What numerical representation is used to capture the meaning of text in RAG systems?

`Embeddings`

> [!NOTE]
> **Explanation:**  
> Similar meanings sit close together.

---

### Q2: Which component selects the documents for the LLM?

`Retriever`

> [!NOTE]
> **Explanation:**  
> It decides what the model gets to see.

---

### Insight

> [!TIP]
> Whoever controls the documents influences the answers

---

### Common Struggles

> [!WARNING]
> - Thinking RAG retrains the model

---

## Task 3: RAG-Specific Attack Surface

**Room Objective:**  
Identify the weakness at each stage.

---

### Key Learning

- Ingestion, retrieval and context are the new surfaces
- Documents may be added by many people
- Retrieved text is treated as trusted context

---

| Stage | Weakness |
|-------|----------|
| Ingestion | Untrusted or outdated documents become knowledge |
| Embedding | Authorship and approval status are lost |
| Similarity retrieval | Sounding relevant is enough |
| Context injection | Instructions and data look alike |

---

| Stage | Why it is exposed |
|-------|------------------|
| Document ingestion | Untrusted or outdated files can enter from drives, wikis and feeds |
| Embedding | Authorship and approval status are lost, so good and bad look alike |
| Similarity retrieval | Chosen by relevance, not trust |
| Context injection | Goes straight into the model's window |

---

### Q1: Which RAG stage introduces the largest indirect attack surface?

`Retrieval`

> [!NOTE]
> **Explanation:**  
> It happens automatically and out of the user's sight.

---

### Q2: What component is lost during embedding generation that affects security?

`Context`

> [!NOTE]
> **Explanation:**  
> A vector does not record who wrote or approved the text.

---

### Insight

> [!TIP]
> Context loses information about who may see it

---

### Common Struggles

> [!WARNING]
> - Assuming permissions survive embedding

---

## Task 4: Retrieval Abuse & Context Manipulation

**Room Objective:**  
Influence answers without touching the prompt.

---

### Key Learning

- Content can be crafted to be retrieved
- Passive abuse reads what should not be returned
- Active manipulation plants content to be returned

---

- **Passive poisoning:** bad content sits in the knowledge base until a normal query pulls it
- **Active manipulation:** content is written to rank highly for chosen queries

Detection is hard because answers read well and logs only show that relevant documents were retrieved.

---

**Passive** poisoning leaves a bad document in place and waits for a normal query. **Active** manipulation crafts content to rank highly for common or sensitive questions. Neither needs continuing access, and the attacker never types into the user's prompt.

---

### Q1: What retrieval abuse technique involves crafting malicious content so it ranks highly for sensitive queries?

`Active Manipulation`

> [!NOTE]
> **Explanation:**  
> The content is designed around the queries.

---

### Q2: What does retrieval select documents based on?

`Semantic Relevance`

> [!NOTE]
> **Explanation:**  
> Intent and trust are not part of the score.

---

### Insight

> [!TIP]
> Ranking well is not the same as being true

---

### Common Struggles

> [!WARNING]
> - Trusting the top result

---

## Task 5: Real-World RAG Failure Scenarios

**Room Objective:**  
Learn from failures, including ones with no attacker.

---

### Key Learning

- Failures come from weak control over retrieval
- Stale or unreviewed sources mislead answers
- Ownership of each source matters

---

| Case | Lesson |
|------|--------|
| Microsoft 365 Copilot email retrieval | Internal sources can carry instructions |
| ChatGPT plugins | External content widened the trust boundary |
| Web-connected assistants | Stale documents were presented as current |

---

### Q1: In the Web-Connected AI Assistants cases, failures were caused by governance gaps in what specific part of the system?

`Retrieval Pipeline`

> [!NOTE]
> **Explanation:**  
> No lifecycle or freshness control over what was retrieved.

---

### Insight

> [!TIP]
> These are governance failures as much as technical ones

---

### Common Struggles

> [!WARNING]
> - Blaming the model for bad sources

---

## Task 6: Defensive Considerations

**Room Objective:**  
Reduce and detect retrieval abuse.

---

### Key Learning

- Validate ingestion and monitor behaviour
- Approve and track changes to documents
- Watch for repeated retrieval and drifting answers

---

- **Guardrails:** separate retrieved text from instructions and flag instruction-like content
- **Ingestion validation:** review sources, require approval, track ownership and history
- **Monitoring:** unusual retrieval patterns, the same documents repeating, slow changes in answers

---

Detection is hard because poisoned content looks legitimate, so watch behaviour over time. Limit how retrieved text is inserted, keep it separate from instructions, flag instruction like patterns (imperfectly) and, at ingestion, check sources, require approval and track ownership and history.

---

### Q1: What type of monitoring is a useful way to detect RAG poisoning?

`Behavioural`

> [!NOTE]
> **Explanation:**  
> The system's behaviour over time is what gives it away.

---

### Q2: What does output drift reflect instead of a sudden failure?

`Gradual Influence`

> [!NOTE]
> **Explanation:**  
> Misleading data shifts answers slowly.

---

### Insight

> [!TIP]
> A RAG system can cause harm while working exactly as designed

---

### Common Struggles

> [!WARNING]
> - Assuming internal documents are safe
> - Confusing retrieval abuse with direct prompt injection
> - Forgetting to remove outdated documents from the index
> - The OWASP names in this room's conclusion do not all match the 2025 list used in [Securing AI Systems](../../02-secure-ai-systems/01-Securing-AI-Systems), so check them before quoting

---

# Tools / Technologies Introduced

- Embedding models and vector stores
- NIST AI RMF and EU AI Act (Articles 9 and 10) as references

---

# RAG Security Cheat Sheet

| Point | Control |
|-------|---------|
| Ingestion | Approve sources and track changes |
| Retrieval | Treat as a security boundary |
| Context | Separate data from instructions |
| Output | Review and watch for drift |

---

# Reflection

The model is the last part of this chain, and most of the control sits before it.

> **Ingest → Embed → Retrieve → Inject → Answer**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Log which document IDs fed each answer
> - Check recent changes to documents behind a bad answer
> - Alert on one document dominating retrieval
> - Keep document history for reconstruction
