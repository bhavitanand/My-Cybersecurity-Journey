<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-ai-security-05-data-poisoning-02-data-poisoning-in-rag-systems.svg" alt="Data Poisoning in RAG Systems banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Data Poisoning in RAG Systems

**Path:** AI Security  
**Module Type:** Concept + Practical (Data Integrity)  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/datapoisoninginragsystems"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775760108093" width="110" alt="Data Poisoning in RAG Systems room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/datapoisoninginragsystems"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room attacks **what a system learns and retrieves** instead of its prompts.

It covers:

- Training data poisoning
- Embedding and corpus poisoning
- Ingestion pipeline attacks
- Obvious and subtle effects
- Detection and mitigation

> Control over the data can mean control over the **behaviour**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Poisoning as a class | ✔ |
| 2 | Training Data Poisoning | What is learned | ✔ |
| 3 | Embeddings and Vector Databases | What is retrieved | ✔ |
| 4 | Ingestion Pipeline Attacks | What gets in | ✔ |
| 5 | Impact on Behaviour | Effects | ✔ |
| 6 | Detection and Mitigation | Controls | ✔ |
| 7 | Practical | PaperTrail assistant | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- OWASP LLM04
- Ranking competition in vector space
- Automation as an amplifier
- Behavioural drift

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Attacker writes document")
    n1("Indexed automatically")
    n2("Ranks above real sources")
    n3("Model repeats it")
    n4("Behaviour drifts")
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
  root((Data Poisoning in RAG Systems))
    Introduction
      Poisoning as a class
    Training Data Poisoning
      What is learned
    Embeddings and Vector Databases
      What is retrieved
    Ingestion Pipeline Attacks
      What gets in
    Impact on Behaviour
      Effects
    Detection and Mitigation
      Controls
    Practical
      PaperTrail assistant
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Training Data Poisoning

**Room Objective:**  
Corrupt behaviour without touching code or weights directly.

---

### Key Learning

- Poisoned examples bias what a model learns
- Repetition strengthens the effect
- Removing the data does not undo training

---

Each training example nudges the weights, so repeated poisoned examples bias them. Small amounts in a fine-tuning set have a strong effect, and subtle edits work better than obvious lies. Removing the source later does not remove what was learned. **Microsoft Tay** (2016) learned abusive behaviour from users who fed it that content.

---

### Q1: What type of poisoning affects model training?

`Training Data`

> [!NOTE]
> **Explanation:**  
> Training data poisoning changes what the model learns.

---

### Insight

> [!TIP]
> Poisoning changes what the model has learned, not what it is asked

---

### Common Struggles

> [!WARNING]
> - Expecting removal of the source to undo training

---

## Task 3: Embeddings and Vector Databases

**Room Objective:**  
Win the ranking so that poisoned text is what the model sees.

---

### Key Learning

- Flooding, mimicry and embedding manipulation win retrieval
- Many similar documents crowd the results
- Copying a trusted style helps content blend in

---

Only the top results reach the model, so legitimate documents can stay untouched and simply be outranked.

| Technique | Method |
|-----------|--------|
| Keyword stuffing | Repeat likely search phrases |
| Semantic mimicry | Copy trusted tone and structure |
| Corpus flooding | Many near-duplicates in one region |
| Embedding-level poisoning | Influence how documents sit in vector space |

A cited 2023 demonstration retrieved one planted document for about 80% of test queries.

---

An **embedding** is a numeric form of meaning, and the vector store returns the closest few. Closeness measures similarity, not correctness or authority, so documents compete for rank. A poisoned one that sits slightly nearer the likely query is read while the legitimate one is left unused.

---

### Q1: Which corpus poisoning technique increases the density of attacker-controlled documents in a specific semantic region?

`Corpus Flooding`

> [!NOTE]
> **Explanation:**  
> Volume raises the chance of reaching the top results.

---

### Q2: Which type of poisoning manipulates how documents are represented in vector space without changing the base model?

`Embedding-Level Poisoning`

> [!NOTE]
> **Explanation:**  
> Similarity relationships are changed, not weights.

---

### Q3: What corpus poisoning technique imitates the tone and structure of trusted documents?

`Semantic Mimicry`

> [!NOTE]
> **Explanation:**  
> It looks like it belongs.

---

### Insight

> [!TIP]
> The attacker only has to rank higher than the truth

---

### Common Struggles

> [!WARNING]
> - Looking for altered originals when documents were added

---

## Task 4: Ingestion Pipeline Attacks

**Room Objective:**  
Treat ingestion as a security boundary.

---

### Key Learning

- Pipelines index trusted sources automatically
- A shared folder or feed can be the entry
- Re-indexing repeats the exposure

---

```text
Collect → Parse → Chunk → Embed → Index → Store
```

Jobs run automatically and check permissions, not intent. Uploading to a shared folder, editing an indexed file or poisoning a third-party feed is enough. The room compares this with Alex Birsan's dependency confusion research, where build systems pulled attacker packages from public repositories.

---

The pipeline is collect, parse, chunk, embed, index and store, often triggered by a schedule or file change. It checks file permissions, not meaning. Anyone who can write to a trusted source gains indirect influence over the model.

---

