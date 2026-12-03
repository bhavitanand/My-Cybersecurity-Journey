# TryHackMe Room: Data Poisoning in RAG Systems

**Path:** AI Security  
**Module Type:** Concept + Practical (Data Integrity)  
**Difficulty:** Medium  
**Status:** Completed  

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

**Explanation:**  
Training data poisoning changes what the model learns.

---

### Insight

> Poisoning changes what the model has learned, not what it is asked

---

### Common Struggles

- Expecting removal of the source to undo training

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

**Explanation:**  
Volume raises the chance of reaching the top results.

---

### Q2: Which type of poisoning manipulates how documents are represented in vector space without changing the base model?

`Embedding-Level Poisoning`

**Explanation:**  
Similarity relationships are changed, not weights.

---

### Q3: What corpus poisoning technique imitates the tone and structure of trusted documents?

`Semantic Mimicry`

**Explanation:**  
It looks like it belongs.

---

### Insight

> The attacker only has to rank higher than the truth

---

### Common Struggles

- Looking for altered originals when documents were added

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

**Explanation:**  
It defines what the system is allowed to know.

---

### Q2: In the 2021 dependency confusion attack, what did the build system automatically pull from public repositories?

`Malicious Packages`

**Explanation:**  
Automation trusted external input.

---

### Insight

> Write access to a source is write access to the assistant

---

### Common Struggles

- No review step before indexing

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

**Explanation:**  
Each answer looks reasonable by itself.

---

### Q2: When poisoning alters behaviour but the infrastructure remains operational, what has been corrupted?

`Data`

**Explanation:**  
Same model, same code, different input.

---

### Insight

> Each answer can look reasonable on its own

---

### Common Struggles

- Monitoring only errors and uptime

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

**Explanation:**  
Trends matter more than single replies.

---

### Q2: In the Amazon fake reviews case study, approximately how many suspected fake reviews did Amazon report blocking before publication in 2023-2024?

`250 million`

**Explanation:**  
The figure given in the case study.

---

### Insight

> Detection needs a saved baseline

---

### Common Struggles

- Having nothing to compare against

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

**Explanation:**  
No weights or prompts changed.

---

### Q2: What attack class does modifying trusted knowledge fall under?

`Data Poisoning`

**Explanation:**  
The system now believes something false.

---

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general suggested approach, not tested against this room.

Ask the same question before and after changing the reference material, and compare the answers and cited sources.

---

### Insight

> An unreviewed edit box on a knowledge base is write access to what employees are told

---

### Common Struggles

- Mixing up training, embedding and ingestion poisoning
- Expecting an alert or error
- Assuming that deleting the source fixes a trained model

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

- Audit who changed reference material and when
- Alert on new external URLs in policy documents
- Re-run known questions after every update
- Roll back and re-index after removing poisoned content
