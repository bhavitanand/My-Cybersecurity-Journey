# TryHackMe Room: AI Threat Modelling

**Path:** AI Security  
**Status:** Completed  

---

# Summary

STRIDE for AI, ATLAS and OWASP mapping.

---

## Tasks 2-3: Assets and supply chain

**Q:** RAG asset used to retrieve context?  
**Answer:** `Embedding Vectors`  
**Why:** Retrieval.

**Q:** Asset compromised by swapping the model?  
**Answer:** `Model Registry / Artifacts`  
**Why:** Storage.

**Q:** Stage where malicious data enters?  
**Answer:** `Data Collection`  
**Why:** Supply chain.

**Q:** STRIDE category that falls short for poisoning?  
**Answer:** `Tampering`  
**Why:** Delayed effects.

---

## Tasks 4-5: STRIDE-AI and ATLAS

**Q:** AI form of information disclosure?  
**Answer:** `Model Extraction`  
**Why:** Mapping.

**Q:** Bypassing safety rules maps to?  
**Answer:** `Elevation of Privilege`  
**Why:** STRIDE.

**Q:** Too much autonomy?  
**Answer:** `LLM06: 2025 — Excessive Agency`  
**Why:** OWASP.

**Q:** Attack that runs up cost?  
**Answer:** `Denial of Wallet`  
**Why:** Definition.

**Q:** What is ATLAS?  
**Answer:** `Adversarial Threat Landscape for Artificial-Intelligence Systems`  
**Why:** Acronym.

**Q:** Self-replicating injection worm?  
**Answer:** `Morris II`  
**Why:** Research case.

**Q:** ID for Model Extraction?  
**Answer:** `AML.T0024`  
**Why:** ATLAS.

---

## Tasks 6-7: OWASP mapping

**Q:** Entries affecting the inference endpoint?  
**Answer:** `7`  
**Why:** Mapping.

**Q:** Unsanitised output in the browser?  
**Answer:** `Improper Output Handling`  
**Why:** OWASP.

**Q:** Component to harden for LLM03?  
**Answer:** `Training Pipeline`  
**Why:** Supply chain.

**Q:** Flag?  
**Answer:** `THM{AI_THREAT_MODEL_COMPLETE}`  
**Why:** Practical.
