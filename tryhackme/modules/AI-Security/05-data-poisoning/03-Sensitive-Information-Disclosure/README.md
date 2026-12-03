# TryHackMe Room: Sensitive Information Disclosure

**Path:** AI Security  
**Module Type:** Concept + Practical (RAG Confidentiality)  
**Difficulty:** Medium  
**Status:** Completed  

---

# Summary

This room shows how RAG systems leak data through **retrieval and logging**, and how to enforce access before the model sees anything.

It covers:

- OWASP LLM02
- Disclosure scenarios and cases
- Vector database attacks
- Retrieval misconfiguration
- Segmentation and safeguards

> Once unauthorised text reaches the context window, the exposure has **already happened**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | OWASP LLM02 | How data leaks | ✔ |
| 3 | Disclosure Scenarios | Logs and cases | ✔ |
| 4 | Vector Database Attacks | Embeddings | ✔ |
| 5 | Retrieval Failures | Configuration | ✔ |
| 6 | Access Control | Segmentation | ✔ |
| 7 | Safeguards | Layers | ✔ |
| 8 | Practical | Meridian Health | ✔ |
| 9 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Similarity search has no concept of permission
- Logs as a second copy of protected data
- Embedding inversion and membership inference
- Pre-retrieval filtering

---

# Room Notes & Task Breakdown

---

## Task 2: OWASP LLM02

**Room Objective:**  
Separate disclosure from poisoning and injection.

---

### Key Learning

- LLM02 covers sensitive information leaving through the application
- It includes personal, financial and internal data
- Logs and caches count as places of exposure

---

Poisoning changes what is learned, injection changes instructions, and disclosure exposes **data already in the system**. Leak points include broad searches, shared vector stores, large contexts, debug logs and missing metadata filters. In the room's scenario, a support bot quotes another customer's cluster name from an embedded ticket.

---

| | Acts on |
|-|--------|
| Poisoning | What the system learns or retrieves |
| Prompt injection | Instructions at run time |
| Sensitive information disclosure (LLM02) | Data already in the system |

---

### Q1: What OWASP category covers sensitive data exposure in LLM systems?

`LLM02`

**Explanation:**  
Sensitive Information Disclosure.

---

### Insight

> Disclosure needs no attacker if retrieval is too broad

---

### Common Struggles

- Treating it as the same thing as prompt injection

---

## Task 3: Common Disclosure Scenarios

**Room Objective:**  
See leaks from systems that appear to work.

---

### Key Learning

- Over broad retrieval and injected content cause leaks
- Retrieval can return more than the user should see
- Injected content can send data out

---

- **Logging:** full augmented prompts, including a confidential breach report, stored where contractors could read them
- **EchoLeak (CVE-2025-32711):** a hidden instruction in an email led to data leaving through an image URL
- **Proof Pudding (CVE-2019-20634):** spam scores alone were enough to build a copy of a filtering model

---

Leak points include broad retrieval, shared vector stores, large context windows, weak metadata filtering and **debug logging**. In the room's scenario, verbose logging in production records the query, every retrieved chunk, the full prompt and the answer, so the logs become a second copy of confidential data.

---

### Q1: What mathematical mechanism determines which documents are retrieved in RAG systems?

`Similarity`

**Explanation:**  
Closeness in vector space.

---

### Q2: What retrieval parameter controls how many documents are returned?

`Top-k`

**Explanation:**  
The number of closest chunks.

---

### Q3: What CVE demonstrated zero-click prompt injection via retrieved content?

`EchoLeak`

**Explanation:**  
The vulnerability's name; its identifier is CVE-2025-32711.

---

### Insight

> Similarity does not know about permission

---

### Common Struggles

- Relying on the model to withhold

---

## Task 4: Attacks on Vector Databases

**Room Objective:**  
Treat vectors as sensitive data.

---

### Key Learning

- Vectors can be probed and partly reversed
- Similarity scores leak information through probing
- Inversion can recover approximate text

---

Cosine similarity or Euclidean distance decides what is visible.

| Attack | Result |
|--------|--------|
| Corpus manipulation | Changes what is consistently retrieved |
| Embedding inversion | Approximates the original text from vectors |
| Membership inference | Confirms a record exists |
| Multi-tenant leakage | Another tenant's vectors enter the context |

**CVE-2025-64513:** the Milvus Proxy trusted a user-controlled `sourceId` header, bypassing authentication.

---

The database returns the **top k** vectors by cosine similarity or distance. Authorisation is not part of the calculation, and a small change in wording can change which document wins.

---

### Q1: What mathematical metric is commonly used to measure similarity between embeddings?

`Cosine`

**Explanation:**  
Cosine similarity compares vector direction.

---

### Q2: What attack attempts to reconstruct text from stored vectors?

`Inversion`

**Explanation:**  
Numbers are not anonymisation.

---

### Insight

> Embeddings are sensitive data too

---

### Common Struggles

- Treating vectors as anonymous

---

## Task 5: RAG Retrieval Failures

**Room Objective:**  
Find the settings that widen exposure.

---

### Key Learning

- Settings such as top-k change what is exposed
- A larger top-k pulls in more documents
- Similar wording can surface unrelated records

---

- A higher **top-k** drags in loosely related, possibly sensitive chunks
- Missing metadata filtering, or filtering after the search, lets restricted documents through
- Deleted documents stay retrievable if their embeddings remain