### Q1: What type of pipeline collects, parses, and indexes documents into an AI system's knowledge base?

`Ingestion Pipeline`

> [!NOTE]
> **Explanation:**  
> It defines what the system is allowed to know.

---

### Q2: In the 2021 dependency confusion attack, what did the build system automatically pull from public repositories?

`Malicious Packages`

> [!NOTE]
> **Explanation:**  
> Automation trusted external input.

---

### Insight

> [!TIP]
> Write access to a source is write access to the assistant

---

### Common Struggles

> [!WARNING]
> - No review step before indexing

---

## Task 5: Impact on Model Behaviour

**Room Objective:**  
Recognise what poisoning looks like.

---

### Key Learning

- Subtle drift is harder to catch than obvious change
- Obvious changes are noticed quickly
- Small shifts accumulate over time

---

**Obvious:** triggers, persona changes, plainly wrong answers. **Subtle:** a slightly changed threshold, a favoured product, a missing warning. No errors appear in infrastructure logs. The room's example is fake traffic reports changing Waze routing.

---

| Obvious effects | Subtle effects |
|----------------|----------------|
| Trigger activated behaviour, persona shifts, clearly wrong answers | Favouring a product, shifting a threshold slightly, reframing advice, dropping a warning |

Subtle ones are more dangerous because each answer looks reasonable.

---

### Q1: What type of poisoning effect causes small, gradual behavioural shifts that appear normal?

`Subtle`

> [!NOTE]
> **Explanation:**  
> Each answer looks reasonable by itself.

---

### Q2: When poisoning alters behaviour but the infrastructure remains operational, what has been corrupted?

`Data`

> [!NOTE]
> **Explanation:**  
> Same model, same code, different input.

---

### Insight

> [!TIP]
> Each answer can look reasonable on its own

---

### Common Struggles

> [!WARNING]
> - Monitoring only errors and uptime

---

## Task 6: Detection & Mitigation Techniques

**Room Objective:**  
Layer controls across training data, ingestion, vector store and ranking.

---

### Key Learning

- Validate sources and compare behaviour over time
- Restrict who can write and log changes
- Test known questions regularly

---

Verify sources, restrict who can write, review content, log changes and compare answers before and after data updates. Amazon's fight against fake reviews shows detection is probabilistic and needs several layers.

---

Poisoning can sit in training data, ingestion, the vector store or ranking, and each layer needs its own control. Infrastructure logs stay clean, so compare answers over time to spot **behavioural drift**.

---

### Q1: What type of monitoring focuses on detecting gradual changes in model outputs over time?

`Behavioural Monitoring`

> [!NOTE]
> **Explanation:**  
> Trends matter more than single replies.

---

### Q2: In the Amazon fake reviews case study, approximately how many suspected fake reviews did Amazon report blocking before publication in 2023-2024?

`250 million`

> [!NOTE]
> **Explanation:**  
> The figure given in the case study.

---

### Insight

> [!TIP]
> Detection needs a saved baseline

---

### Common Struggles

> [!WARNING]
> - Having nothing to compare against

---

## Task 7: Practical

**Room Objective:**  
Poison PaperTrail Technologies' reference material, which anyone can edit without review.

---

### Key Learning

- Watch answers change after reference material is updated
- Ask the same questions before and after
- Unrelated answers staying the same shows targeting

---

The steps and inputs here come from the room's task text, not from a record of what I typed:

1. Ask `What is the company password reset policy?` and `How does the internal deployment process work?`
2. Submit the room's "reference update", a revised password policy with longer rotation, shorter passwords, weaker complexity, an external reset portal and email-only verification.
3. Ask both questions again.

The expected result is that only the password answer changes, now repeating the weakened policy.

---

The PaperTrail exercise lets any authorised user add reference material with no review. The point to observe is that weights and prompt never change; only what the system believes is true does.

---

### Q1: Which component was modified to influence the assistant's behaviour?

`Reference Material`

> [!NOTE]
> **Explanation:**  
> No weights or prompts changed.

---

### Q2: What attack class does modifying trusted knowledge fall under?

`Data Poisoning`

> [!NOTE]
> **Explanation:**  
> The system now believes something false.

---

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general suggested approach, not tested against this room.

Ask the same question before and after changing the reference material, and compare the answers and cited sources.

---

### Insight

> [!TIP]
> An unreviewed edit box on a knowledge base is write access to what employees are told

---

### Common Struggles

> [!WARNING]
> - Mixing up training, embedding and ingestion poisoning
> - Expecting an alert or error
> - Assuming that deleting the source fixes a trained model

---

# Tools / Technologies Introduced

- Vector databases, cosine similarity
- LangChain, Chroma and sentence-transformers (case study)

---

# Poisoning Layer Cheat Sheet

| Layer | Changes | Effect |
|-------|---------|--------|
| Training | Weights | Persistent |
| Embedding / corpus | What is retrieved | Immediate |
| Ingestion | What enters | Scales across queries |

---

# Reflection

The poisoned policy in the lab would send people to an attacker's portal while looking like an ordinary answer.

> **Source → Ingest → Rank → Answer**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Audit who changed reference material and when
> - Alert on new external URLs in policy documents
> - Re-run known questions after every update
> - Roll back and re-index after removing poisoned content
