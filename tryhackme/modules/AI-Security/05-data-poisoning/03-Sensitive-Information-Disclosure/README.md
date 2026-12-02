# TryHackMe Room: Sensitive Information Disclosure

**Path:** AI Security  
**Status:** Completed  

---

# Summary

How RAG systems leak data.

---

## Tasks 2-4: Disclosure

**Q:** OWASP category?  
**Answer:** `LLM02`  
**Why:** OWASP.

**Q:** Mechanism for retrieval?  
**Answer:** `Similarity`  
**Why:** Vector search.

**Q:** Number of documents parameter?  
**Answer:** `Top-k`  
**Why:** Setting.

**Q:** Zero-click injection case?  
**Answer:** `EchoLeak`  
**Why:** Room's example.

**Q:** Similarity metric?  
**Answer:** `Cosine`  
**Why:** Common metric.

**Q:** Rebuilding text from vectors?  
**Answer:** `Inversion`  
**Why:** Attack.

---

## Tasks 5-7: Failures and safeguards

**Q:** Change that widens exposure?  
**Answer:** `Top-k`  
**Why:** More chunks.

**Q:** Logical grouping in a vector database?  
**Answer:** `Namespace`  
**Why:** Segmentation.

**Q:** Strongest isolation?  
**Answer:** `Per-tenant`  
**Why:** Costlier.

**Q:** Enforcement before computation?  
**Answer:** `Deterministic`  
**Why:** Control type.

**Q:** Removing data before embedding?  
**Answer:** `Redaction`  
**Why:** Control.

**Q:** Removing deleted embeddings?  
**Answer:** `Retention`  
**Why:** Policy.

---

## Task 8: Practical

**Q:** Cause of exposure?  
**Answer:** `Broad Retrieval`  
**Why:** Too much returned.

**Q:** Why did the HR record appear?  
**Answer:** `Semantic Collision`  
**Why:** Similar meaning.

**Q:** Control that would prevent it?  
**Answer:** `Metadata Filtering`  
**Why:** Restricts results.

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general approach added by an AI assistant, not tested against this room.

Ask broad, innocent questions (for example about benefits) and check whether records belonging to other people come back.