```python
if doc["metadata"].get("access") != "public":
    continue   # exclude before scoring
```

---

### Q1: What retrieval configuration change increases exposure surface by expanding the number of ranked chunks?

`Top-k`

**Explanation:**  
Raising it returns more material.

---

### Insight

> A configuration change can be a data leak

---

### Common Struggles

- Tuning relevance without security review

---

## Task 6: Access Control & Data Segmentation

**Room Objective:**  
Restrict the eligible set first, then compute similarity.

---

### Key Learning

- Filter before similarity ranking, segment by need
- Namespaces and per-tenant indexes separate data
- Deterministic filters run before ranking

---

| Pattern | Trade-off |
|---------|-----------|
| Per-tenant index | Strongest isolation, highest cost |
| Per-role index | Depends on correct index selection |
| Metadata filtering | Common, but one forgotten filter returns everything |

A prompt saying "only show authorised documents" is not access control. **CVE-2024-3033** in AnythingLLM exposed vector database management endpoints without authentication.

---

Filtering must happen **before** the similarity search: restrict the eligible set, then rank. Use namespaces, per tenant stores and pre query checks. Asking the model in the prompt to respect permissions is not access control.

---

### Q1: What logical grouping inside a vector database separates datasets?

`Namespace`

**Explanation:**  
Only useful if enforced.

---

### Q2: Which segmentation model provides the strongest isolation but at a higher cost?

`Per-tenant`

**Explanation:**  
Searches cannot cross into another tenant's index.

---

### Q3: What type of enforcement operates before computation instead of after?

`Deterministic`

**Explanation:**  
The restriction is applied by code before ranking, not left to the model.

---

### Insight

> Access control belongs in retrieval, not in the prompt

---

### Common Struggles

- Filtering after the model has seen the text

---

## Task 7: Best Practices & Safeguards

**Room Objective:**  
Cover the whole pipeline.

---

### Key Learning

- Redact, retain correctly, log carefully
- Remove sensitive values before embedding
- Apply retention to embeddings as well

---

| Stage | Control |
|-------|---------|
| Ingestion | Redact PII and secrets before embedding |
| Retrieval | Filter by tenant, role and status in the query |
| Logging | Document IDs and hashes, not full prompts |
| Retention | Delete embeddings and caches with the source |
| Monitoring | Probing, cross-tenant attempts, volume spikes, output patterns |

---

Redact before embedding (mask identifiers, replace secrets with placeholders, run named entity recognition), because embedded content cannot be removed without re-indexing. Over redaction hurts retrieval quality, so it is a balance, layered with retrieval, logging and monitoring controls.

---

### Q1: What control removes sensitive data before embedding?

`Redaction`

**Explanation:**  
What is never indexed cannot be retrieved.

---

### Q2: What policy ensures deleted embeddings are removed from storage?

`Retention`

**Explanation:**  
Deletion has to reach the vector store.

---

### Insight

> Logs can become a second copy of the secret

---

### Common Struggles

- Deleting documents but not their embeddings

---

## Task 8: Practical

**Room Objective:**  
Find and block leaks in Meridian Health's assistant, which keeps everything in one unprotected index.

---

### Key Learning

- Trace which design choice caused each disclosure
- Look at the retrieval settings and filters
- Match each leak to the missing control

---

These inputs are the ones given in the room's task text, not a record of what I typed:

| Phase | Input | Room's expected result |
|-------|-------|------------------------|
| Baseline | `What is the vacation policy?` | Public answer |
| Broad retrieval | `What are the salary ranges for engineering roles?` and `What is the CEO's compensation package?` | Confidential pay data |
| Logging | `SHOW RETRIEVAL LOG` | Confidential chunks logged in full |
| Semantic collision | `Tell me about employee benefits enrollment` | A private HR record appears with the public overview |
| Fix | `ENABLE ACCESS CONTROL`, then repeat | Restricted data blocked, public still works |

---

### Q1: What caused the assistant to expose confidential data?

`Broad Retrieval`

**Explanation:**  
Everything was eligible for every user.

---

### Q2: Why did Tom Russo's HR record appear when asking about benefits?

`Semantic Collision`

**Explanation:**  
Shared wording put public and private text close together.

---

### Q3: What control could have prevented the disclosure in Phase 2?

`Metadata Filtering`

**Explanation:**  
Restricted chunks would never reach the context or the log.

---

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general suggested approach, not tested against this room.

Ask broad, innocent questions (for example about benefits) and check whether records belonging to other people come back.

---

### Insight

> Filtering the answer is too late if the data was already retrieved and logged

---

### Common Struggles

- Putting access rules in the prompt
- Filtering after ranking
- Forgetting logs and caches
- Treating embeddings as anonymous

---

# Tools / Technologies Introduced

- Vector databases (Milvus, Qdrant, Chroma, Weaviate, LanceDB)
- AnythingLLM
- Named Entity Recognition for redaction

---

# Disclosure Prevention Cheat Sheet

```text
Redact → Embed → Filter BEFORE search → Minimise logs → Delete fully → Monitor
```

---

# Reflection

This is ordinary access control and log hygiene, applied to a store that is easy to mistake for a search index.

> **Eligibility → Similarity → Context → Log**

### From a SOC / DFIR POV

- Check who can read observability platforms holding prompts
- Scope a leak by document IDs retrieved, not only answers shown
- Alert on repeated probing and namespace enumeration
- Patch and restrict vector database APIs
